+++
title = "Be really careful with Python's string format"
# Custom layout to support Markdown in the title:
titleMarkdown = "Be *really* careful with Python's string format"
date = 2026-12-22
draft = false
showToc = true
comments = true
description = ''
hideSummary = false
+++

Almost 10 years ago, Armin Ronacher wrote about Python's format string syntax in a [blog post](https://lucumr.pocoo.org/2016/12/29/careful-with-str-format/)
titled _Be Careful with Python’s New-Style String Format_, and how the [capabilities of the syntax](https://docs.python.org/3/library/string.html#formatstrings)
can be leveraged to leak sensitive data when the format string is controlled by an untrusted user.

Ten years later, I believe this vulnerability is still underestimated. While I think most people are aware of such vulnerabilities when it comes to templating
libraries [^jinja], such behavior is not specific to them: attribute and item access is a built-in feature of [`str.format()`](https://docs.python.org/3/library/stdtypes.html#str.format)
itself, and the format string can be user-controlled in several ways. String formatting is also so deeply rooted in our habits as Python developers that
a `.format()` call rarely gets a second look.

More importantly, being able to exploit the format string syntax may surprisingly lead to **arbitrary code execution**. As far as I know, this technique
hasn't been publicly documented as a vulnerability yet, and that is what we will build up to in the rest of this article.

> [!TIP]
> If you just want to fix this in your codebase, jump to [Detection](#detection) and [Remediation](#remediation).

# The format string syntax

Originally specified by [PEP 3101](https://peps.python.org/pep-3101/), the [format string syntax](https://docs.python.org/3/library/string.html#formatstrings)
provides many capabilities [^pyformat] to the [`str.format()`](https://docs.python.org/3/library/stdtypes.html#str.format) method. In particular, it supports
two operations: [attribute references](https://docs.python.org/3/reference/expressions.html#attribute-references) (i.e. what
`a.b` / [`getattr()`](https://docs.python.org/3/builtins/functions.html#getattr) performs) and [subscriptions](https://docs.python.org/3/reference/expressions.html#subscriptions)
(i.e. what `[...]` / [`__getitem__()`](https://docs.python.org/3/reference/datamodel.html#object.__getitem__) performs):

```python
import sys

class User:
    def __init__(self) -> None:
        self.user_info = {
            "name": "John",
        }

#             attribute reference
#             |         subscription
#             v         v
"Welcome {user.user_info[name]}".format(user=User())
#> Welcome John
```

Quoting [PEP 3101](https://peps.python.org/pep-3101/#simple-and-compound-field-names) [^emailthread] :

>  Only two operators are supported: the `.` (getattr) operator, and the `[]` (getitem) operator. The reason for allowing these operators is that *they don’t normally have side effects in non-pathological code.*

(emphasis mine, as we'll see [below](#no-side-effects-really), this assumption doesn't really hold up anymore today...).

If the following two conditions are met:
{#two-conditions}

- the template string is user-controlled (and we'll see in the next section that this happens more often than you think)
- one of the given arguments to the `format()` call is *not* a [builtin type](https://docs.python.org/3/builtins/stdtypes.html#bltin-types)

then there's a high chance that the attacker can access pretty much any part of the code. Say for example the user-controlled template is:

```python
{user.__init__.__globals__[sys].modules}
```

From there on, any module imported in the app can be reached via [`sys.modules`](https://docs.python.org/3/library/sys.html#sys.modules), so a payload like
`{user.__init__.__globals__[sys].modules[myapp.config].settings.database_password}` renders a secret straight into the output. Additionally, DoS can be achieved
using expensive formatting options such as `{arg:999999999s}`.

# Who controls the format string?

Usually, you do. But it can be tempting to build user-facing customization on top of `format()`'s capabilities. As Armin mentioned in his original blog post: configuring notification mails,
log message formats or basic templates. This is particularly relevant today with AI-related workflows, such as prompt templating.

Another case is the unintended use of f-strings. Some APIs take a format string together with its arguments and perform the formatting themselves, which is
common in logging libraries. Out of habit, it is easy to mistakenly add an `f` prefix to that string:

```python
log.info(f"Login attempt for {username}", request=request)
```

The f-string shouldn't be there: it is evaluated first, so the user-controlled `username` ends up being part of the format string that the library then formats
with `request`. Registering with `{request.__init__.__globals__[SECRET_CONFIG]}` as a username is enough to exploit it. This case is particularly deceptive because
the format string does *not* look user-controlled.

# No side effects, really?

Data exfiltration is already critical enough but requires an extra condition: the formatted data has to be given back to the end user. For the logging example from
the previous section, this is usually not the case.

*However*, arbitrary code execution can also be achieved under one condition: [Pydantic](https://github.com/pydantic/pydantic) is installed in your environment.
This might seem surprising at first, and in fact no vulnerability in Pydantic is exploited in order to reach the RCE. To understand it, we first need to look
at how Python type hints are evaluated at runtime, and how generics are implemented.

## Type hints and generics

Let's go back in time a little. Type hints landed in Python 3.5, and generics came along with them:

```python
from typing import Generic, TypeVar

T = TypeVar("T")

class Box(Generic[T]):
    def __init__(self, item: T) -> None:
        self.item = item

int_box: Box[int] = Box(1)
```

Interestingly, generics got implemented using the same `[...]` [subscription](https://docs.python.org/3/reference/expressions.html#subscriptions) syntax.
For a static type checker, `Box[int]` is only syntax. But at runtime, it has to evaluate to something. So how do you make `Box[int]` work?

By adding a new `__class_getitem__()` method to the language [^classgetitem]. Under the hood, when creating a generic class, this method will get called
to produce what we call a [generic alias](https://docs.python.org/3/builtins/stdtypes.html#types-genericalias) (not relevant for our explanation):

```python
>>> BInt = Box[int]
>>> BInt == Box.__class_getitem__((int,))
True
```

It starts to get interesting as the [subscription](https://docs.python.org/3/reference/expressions.html#subscriptions) operation in the format string syntax
can also reach this `__class_getitem__()` method:

```python
>>> "{box.__class__[int]}".format(box=Box())
"Box[int]"
```

---

PEP 484 also came with [the promise](https://peps.python.org/pep-0484/#rationale-and-goals) that type hints would be introspectable at runtime. This is what
Pydantic (and later several other libraries like [FastAPI](https://github.com/fastapi/fastapi)) leveraged to perform runtime validation based on these type hints:

```python
from pydantic import BaseModel


class User(BaseModel):
    username: str


User(username=20)
#> Raises a ValidationError
```

Up until Python 3.14, annotations were *eagerly* evaluated by the interpreter. That is, if our `User` class was defined instead as:

```python
class User(BaseModel):
    organization: Organization
#> NameError: name 'Organization' is not defined

class Organization(BaseModel):
    name: str
```

`Organization` doesn't exist yet when the `User` class is created. To work around this, such annotations are usually wrapped in strings (e.g. `organization: "Organization"`).
The utilities used by Pydantic to perform runtime introspection of the type hints (e.g. the [`get_type_hints()`](https://docs.python.org/3/library/typing.html#typing.get_type_hints)
function) then rely on the [`eval()`](https://docs.python.org/3/builtins/functions.html#eval) function to resolve such string annotations.

`eval()` is dangerous, because its whole purpose is to execute the code provided to it (so `eval("1 + 1")` gives 2, and `eval("__import__('os').system('cmd')")` executes
any `cmd` on the host system). But in the context of type hints, every string annotation is (supposed to be) static/*not* user-controlled.

We are starting to see where this is going: the missing piece of the puzzle is how Pydantic handles generic classes. When a generic Pydantic class is defined:

```python
class Box(BaseModel, Generic[T]):
    item: T


Box[int](item="not_an_int")
#> Raises a ValidationError
```

Pydantic needs to understand what value `T` is supposed to take here to validate the `item` argument. In other words, it needs to "intercept" the `int`
type used in `Box[int]`, and to do so, it ships a [custom `__class_getitem__()` implementation](https://github.com/pydantic/pydantic/blob/v2.14.4/pydantic/main.py#L969).

Pydantic also needs to resolve any string annotation used when creating a generic class (e.g. `Box["int"]`), and you guessed it, it reaches `eval()` for this!
At runtime, `Box["__import__('os').system('cmd')"]` will happily execute, although the string content looks nothing like a valid type hint.

## From a `format()` call to the RCE

What we learned so far:

- The `format()` syntax allows attribute and subscription on the formatted object, on the assumption that these operations are free of side effects.
- Subscription of generic Pydantic classes can lead to arbitrary code execution.

Combining the two, we can easily obtain RCE under the [same conditions](#two-conditions) described earlier:

```python
from uuid import UUID

# Condition 1: the UUID class is *not* a builtin type:
uuid = UUID('1ff76f4d-a6e5-4eae-8c80-2d6338934a0d')

# Condition 2: the template string is user-controlled:
user_controlled_template = "{u.__init__.__globals__[sys].modules[pydantic].RootModel[__import__('os').system('id')]}"

user_controlled_template.format(u=uuid)
#> uid=0(root) gid=0(root) groups=0(root)
```

Let's break down the template string to understand better what is happening:

- `u.__init__.__globals__` gives us the module namespace dictionary of the `uuid` module, which happens to import `sys`.
- From [`sys.modules`](https://docs.python.org/3/library/sys.html#sys.modules), we can access any previously imported module, and in our case we want to reach `pydantic`.
- We access the Pydantic [`RootModel`](https://pydantic.dev/docs/validation/latest/concepts/models/#rootmodel-and-custom-root-types) class. This is a subclass of `BaseModel`
  which is already a generic class, so we don't even need the victim to have defined their own generic Pydantic class.
- We parameterize the `RootModel` with our arbitrary code to be executed.

We haven't mentioned this before, but a specificity of the string format syntax is that subscript keys are *never quoted*: whatever appears between the brackets is
taken literally as a string (to avoid any ambiguity with the quotes that may delimit the template string itself).

What makes this attack really smart is that when `RootModel[__import__('os').system('id')]` is evaluated by the syntax, it actually evaluates to
`RootModel["__import__('os').system('id')"]`, and Pydantic thus treats it as a string annotation to evaluate.

# Blast radius

Unlike the data disclosure, the RCE doesn't require the formatted data to be sent back to the attacker in order to be successful. This means a much wider range
of codebases could be affected. Actually, I learned about this issue from an [Anthropic OSS Scanner](https://red.anthropic.com/oss-scanner/) report we recently
got at Pydantic for our [Logfire SDK](https://github.com/pydantic/logfire) (this resulted in [two](https://github.com/pydantic/logfire/security/advisories/GHSA-jr2p-9px8-3rhq)
[critical](https://github.com/pydantic/logfire/security/advisories/GHSA-rgqf-mf77-7rcf) CVEs).

As part of this blog post, I conducted some research on around 100 open source Python products and libraries to look for vulnerable cases:

- ~90 of them are not affected (no `format()` call on user-controlled strings).
- ~10 of them have a use case involving user-controlled templates, but are using safe formatters. Out of these 10, 3 switched to safe formatting methods
  after disclosing a vulnerability.
- ~15 of them had close calls: user-controlled string template, but only [builtins](https://docs.python.org/3/library/builtins.html) are provided as arguments.

While we are still far from having a [Log4Shell](https://en.wikipedia.org/wiki/Log4Shell) Python situation, the RCE discovery opens up a new class of possible attacks,
and we have to be more careful about it.

# Detection

As `format()` calls are so commonly found in Python codebases, being able to reliably detect misuse of its API isn't trivial. At Pydantic, we initially wondered
if the parameterization of generic Pydantic models could be lazily evaluated:

```python
from pydantic import RootModel

RModel = RootModel["__import__('os').system('id')"]  # Nothing executed

RModel(...)  # Evaluates the string annotation
```

but this cannot reliably be implemented without breaking legitimate use cases that rely on the annotation being evaluated eagerly, at definition time [^forwardref].
Besides, it is perfectly legit for any library to do this kind of evaluation eagerly for runtime type checking purposes, and nothing can prevent another library
like Pydantic from doing the same in the future (if you are wondering, I checked the major libraries that evaluate type annotations at runtime, and none of them are affected today apart from Pydantic).

Another approach could be to adapt the [type stubs](https://typing.python.org/en/latest/spec/distributing.html#stub-files) used by static type checkers.
A while ago, [PEP 675](https://peps.python.org/pep-0675/) introduced the [`LiteralString`](https://docs.python.org/3/library/typing.html#typing.LiteralString) type,
precisely to address these kinds of security issues. In fact, the case of unsafe logging calls was [already mentioned](https://peps.python.org/pep-0675/#logging-format-string-injection)
in the PEP.

The current type definition of `str.format()` is:

```python
class str(Sequence[str]):
    ...

    @overload
    def format(self: LiteralString, *args: LiteralString, **kwargs: LiteralString) -> LiteralString: ...
    @overload
    def format(self, *args: object, **kwargs: object) -> str: ...
```

(the first overload is present so that `"literal formatted with {a}".format(a="other literal")` is still considered as a `LiteralString`).

We can be a bit more restrictive by using the following definition:

```python
# See below for allowed types
type SafeArg = str | bytes | int | float | bool | bytearray | None

class str(Sequence[str]):
    @overload
    def format(
        self: LiteralString,
        /,
        *args: LiteralString,
        **kwargs: LiteralString,
    ) -> LiteralString: ...

    @overload
    def format(
        self: LiteralString,
        /,
        *args: object,
        **kwargs: object,
    ) -> str: ...

    @overload
    def format(
        self,
        /,
        *args: SafeArg,
        **kwargs: SafeArg,
    ) -> str: ...
```

By only defining the last overload as being valid for any `str`, we essentially support the following with some limitations:

```python
"some literal with {arg}".format(arg=UUID(...))  # type check ✅ / safe ✅

class MyStr(str): ...

def func(user_input: str, arg: Any):
    user_input.format(arg1=1, arg2="data")  # type check ✅ / safe ✅
    user_input.format(arg=UUID(...))  # type check ❌ / safe ❌

    # Limitations:
    user_input.format(arg=arg)  # type check ✅ / safe ❌
    user_input.format(arg=MyStr("data"))  # type check ✅ / safe ❌
```

(some [active discussion](https://discuss.python.org/t/110658) about *exact types* would solve the last limitation).

> [!WARNING] Which builtin types to allow?
> We mentioned earlier that a `format()` call can't be exploited this way as long as its arguments are builtin types.
> This is a bit of a simplification, as there isn't a hard rule [^rule]. `str`, `bytes`, `int` and a bunch of others are safe today,
> but some containers like `dict` or `set` aren't, depending on what they contain.

If you want to try this out, all major static type checkers allow for custom typeshed stub files to be used.

{{< details summary="Using the modified stubs with Pyright, mypy, Pyrefly or ty" >}}

Clone the branch into a `.typeshed` directory at the root of your project.

```sh
git clone --depth 1 --branch literal-string-formatting https://github.com/Viicos/typeshed.git
```

Add the setting for your type checker to your project's `pyproject.toml`:

**Pyright**

```toml
[tool.pyright]
typeshedPath = "./.typeshed"
```

**mypy**

```toml
[tool.mypy]
custom_typeshed_dir = "./.typeshed"
```

**Pyrefly**

```toml
[tool.pyrefly]
typeshed-path = "./.typeshed"
```

**ty**

```toml
[tool.ty.environment]
typeshed = "./.typeshed"

[tool.ty.src]
# Skip the checkout when checking the whole project.
exclude = [".typeshed"]
```

Note that results may differ between each type checker. Some might not be able to catch all possible issues.

{{< /details >}}

We can also recommend enabling the [Ruff G004](https://docs.astral.sh/ruff/rules/logging-f-string/) rule.

# Remediation

As mentioned in the [Blast radius](#blast-radius) section, ~15% of the projects I came across were using the Python formatting API on user-controlled templates,
mostly to implement a user-facing feature. A few of them had remediation in place (often after a prior security report) by defining a "safe formatter" on top of a
[`string.Formatter`](https://docs.python.org/3/library/string.html#string.Formatter) subclass. But very few got it right: some were still vulnerable to DoS, and the
guarantees of the others could silently break with an innocent-looking code change.

The Python formatting API is simply not meant to be used on untrusted input, and trying to harden it into a "safe formatter" is looking at the problem from the wrong
end. However, I couldn't find any library aiming to be safe for this `{...}` syntax (there are some templating libraries out there, but they provide their own syntax),
so here is an implementation that *should* be safe:

```python
from string import Formatter


class SafeFormatter:
    def __init__(self, *, max_template_length: int = 16_384) -> None:
        self.max_template_length = max_template_length

    def render(self, template: str, /, **values: str) -> str:
        if len(template) > self.max_template_length:
            raise ValueError("Template too long")

        parts: list[str] = []
        remaining = 65_536
        for text, name, _, _ in Formatter().parse(template):
            if name is not None and (not name or name.isdecimal()):
                raise ValueError("Positional fields are not supported")
            # Treat the whole name as a key. Ignore conversions and format specs.
            value = "" if name is None else values[name]
            if type(value) is not str:
                raise TypeError("Expected a plain string")
            remaining -= len(text) + len(value)
            if remaining < 0:
                raise ValueError("Rendered prompt too long")
            parts.extend((text, value))

        return "".join(parts)


formatted = SafeFormatter().render(user_template, user_arg="value")
```

If you maintain a logging library such as [Loguru](https://loguru.readthedocs.io/en/stable/index.html) (which [already documents](https://loguru.readthedocs.io/en/stable/resources/recipes.html#security-considerations-when-using-loguru)
some security considerations) or [Structlog](https://www.structlog.org/en/stable/), I would recommend typing the format string parameter of your logging functions as `LiteralString`,
so that misuse is caught in your users' type checkers. Making use of [t-strings](https://docs.python.org/3/library/string.templatelib.html) (introduced in Python 3.14) might be a
safe alternative to also recommend.

Prior to writing this blog post, I reached out to the [Python Security Response Team](https://www.python.org/dev/security/) to check if they would be open to have mitigation implemented
in the language itself, e.g. by preventing `__class_getitem__()` calls in the string format mini-language. The team pointed out that this falls outside Python's
threat model, which is explicit about not providing a sandbox.

---

The [Anthropic OSS Scanner](https://red.anthropic.com/oss-scanner/) reports surfaced a genuinely new attack vector, and that is what stood out to us. It shows that
agents are now able to not only point at vulnerable code using existing CVEs, but also reason about it and chain it with other vulnerabilities or language behavior
to find even more critical security issues.

Thankfully, as a community, we now have the necessary tools to protect ourselves: linter rules, the stricter type stubs suggested above, and t-strings.
Now might be a good time to check your own codebase for `format()` calls on untrusted input!

[^jinja]: Say an application gives the user the ability to customize the emails sent to their customers by writing a [Jinja](https://jinja.palletsprojects.com/)
    template. If that template is rendered outside of a sandboxed environment, nothing prevents the user from going beyond the variables they were meant to use,
    with something like `{{ customer.__init__.__globals__ }}`. From there, reading secrets is only a few attribute accesses away.

[^pyformat]: See also the great https://pyformat.info/ website providing concrete examples.

[^emailthread]: Interestingly, there was an [email thread](https://mail.python.org/pipermail/python-3000/2007-June/thread.html#8507) at the time discussing the potential security issues that could arise by allowing attribute and item access.
    I'm wondering whether the maintainers realized at the time how much broader the scope actually was, and that it could lead to arbitrary data access.

[^classgetitem]: Note for advanced readers: when [PEP 484](https://peps.python.org/pep-0484/) was initially implemented, it instead relied on `__getitem__()` being implemented on metaclasses. [PEP 560](https://peps.python.org/pep-0560/)
    later came to solve performance issues and many hacks present around the initial implementation.

[^forwardref]: For instance, if `RModel` were to be defined in a function scope and immediately returned, and would reference a local of the function as a forward reference, only eager evaluation can support this use case.

[^rule]: There is no documented guarantee here, and nothing prevents it from changing. Builtin types are safe today because they are implemented in C: walking their attributes only gives you other C-level objects. The whole exploit relies
  on reaching a pure-Python object (a function, a module, anything with a `__globals__`) to escape. CPython could, at any point, add a new dunder to a builtin type that hands out such an object through attribute or item access.
