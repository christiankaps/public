# clang-tidy rollout for C++98

- **New or modified code** — Apply [Stage 5](#stage-5) immediately.
- **Existing code** — Start at [Stage 1](#stage-1) and advance one component at a time.

| Stage | Focus | Total checks |
|---|---|---:|
| [1](#stage-1) | Critical defects | 42 |
| [2](#stage-2) | Functional defects | 79 |
| [3](#stage-3) | Robustness | 182 |
| [4](#stage-4) | Maintainability | 231 |
| [5](#stage-5) | Full checks and naming | 288 |

Each YAML block is self-contained and includes all earlier stages. The tables for Stages 2–4 show only additions.

Prefer complete groups and subgroups. For a partial group, list the checks to enable. Use the group with exclusions only if you select **more than 50%** of its [registered names](ClangTidyManual.md#check-groups) and save lines.

[clang-tidy 23.1.1 check counts](ClangTidyManual.md#checks-by-earliest-rollout-phase)

<a id="stage-1"></a>

## Stage 1 · Critical defects

| Check or group | Review focus |
|---|---|
| `clang-diagnostic-*` | Compiler warnings such as `unsignedValue < 0`. |
| `clang-analyzer-core.*` | Null dereferences, invalid shifts, division by zero, uninitialized reads. |
| `clang-analyzer-cplusplus.*` | Use after `delete`, leaks and pure virtual calls. |
| `clang-analyzer-unix.*` | Allocation, stream and C string errors. |
| `clang-analyzer-security.ArrayBound` | Out-of-bounds reads and writes. |
| `bugprone-unused-raii` | Premature lock release. |
| `bugprone-inaccurate-erase` | Single-element `erase` after `remove`. |
| `bugprone-macro-repeated-side-effects` | Repeated evaluation of `i++`. |
| `bugprone-undefined-memory-manipulation` | `memset` on a polymorphic object. |
| `bugprone-suspicious-memset-usage` | Swapped arguments or zero bytes written. |

<details>
<summary>Stage 1 YAML · 42 checks</summary>

```yaml
Checks: >-
  -*,
  clang-diagnostic-*,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.ArrayBound,
  bugprone-unused-raii,
  bugprone-inaccurate-erase,
  bugprone-macro-repeated-side-effects,
  bugprone-undefined-memory-manipulation,
  bugprone-suspicious-memset-usage
ExtraArgs: [-Wtautological-unsigned-zero-compare]
```

</details>

<a id="stage-2"></a>

## Stage 2 · Functional defects

| Added checks | Review focus |
|---|---|
| `clang-analyzer-deadcode.*` | Unused assignments. |
| Rest of `clang-analyzer-security.*` | Invalid pointer operations and unsafe library calls. |
| `bugprone-assignment-*` | Accidental assignment in conditions. |
| `bugprone-sizeof-*` | Pointer size used as buffer size. |
| Rest of `bugprone-suspicious-*` | Faulty comparisons, reallocation errors and stray semicolons. |
| `bugprone-unhandled-*` | Missed self-assignment, allocation failures or control paths. |
| `bugprone-narrowing-conversions` | Loss of range or precision. |
| `bugprone-implicit-widening-of-multiplication-result` | Overflow before widening. |

<details>
<summary>Stage 2 YAML · 79 checks (+37)</summary>

```yaml
Checks: >-
  -*,
  clang-diagnostic-*,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  clang-analyzer-deadcode.*,
  bugprone-unused-raii,
  bugprone-inaccurate-erase,
  bugprone-macro-repeated-side-effects,
  bugprone-undefined-memory-manipulation,
  bugprone-suspicious-*,
  bugprone-assignment-*,
  bugprone-sizeof-*,
  bugprone-unhandled-*,
  bugprone-narrowing-conversions,
  bugprone-implicit-widening-of-multiplication-result
ExtraArgs: [-Wtautological-unsigned-zero-compare]
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'all'
```

</details>

<a id="stage-3"></a>

## Stage 3 · Robustness

| Added checks | Review focus |
|---|---|
| `clang-analyzer-optin.core.*` | Invalid enum values, fixed addresses and variadic arguments. |
| `clang-analyzer-optin.cplusplus.*` | Uninitialized members and virtual calls during construction or destruction. |
| `clang-analyzer-optin.taint.*` | Unchecked allocation sizes or divisors. |
| Rest of `bugprone-*` except `reserved-identifier` | Ignored results, exception and lifetime errors. |
| `cppcoreguidelines-pro-*` | Bounds, casts, unions and member initialization. |
| `cppcoreguidelines-init-variables`<br>`cppcoreguidelines-interfaces-global-init` | Uninitialized variables and global initialization order. |
| `cppcoreguidelines-slicing`<br>`cppcoreguidelines-special-member-functions`<br>`cppcoreguidelines-virtual-class-destructor` | Slicing, incomplete copies and unsafe destruction. |
| `cppcoreguidelines-prefer-member-initializer`<br>`cppcoreguidelines-no-malloc` | Assignment in constructors and manual allocation. |
| `cppcoreguidelines-avoid-*` except `c-arrays` and `magic-numbers` | `const` or reference members, mutable globals, `goto` and `do-while`. |

<details>
<summary>Stage 3 YAML · 182 checks (+103)</summary>

```yaml
Checks: >-
  -*,
  clang-diagnostic-*,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  clang-analyzer-deadcode.*,
  clang-analyzer-optin.core.*,
  clang-analyzer-optin.cplusplus.*,
  clang-analyzer-optin.taint.*,
  bugprone-*,
  -bugprone-reserved-identifier,
  cppcoreguidelines-pro-*,
  cppcoreguidelines-init-variables,
  cppcoreguidelines-interfaces-global-init,
  cppcoreguidelines-slicing,
  cppcoreguidelines-special-member-functions,
  cppcoreguidelines-virtual-class-destructor,
  cppcoreguidelines-prefer-member-initializer,
  cppcoreguidelines-no-malloc,
  cppcoreguidelines-avoid-*,
  -cppcoreguidelines-avoid-c-arrays,
  -cppcoreguidelines-avoid-magic-numbers
ExtraArgs: [-Wtautological-unsigned-zero-compare]
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'all'
```

</details>

<a id="stage-4"></a>

## Stage 4 · Maintainability

| Added checks | Review focus |
|---|---|
| `misc-*` except `confusable-identifiers` and `misleading-identifier` | Include cycles, unused declarations and redundant expressions. |
| `performance-*` except the `faster-string-find` alias | Unnecessary copies and costly operations. |
| `portability-*` | Compiler and library dependencies. |
| `clang-analyzer-optin.performance.Padding`<br>`clang-analyzer-optin.portability.*` | Excess padding and zero-byte allocations. |
| `modernize-avoid-c-style-cast`<br>`modernize-avoid-setjmp-longjmp`<br>`modernize-avoid-variadic-functions` | Unsafe casts, skipped destructors and unchecked arguments. |
| `modernize-deprecated-*`<br>`modernize-macro-to-enum`<br>`modernize-redundant-void-arg`<br>`modernize-use-bool-literals` | Old headers and aliases, integer macros, `(void)` and integer literals converted to `bool`. |
| `modernize-use-starts-ends-with` | Indirect prefix or suffix tests on custom strings. |
| `readability-braces-around-statements`<br>`readability-duplicate-include` | Missing braces and repeated includes. |

<details>
<summary>Stage 4 YAML · 231 checks (+49)</summary>

```yaml
Checks: >-
  -*,
  clang-diagnostic-*,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  clang-analyzer-deadcode.*,
  clang-analyzer-optin.*,
  -clang-analyzer-optin.mpi.*,
  -clang-analyzer-optin.osx.*,
  -clang-analyzer-optin.performance.GCDAntipattern,
  bugprone-*,
  -bugprone-reserved-identifier,
  cppcoreguidelines-pro-*,
  cppcoreguidelines-init-variables,
  cppcoreguidelines-interfaces-global-init,
  cppcoreguidelines-slicing,
  cppcoreguidelines-special-member-functions,
  cppcoreguidelines-virtual-class-destructor,
  cppcoreguidelines-prefer-member-initializer,
  cppcoreguidelines-no-malloc,
  cppcoreguidelines-avoid-*,
  -cppcoreguidelines-avoid-c-arrays,
  -cppcoreguidelines-avoid-magic-numbers,
  misc-*,
  -misc-confusable-identifiers,
  -misc-misleading-identifier,
  performance-*,
  -performance-faster-string-find,
  portability-*,
  modernize-avoid-c-style-cast,
  modernize-avoid-setjmp-longjmp,
  modernize-avoid-variadic-functions,
  modernize-deprecated-*,
  modernize-macro-to-enum,
  modernize-redundant-void-arg,
  modernize-use-bool-literals,
  modernize-use-starts-ends-with,
  readability-braces-around-statements,
  readability-duplicate-include
ExtraArgs: [-Wtautological-unsigned-zero-compare]
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'all'
```

</details>

<a id="stage-5"></a>

## Stage 5 · Full checks

| Full selection | Review focus |
|---|---|
| `clang-diagnostic-*` | Compiler warnings and shadowed names. |
| `clang-analyzer` subgroups from Stages 1–4 | Memory, resource and control flow errors. |
| `bugprone-*` and `misc-*` | Logic errors, reserved names and similar-looking identifiers. |
| `cppcoreguidelines` checks from Stage 3 | Bounds, casts, initialization and class design. |
| `performance`, `portability` and `modernize` from Stage 4 | Costly operations, platform dependencies and C idioms. |
| `readability-*` | Control flow and declarations, plus the checks below. |
| `readability-identifier-naming` | Use [NAME-030](Cpp98Handbook.md#name-030) defaults where project conventions leave gaps. See [naming options](ClangTidyManual.md#checking-names). |
| `readability-magic-numbers` | Unexplained literals. Review `0`, `1` and `-1` manually under [NUM-030](Cpp98Handbook.md#num-030). |
| `readability-function-cognitive-complexity` | Complexity **above 25**. |
| `readability-function-size` | **More than 80 statements**. |

<details>
<summary>Stage 5 YAML · 288 checks (+57) and naming rules</summary>

```yaml
FormatStyle: none
Checks: >-
  -*,
  clang-diagnostic-*,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  clang-analyzer-deadcode.*,
  clang-analyzer-optin.*,
  -clang-analyzer-optin.mpi.*,
  -clang-analyzer-optin.osx.*,
  -clang-analyzer-optin.performance.GCDAntipattern,
  bugprone-*,
  cppcoreguidelines-pro-*,
  cppcoreguidelines-init-variables,
  cppcoreguidelines-interfaces-global-init,
  cppcoreguidelines-slicing,
  cppcoreguidelines-special-member-functions,
  cppcoreguidelines-virtual-class-destructor,
  cppcoreguidelines-prefer-member-initializer,
  cppcoreguidelines-no-malloc,
  cppcoreguidelines-avoid-*,
  -cppcoreguidelines-avoid-c-arrays,
  -cppcoreguidelines-avoid-magic-numbers,
  misc-*,
  performance-*,
  -performance-faster-string-find,
  portability-*,
  modernize-avoid-c-style-cast,
  modernize-avoid-setjmp-longjmp,
  modernize-avoid-variadic-functions,
  modernize-deprecated-*,
  modernize-macro-to-enum,
  modernize-redundant-void-arg,
  modernize-use-bool-literals,
  modernize-use-starts-ends-with,
  readability-*
ExtraArgs: [-Wtautological-unsigned-zero-compare, -Wshadow]
HeaderFilterRegex: '.*'
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'all'
  readability-magic-numbers.IgnoredIntegerValues: '1'
  readability-magic-numbers.IgnoredFloatingPointValues: '1.0'
  readability-magic-numbers.IgnoreBitFieldsWidths: false
  readability-function-cognitive-complexity.Threshold: 25
  readability-function-size.StatementThreshold: 80
  readability-trailing-comma.MultiLineCommaPolicy: Ignore
  readability-operators-representation.BinaryOperators: '&&;&=;&;|;~;!;!=;||;|=;^;^='
  readability-operators-representation.OverloadedOperators: '&&;&=;&;|;~;!;!=;||;|=;^;^='

  # Naming rules for source files and included headers
  readability-identifier-naming.GetConfigPerFile: false
  # Types and enumerators
  readability-identifier-naming.ClassCase: CamelCase
  readability-identifier-naming.StructCase: CamelCase
  readability-identifier-naming.UnionCase: CamelCase
  readability-identifier-naming.EnumCase: CamelCase
  readability-identifier-naming.EnumConstantCase: CamelCase
  readability-identifier-naming.TemplateParameterCase: CamelCase
  readability-identifier-naming.TypedefCase: CamelCase
  readability-identifier-naming.TypedefIgnoredRegexp: '(value_type|size_type|iterator|const_iterator)'
  # Functions, variables and members
  readability-identifier-naming.FunctionCase: camelBack
  readability-identifier-naming.ParameterCase: camelBack
  readability-identifier-naming.VariableCase: camelBack
  readability-identifier-naming.MemberCase: camelBack
  readability-identifier-naming.MemberSuffix: '_'
  readability-identifier-naming.ClassMemberCase: camelBack
  readability-identifier-naming.ClassMemberSuffix: '_'
  # Named constants
  readability-identifier-naming.GlobalConstantCase: CamelCase
  readability-identifier-naming.GlobalConstantPrefix: k
  readability-identifier-naming.ClassConstantCase: CamelCase
  readability-identifier-naming.ClassConstantPrefix: k
  readability-identifier-naming.ClassConstantSuffix: '_'
```

</details>

---

*Free to read. No additional reuse rights are granted for the text, code or illustrations.*
