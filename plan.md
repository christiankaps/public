# clang-tidy rollout for C++98

Start existing components at [Stage 1](#stage-1). Use [Stage 5](#stage-5) for new components and for changes to existing code.

| Stage | Added | Total | What changes |
|---|---:|---:|---|
| [1 · Critical defects](#stage-1) | 38 | 38 | Start with warnings that almost always indicate unintended or undefined behavior. |
| [2 · Functional defects](#stage-2) | +41 | 79 | Check arithmetic, buffer sizes, conditions and library calls. |
| [3 · Robustness](#stage-3) | +102 | 181 | Check object lifetimes, initialization and error handling. |
| [4 · Maintainability](#stage-4) | +50 | 231 | Check includes, performance, portability and buffer API use. Show all enabled compiler warnings. |
| [5 · Full checks](#stage-5) | +57 | 288 | Check naming, readability, complexity and shadowed names. |

**To switch the whole component**, replace its `.clang-tidy` configuration with the **complete YAML block** for the next stage. Merge any project-specific checks and options into the corresponding keys before saving.

Run clang-tidy with C++98 compile commands (for example, `-std=c++98`). A newer language mode can activate additional checks in `cppcoreguidelines-*` and `modernize-*`.

All stages include findings from non-system headers. The tables count each check at the first stage where it can report in C++98 with clang-tidy 23.1.1. Compiler warnings are separate.

**To review changed lines**, save the Stage 5 YAML as `stage5.yaml`. Keep the component's `.clang-tidy` unchanged. This example uses the compile command for `sample.cpp` in `build/compile_commands.json` and shows findings for lines 20–28.

```sh
clang-tidy -p build --config-file=stage5.yaml \
  --line-filter='[{"name":"sample.cpp","lines":[[20,28]]}]' sample.cpp
```

Omit `--line-filter` for a new file. Keep scanning the whole component at its current stage to catch problems outside the edited lines.

<a id="stage-1"></a>

## Stage 1 · Critical defects

| Group | Added | What to look for |
|---|---:|---|
| `clang-analyzer-core` | 15 | Null dereferences, uninitialized reads, invalid shifts and division by zero. |
| `clang-analyzer-cplusplus` | 7 | Use after `delete`, memory leaks and pure virtual calls. |
| `clang-analyzer-unix` | 8 | Double frees, mismatched deallocation, invalid streams and C string errors. |
| `clang-analyzer-security` | 2 | Out-of-bounds access, use of an uninitialized or released `va_list` and missing `va_end` calls. |
| `bugprone` | 6 | Premature lock release, incorrect `erase` calls, repeated macro side effects, macro statements outside the intended branch or loop, and unsafe memory operations. |

**Compiler warnings.** Stage 1 checks for missing returns, uninitialized reads and unsequenced operations such as `i++ + i`. It also flags invalid format specifiers and missing or mismatched arguments in calls such as `printf`. `-Wlifetime-safety-permissive` flags dangling pointers, such as a pointer used after a local variable goes out of scope. `-Wfortify-source` warns when Clang detects a buffer overflow, such as a call to `memcpy` that copies nine bytes into an eight-byte array.

**Stage 1 · Complete `.clang-tidy`**

```yaml
Checks: >-
  -*,
  clang-diagnostic-return-type,
  clang-diagnostic-uninitialized,
  clang-diagnostic-sometimes-uninitialized,
  clang-diagnostic-unsequenced,
  clang-diagnostic-format,
  clang-diagnostic-format-insufficient-args,
  clang-diagnostic-format-invalid-specifier,
  clang-diagnostic-lifetime-safety-*,
  clang-diagnostic-fortify-source,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.Malloc,
  clang-analyzer-unix.MismatchedDeallocator,
  clang-analyzer-unix.StdCLibraryFunctions,
  clang-analyzer-unix.Stream,
  clang-analyzer-unix.Vfork,
  clang-analyzer-unix.cstring.NotNullTerminated,
  clang-analyzer-unix.cstring.NullArg,
  clang-analyzer-unix.cstring.UninitializedRead,
  clang-analyzer-security.ArrayBound,
  clang-analyzer-security.VAList,
  bugprone-unused-raii,
  bugprone-inaccurate-erase,
  bugprone-macro-repeated-side-effects,
  bugprone-multiple-statement-macro,
  bugprone-undefined-memory-manipulation,
  bugprone-suspicious-memset-usage
ExtraArgs:
  - -Wreturn-type
  - -Wuninitialized
  - -Wunsequenced
  - -Wformat
  - -Wlifetime-safety-permissive
  - -Wfortify-source
```

<a id="stage-2"></a>

## Stage 2 · Functional defects

| Group | Added | What to look for |
|---|---:|---|
| `clang-analyzer-security` | 17 | Unsafe buffer operations, invalid pointer arithmetic and unchecked library calls. |
| `clang-analyzer-unix` | 6 | Blocking calls under a lock, incorrect `errno` handling and wrong allocation or string sizes. |
| `clang-analyzer-deadcode` | 1 | Assignments whose values are never read. |
| `bugprone` | 17 | Assignment in conditions, incorrect `sizeof`, narrowing conversions, overflow and unsafe self-assignment. |

**Buffer APIs.** In Stages 2 and 3, `ReportMode: actionable` limits `DeprecatedOrUnsafeBufferHandling` to builds with C11 bounds-checking functions (Annex K). This check stays silent in C++98. The Stage 1 overflow checks remain active.

**Compiler warnings.** Stage 2 adds warnings for array bounds, invalid shifts, integer overflow, division by zero and lossy conversions. It also checks for uninitialized reads across separate conditions and flags comparisons such as `count < 0` when `count` is unsigned.

**Stage 2 · Complete `.clang-tidy`**

```yaml
Checks: >-
  -*,
  clang-diagnostic-return-type,
  clang-diagnostic-uninitialized,
  clang-diagnostic-sometimes-uninitialized,
  clang-diagnostic-unsequenced,
  clang-diagnostic-format,
  clang-diagnostic-format-insufficient-args,
  clang-diagnostic-format-invalid-specifier,
  clang-diagnostic-lifetime-safety-*,
  clang-diagnostic-fortify-source,
  clang-diagnostic-array-bounds,
  clang-diagnostic-division-by-zero,
  clang-diagnostic-integer-overflow,
  clang-diagnostic-shift-count-negative,
  clang-diagnostic-shift-count-overflow,
  clang-diagnostic-constant-conversion,
  clang-diagnostic-literal-conversion,
  clang-diagnostic-tautological-unsigned-zero-compare,
  clang-diagnostic-conditional-uninitialized,
  clang-analyzer-core.*,
  clang-analyzer-cplusplus.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  clang-analyzer-deadcode.*,
  bugprone-unused-raii,
  bugprone-inaccurate-erase,
  bugprone-macro-repeated-side-effects,
  bugprone-multiple-statement-macro,
  bugprone-undefined-memory-manipulation,
  bugprone-suspicious-*,
  bugprone-assignment-*,
  bugprone-sizeof-*,
  bugprone-unhandled-*,
  bugprone-narrowing-conversions,
  bugprone-implicit-widening-of-multiplication-result
ExtraArgs:
  - -Wreturn-type
  - -Wuninitialized
  - -Wunsequenced
  - -Wformat
  - -Wlifetime-safety-permissive
  - -Wfortify-source
  - -Warray-bounds
  - -Wdivision-by-zero
  - -Winteger-overflow
  - -Wshift-count-negative
  - -Wshift-count-overflow
  - -Wconstant-conversion
  - -Wliteral-conversion
  - -Wtautological-unsigned-zero-compare
  - -Wconditional-uninitialized
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'actionable'
```

<a id="stage-3"></a>

## Stage 3 · Robustness

| Group | Added | What to look for |
|---|---:|---|
| `bugprone` | 72 | Ignored return values, exception handling errors and dangling references. |
| `cppcoreguidelines` | 22 | Unsafe casts, unchecked indexing, uninitialized members, object slicing and unsafe destruction. |
| `clang-analyzer-optin` | 8 | Invalid enum values, virtual calls during construction and unchecked input used as a size or divisor. |

**Compiler warnings.** Stage 3 adds warnings for returning addresses of local objects, mismatched `new` and `delete`, and insecure format strings. It also checks initialization order, hidden virtual functions and unsafe deletion through base pointers.

**Stage 3 · Complete `.clang-tidy`**

```yaml
Checks: >-
  -*,
  clang-diagnostic-return-type,
  clang-diagnostic-uninitialized,
  clang-diagnostic-sometimes-uninitialized,
  clang-diagnostic-unsequenced,
  clang-diagnostic-format,
  clang-diagnostic-format-insufficient-args,
  clang-diagnostic-format-invalid-specifier,
  clang-diagnostic-lifetime-safety-*,
  clang-diagnostic-fortify-source,
  clang-diagnostic-array-bounds,
  clang-diagnostic-division-by-zero,
  clang-diagnostic-integer-overflow,
  clang-diagnostic-shift-count-negative,
  clang-diagnostic-shift-count-overflow,
  clang-diagnostic-constant-conversion,
  clang-diagnostic-literal-conversion,
  clang-diagnostic-tautological-unsigned-zero-compare,
  clang-diagnostic-conditional-uninitialized,
  clang-diagnostic-return-stack-address,
  clang-diagnostic-mismatched-new-delete,
  clang-diagnostic-reorder-ctor,
  clang-diagnostic-overloaded-virtual,
  clang-diagnostic-format-security,
  clang-diagnostic-delete-*-non-virtual-dtor,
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
  cppcoreguidelines-*,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-c-copy-assignment-signature,
  -cppcoreguidelines-explicit-constructor,
  -cppcoreguidelines-macro-to-enum,
  -cppcoreguidelines-narrowing-conversions,
  -cppcoreguidelines-non-private-member-variables-in-classes
ExtraArgs:
  - -Wreturn-type
  - -Wuninitialized
  - -Wunsequenced
  - -Wformat
  - -Wlifetime-safety-permissive
  - -Wfortify-source
  - -Warray-bounds
  - -Wdivision-by-zero
  - -Winteger-overflow
  - -Wshift-count-negative
  - -Wshift-count-overflow
  - -Wconstant-conversion
  - -Wliteral-conversion
  - -Wtautological-unsigned-zero-compare
  - -Wconditional-uninitialized
  - -Wreturn-stack-address
  - -Wmismatched-new-delete
  - -Wreorder-ctor
  - -Woverloaded-virtual
  - -Wformat-security
  - -Wdelete-non-virtual-dtor
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'actionable'
```

<a id="stage-4"></a>

## Stage 4 · Maintainability

| Group | Added | What to look for |
|---|---:|---|
| `misc` | 22 | Include cycles, unused declarations and redundant expressions. |
| `performance` | 9 | Unnecessary copies and expensive operations. |
| `modernize` | 9 | C-style casts, variadic functions and old headers. |
| `portability` | 5 | Dependencies on a specific compiler or library. |
| `clang-analyzer-optin` | 2 | Excessive padding and zero-byte allocations. |
| `clang-analyzer-security` | 1 | Calls to buffer APIs such as `memcpy` and `memset`, even when the size is correct. |
| `readability` | 2 | Missing braces and duplicate includes. |

**Buffer APIs.** Stage 4 switches `ReportMode` to `all`. A warning from `DeprecatedOrUnsafeBufferHandling` asks you to review the choice of API. It does not establish that the buffer overflows.

**Compiler warnings.** Stage 4 shows all warnings enabled by the build or `ExtraArgs`. It also checks for casts that require stricter alignment and possible missing `break` statements in a `switch`.

**Stage 4 · Complete `.clang-tidy`**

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
  cppcoreguidelines-*,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-c-copy-assignment-signature,
  -cppcoreguidelines-explicit-constructor,
  -cppcoreguidelines-macro-to-enum,
  -cppcoreguidelines-narrowing-conversions,
  -cppcoreguidelines-non-private-member-variables-in-classes,
  misc-*,
  -misc-confusable-identifiers,
  -misc-misleading-identifier,
  performance-*,
  -performance-faster-string-find,
  portability-*,
  modernize-*,
  -modernize-loop-convert,
  -modernize-pass-by-value,
  readability-braces-around-statements,
  readability-duplicate-include
ExtraArgs:
  - -Wreturn-type
  - -Wuninitialized
  - -Wunsequenced
  - -Wformat
  - -Wlifetime-safety-permissive
  - -Wfortify-source
  - -Warray-bounds
  - -Wdivision-by-zero
  - -Winteger-overflow
  - -Wshift-count-negative
  - -Wshift-count-overflow
  - -Wconstant-conversion
  - -Wliteral-conversion
  - -Wtautological-unsigned-zero-compare
  - -Wconditional-uninitialized
  - -Wreturn-stack-address
  - -Wmismatched-new-delete
  - -Wreorder-ctor
  - -Woverloaded-virtual
  - -Wformat-security
  - -Wdelete-non-virtual-dtor
  - -Wcast-align
  - -Wimplicit-fallthrough
CheckOptions:
  'clang-analyzer-security.insecureAPI.DeprecatedOrUnsafeBufferHandling:ReportMode': 'all'
```

<a id="stage-5"></a>

## Stage 5 · Full checks

| Group | Added | What to look for |
|---|---:|---|
| `readability` | 54 | Naming, unexplained numbers, misleading indentation and complex control flow. |
| `misc` | 2 | Identifiers that look alike or mislead the reader. |
| `bugprone-reserved-identifier` | 1 | Names reserved for the implementation. |

**Naming and limits.** Examples include `SampleReader`, `readSample()`, `sampleCount` and `count_`. Use `kMaxCount` for a global constant and `kMaxCount_` for a static class constant. The checks flag functions with cognitive complexity above 25 or more than 80 statements.

**Compiler warnings.** `-Wshadow` warns when a declaration hides another name.

**Stage 5 · Complete `.clang-tidy`**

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
  cppcoreguidelines-*,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-c-copy-assignment-signature,
  -cppcoreguidelines-explicit-constructor,
  -cppcoreguidelines-macro-to-enum,
  -cppcoreguidelines-narrowing-conversions,
  -cppcoreguidelines-non-private-member-variables-in-classes,
  misc-*,
  performance-*,
  -performance-faster-string-find,
  portability-*,
  modernize-*,
  -modernize-loop-convert,
  -modernize-pass-by-value,
  readability-*
ExtraArgs:
  - -Wreturn-type
  - -Wuninitialized
  - -Wunsequenced
  - -Wformat
  - -Wlifetime-safety-permissive
  - -Wfortify-source
  - -Warray-bounds
  - -Wdivision-by-zero
  - -Winteger-overflow
  - -Wshift-count-negative
  - -Wshift-count-overflow
  - -Wconstant-conversion
  - -Wliteral-conversion
  - -Wtautological-unsigned-zero-compare
  - -Wconditional-uninitialized
  - -Wreturn-stack-address
  - -Wmismatched-new-delete
  - -Wreorder-ctor
  - -Woverloaded-virtual
  - -Wformat-security
  - -Wdelete-non-virtual-dtor
  - -Wcast-align
  - -Wimplicit-fallthrough
  - -Wshadow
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

  # Naming settings for source files and included headers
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
