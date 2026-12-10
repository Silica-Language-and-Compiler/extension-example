# The extension-example Specification

<!--
TEMPLATE: This file is the specification of an extension. It ships inside the release zip, so
every project that installs the extension has it at ext/<name>/SPEC.md, and AI agents read it to
learn how to use the library. Write it for a reader who knows Silica (the language
specification, `silica spec`) but has never seen this extension.

Keep the numbered structure: sections are cited as §N.M, the way the language specification is
cited. Replace the sample content for `example_math` with your own modules. Delete these
TEMPLATE comments when you are done. tools/package.sh refuses to release a module listed in
silica.bom [modules].exports that this document does not mention as `module_name`.
-->

## Related Documents

| Document | Purpose |
|----------|---------|
| [README.md](README.md) | What the extension is, how to build, test and release it |
| [silica.bom](silica.bom) | The bill of materials: name, version, supported compilers and targets, exported modules, dependencies |
| Silica language specification (`silica spec --path`) | The language itself. This document cites it as "Silica §N.M" |

---

## How to Read This Document

<!-- TEMPLATE: Keep this section. It tells an AI agent where to look first. -->

- §1 says what the extension is for and what it needs. Read it first.
- §2 lists every module you may `use`, and §4 every function, with its exact signature, effects and failure behaviour. Code that calls a function not listed in §4 is wrong.
- §9 lists what must not be done. Check generated code against it.
- Signatures are written as Silica declares them. A call from another module is qualified with `@` (Silica §2.2.4, §19.3): `example_math@gcd(12, 18)`.

---

## 1. Introduction

### 1.1 Overview

<!-- TEMPLATE: Two or three sentences: what problem the extension solves, and for whom. -->

`extension-example` is the template every Silica extension starts from (`silica init --extension`). Its sample library, `example_math`, provides small pure integer functions: clamping, greatest common divisor, division that cannot crash, and parity.

### 1.2 Design Principles

<!-- TEMPLATE: The rules the library follows. Users rely on them, so state only what is true. -->

- **Pure by default**: no exported function has an effect (Silica §9). Each one can be called from any context, including inside a `case` arm or another pure function.
- **Fail soft, never fail silent**: a function that can fail returns a `(boolean, value)` pair. `false` means the value is meaningless and must not be used (§7).
- **No allocation**: nothing here allocates, so no `mem(<space>)` effect is needed (Silica §12).
- **Recursion only**: like all Silica code, loops are written as recursion (Silica §1.2).

### 1.3 Supported Compilers and Targets

<!-- TEMPLATE: Keep this in step with silica.bom [silica]. -->

| Item | Value |
|------|-------|
| Oldest compiler release tested | 999894 |
| Host targets | `macos-applesilicon`, `linux-aarch64`, `linux-x86_64` |
| Board targets | Any: the library uses no platform module |
| Dependencies | None |

### 1.4 Installation

#### 1.4.1 Installing with the CLI

```bash
silica install extension-example              # the latest release, into ./ext/example/
silica install extension-example -v v0.1.0    # a given release
```

The `extension-` prefix may be left out: `silica install` adds it to a plain name.

#### 1.4.2 Module Resolution

A folder build compiles every `.silica` file under the project folder, `ext/` included, so after installation `use example_math;` resolves with no further setup. Module names come from file names (Silica §19.1.1); a project must not have its own module named `example_math`.

---

## 2. Modules

### 2.1 Module Summary

<!-- TEMPLATE: One row per module in silica.bom [modules].exports. Internal modules are not listed. -->

| Module | Purpose | Effects | Section |
|--------|---------|---------|---------|
| `example_math` | Pure integer helpers | none | §2.2, §4 |

### 2.2 `example_math`

#### 2.2.1 Purpose

Integer helpers that are missing from the standard library and are useful in index arithmetic, ratios and range checks.

#### 2.2.2 Exports

| Export | Signature | Effects | Can fail |
|--------|-----------|---------|----------|
| `clamp/3` | `fn clamp(x: int64, lo: int64, hi: int64) -> int64` | none | no |
| `gcd/2` | `fn gcd(a: int64, b: int64) -> int64` | none | no |
| `safe_div/2` | `fn safe_div(a: int64, b: int64) -> (boolean, int64)` | none | yes: `b == 0` |
| `is_even/1` | `fn is_even(x: int64) -> boolean` | none | no |

#### 2.2.3 Dependencies

None. The module `use`s nothing.

---

## 3. Types and Shapes

<!-- TEMPLATE: Silica has no type aliases or user-defined types (Silica §3.4.2): every type is
written inline. List the inline record and tuple shapes your API passes around, so callers can
copy them exactly. -->

### 3.1 Value Types

All values are `int64` or `boolean` (Silica §4). Arithmetic follows Silica's `int64` rules; no function here checks for overflow.

### 3.2 Result Pairs

A function that can fail returns:

```silica
(boolean, int64)
```

| Field | Meaning |
|-------|---------|
| first | `true` when the second field is a valid result |
| second | the result; `0` when the first field is `false` |

Destructure it before use:

```silica
pair: (boolean, int64) <- example_math@safe_div(a, b);
(ok: boolean, q: int64) <- pair;
```

---

## 4. Functions

<!-- TEMPLATE: One subsection per exported function, each with the same five headings. Write
the semantics as rules, including every edge case, so the reader never has to guess. -->

### 4.1 `example_math@clamp/3`

#### 4.1.1 Signature

```silica
fn clamp(x: int64, lo: int64, hi: int64) -> int64
```

#### 4.1.2 Semantics

1. When `x < lo`, the result is `lo`.
2. When `x > hi`, the result is `hi`, unless `hi < lo`, in which case it is `lo`.
3. Otherwise the result is `x`.

#### 4.1.3 Effects

None.

#### 4.1.4 Failure Behaviour

Cannot fail. An empty range (`lo > hi`) is not an error: every result is `lo`.

#### 4.1.5 Example

```silica
example_math@clamp(250, 0, 100)   // 100
example_math@clamp(0 - 5, 0, 100) // 0
```

### 4.2 `example_math@gcd/2`

#### 4.2.1 Signature

```silica
fn gcd(a: int64, b: int64) -> int64
```

#### 4.2.2 Semantics

The greatest common divisor of `|a|` and `|b|`, computed with Euclid's algorithm. The result is never negative. `gcd(x, 0)` is `|x|`, and `gcd(0, 0)` is `0`.

#### 4.2.3 Effects

None.

#### 4.2.4 Failure Behaviour

Cannot fail. The smallest `int64` has no positive counterpart, so the result for it is unspecified: do not pass it.

#### 4.2.5 Example

```silica
example_math@gcd(84, 36)      // 12
example_math@gcd(0 - 12, 18)  // 6
```

### 4.3 `example_math@safe_div/2`

#### 4.3.1 Signature

```silica
fn safe_div(a: int64, b: int64) -> (boolean, int64)
```

#### 4.3.2 Semantics

`(true, a / b)` with the quotient rounded toward zero, as Silica's `/` rounds. When `b == 0` the result is `(false, 0)`.

#### 4.3.3 Effects

None.

#### 4.3.4 Failure Behaviour

Returns `(false, 0)` for a zero divisor instead of crashing the actor (§7).

#### 4.3.5 Example

```silica
pair: (boolean, int64) <- example_math@safe_div(17, 5);   // (true, 3)
(ok: boolean, q: int64) <- pair;
```

### 4.4 `example_math@is_even/1`

#### 4.4.1 Signature

```silica
fn is_even(x: int64) -> boolean
```

#### 4.4.2 Semantics

`true` when `x % 2 == 0`. Negative numbers follow the same rule: `is_even(0 - 4)` is `true`.

#### 4.4.3 Effects

None.

#### 4.4.4 Failure Behaviour

Cannot fail.

#### 4.4.5 Example

```silica
example_math@is_even(4)   // true
```

---

## 5. Effects and Capabilities

<!-- TEMPLATE: Every effect an exported function declares (Silica §9.1), why it needs it, and
what a caller's own sequence must declare to call it. If the extension has `dangerous_*` (FFI)
modules, say which, and what C library or sidecar they need at link time. -->

`example_math` declares no effects and needs no capability. It has no `dangerous_*` modules and links no C code.

---

## 6. Actors and Messages

<!-- TEMPLATE: For each actor the extension spawns or expects: its behaviour, the messages it
accepts (exact shapes), the replies it sends, and how it should be supervised (Silica §15, §16).
Delete this section's body and write "None." when there are none. -->

None. The extension spawns no actors and sends no messages.

---

## 7. Error Handling

<!-- TEMPLATE: How each failure reaches the caller. Silica's motto is "fail soft, never fail
silent" (Silica §25): say which failures are values, which crash the calling actor (and so go
to its supervisor), and which are compile-time errors. -->

### 7.1 Failure Model

No function in this extension crashes the calling actor. Failures that the caller must handle are returned as result pairs (§3.2).

### 7.2 Failure Table

| Function | Condition | Result |
|----------|-----------|--------|
| `safe_div/2` | `b == 0` | `(false, 0)` |

---

## 8. Examples

### 8.1 Minimal Program

```silica
use example_math;

fn main() -> atom {
    sequence proc[device_io]
        _: atom <- print_int64(example_math@gcd(84, 36));
        _: atom <- println("")
    produces
        pure :ok
    end
}
```

```console
$ silica install extension-example
$ silica run .
12
```

### 8.2 Testing Code That Uses the Extension

A test is a `*_test.silica` file whose `main` returns `:ok` (`silica test <folder>`). Put the test next to the module it tests, so the build finds the module as a sibling. This repository's own tests are in `src/example_math_test.silica`.

---

## 9. Anti-Patterns (Must Not)

<!-- TEMPLATE: Mistakes a reader, or an AI agent, is likely to make with this library, each with
the correct form. This section is the most useful one for generated code: keep it current. -->

| Must not | Instead |
|----------|---------|
| Use the second field of a `safe_div` result without checking the first | Destructure the pair and branch on the `boolean` (§3.2) |
| Write `a / b` when `b` may be zero | `example_math@safe_div(a, b)` |
| Call `example_math` functions without the module qualifier from another module | `example_math@clamp(x, lo, hi)` (Silica §19.3) |
| Copy a module from `ext/` into the project and edit it | Install a new release; a local edit is lost on `silica install` |
| Name a project module `example_math` | Choose another name: module names must be unique in a build |

---

## 10. Versioning and Compatibility

### 10.1 Version Numbers

Releases are tagged `vMAJOR.MINOR.PATCH`. Every merge into `main` releases the next patch. A release that removes or changes an export raises MAJOR; one that adds an export raises MINOR. The version of an installed copy is in `ext/example/silica.bom`.

### 10.2 Stability of Exports

Every export listed in §2 is stable within a major version: its name, arity, signature, effects and failure behaviour do not change.

### 10.3 Changelog

<!-- TEMPLATE: Newest first. One line per user-visible change, with the section it affects. -->

| Version | Change |
|---------|--------|
| 0.1.0 | First release: `example_math` with `clamp/3`, `gcd/2`, `safe_div/2`, `is_even/1` (§4) |

---

## Appendix A. Quick Reference

```silica
use example_math;

example_math@clamp(x, lo, hi)   // -> int64             §4.1
example_math@gcd(a, b)          // -> int64, >= 0       §4.2
example_math@safe_div(a, b)     // -> (boolean, int64)  §4.3
example_math@is_even(x)         // -> boolean           §4.4
```
