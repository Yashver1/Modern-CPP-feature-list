# C++23/20/17/14/11

This is a more complete version of the common "modern C++ features" cheatsheet.

Scope: this is intended to be exhaustive for named, user-visible language features and major standard-library facilities from C++11 through C++23. It intentionally does not list every Core Working Group or Library Working Group defect report, wording-only change, or every individual overload added as part of a larger feature.

## Overview

C++23 includes the following new language features:

- [if consteval / if not consteval](#if-consteval--if-not-consteval)
- [deducing this / explicit object parameter](#deducing-this--explicit-object-parameter)
- [multidimensional subscript operator](#multidimensional-subscript-operator)
- [static operator() and static operator[]](#static-operator-and-static-operator)
- [static lambdas](#static-lambdas)
- [auto(x) and auto{x} decay-copy](#autox-and-autox-decay-copy)
- [[[assume(expr)]]](#assumeexpr)
- [attributes on lambdas](#attributes-on-lambdas)
- [extended floating-point types](#extended-floating-point-types)
- [#elifdef and #elifndef](#elifdef-and-elifndef)
- [#warning](#warning)
- [size_t literal suffix z / Z](#size_t-literal-suffix-z--z)
- [whitespace trimming before line splicing](#whitespace-trimming-before-line-splicing)
- [simpler implicit move](#simpler-implicit-move)
- [increasing range-based for safety](#increasing-range-based-for-safety)
- [CTAD from inherited constructors](#ctad-from-inherited-constructors)
- [labels at the end of compound statements](#labels-at-the-end-of-compound-statements)
- [alias declarations in init-statements](#alias-declarations-in-init-statements)
- [optional empty lambda parameter list](#optional-empty-lambda-parameter-list)
- [narrowing contextual bool conversions in static_assert and if constexpr](#narrowing-contextual-bool-conversions-in-static_assert-and-if-constexpr)
- [mandated declaration-order layout](#mandated-declaration-order-layout)
- [character set and encoding changes](#character-set-and-encoding-changes)
- [named universal character escapes](#named-universal-character-escapes)
- [delimited escape sequences](#delimited-escape-sequences)
- [portable UTF-8 source-file encoding](#portable-utf-8-source-file-encoding)
- [C++23 constexpr relaxations](#c23-constexpr-relaxations)
- [C++23 core language refinements](#c23-core-language-refinements)

C++23 includes the following new library features:

- [standard library modules std and std.compat](#standard-library-modules-std-and-stdcompat)
- [stacktrace library](#stacktrace-library)
- [std::expected](#stdexpected)
- [monadic operations for std::optional and std::expected](#monadic-operations-for-stdoptional-and-stdexpected)
- [std::move_only_function](#stdmove_only_function)
- [std::bind_back](#stdbind_back)
- [std::byteswap](#stdbyteswap)
- [std::forward_like](#stdforward_like)
- [std::invoke_r](#stdinvoke_r)
- [std::to_underlying](#stdto_underlying)
- [std::unreachable](#stdunreachable)
- [std::mdspan](#stdmdspan)
- [flat associative container adaptors](#flat-associative-container-adaptors)
- [std::generator](#stdgenerator)
- [spanstream](#spanstream)
- [std::print and std::println](#stdprint-and-stdprintln)
- [contains for strings and string views](#contains-for-strings-and-string-views)
- [std::basic_string::resize_and_overwrite](#stdbasic_stringresize_and_overwrite)
- [rvalue substr overloads](#rvalue-substr-overloads)
- [string and string_view nullptr construction disabled](#string-and-string_view-nullptr-construction-disabled)
- [explicit string_view range constructor](#explicit-string_view-range-constructor)
- [input/output pointer adapters](#inputoutput-pointer-adapters)
- [std::allocate_at_least](#stdallocate_at_least)
- [std::start_lifetime_as](#stdstart_lifetime_as)
- [new type traits](#new-type-traits)
- [constexpr library expansion](#constexpr-library-expansion)
- [formatted output and formatter improvements](#formatted-output-and-formatter-improvements)
- [fstream exclusive mode](#fstream-exclusive-mode)
- [ostream support for volatile pointers](#ostream-support-for-volatile-pointers)
- [container range construction and insertion](#container-range-construction-and-insertion)
- [heterogeneous erasure for associative containers](#heterogeneous-erasure-for-associative-containers)
- [std::stack and std::queue iterator-pair constructors](#stdstack-and-stdqueue-iterator-pair-constructors)
- [std::span and std::string_view trivially copyable](#stdspan-and-stdstring_view-trivially-copyable)
- [C compatibility stdatomic.h](#c-compatibility-stdatomich)
- [tuple-like and common-reference improvements](#tuple-like-and-common-reference-improvements)
- [C++23 ranges additions](#c23-ranges-additions)
- [C++23 library refinements](#c23-library-refinements)
- [C++23 deprecations and removals](#c23-deprecations-and-removals)

C++20 includes the following new language features:

- [modules](#modules)
- [coroutines](#coroutines)
- [concepts](#concepts)
- [abbreviated function templates](#abbreviated-function-templates)
- [three-way comparison](#three-way-comparison)
- [designated initializers](#designated-initializers)
- [template syntax for lambdas](#template-syntax-for-lambdas)
- [range-based for loop with initializer](#range-based-for-loop-with-initializer)
- [[[likely]] and [[unlikely]] attributes](#likely-and-unlikely-attributes)
- [[[no_unique_address]]](#no_unique_address)
- [explicit lambda capture of this with [=, this]](#explicit-lambda-capture-of-this-with--this)
- [deprecate implicit capture of this](#deprecate-implicit-capture-of-this)
- [default member initializers for bit-fields](#default-member-initializers-for-bit-fields)
- [CTAD improvements](#ctad-improvements)
- [lambdas in unevaluated contexts](#lambdas-in-unevaluated-contexts)
- [default-constructible and assignable stateless lambdas](#default-constructible-and-assignable-stateless-lambdas)
- [conditional trivial special member functions](#conditional-trivial-special-member-functions)
- [destroying delete](#destroying-delete)
- [aggregate and CTAD refinements](#aggregate-and-ctad-refinements)
- [nested inline namespaces](#nested-inline-namespaces)
- [stronger Unicode requirements](#stronger-unicode-requirements)
- [conversion to arrays of unknown bound](#conversion-to-arrays-of-unknown-bound)
- [volatile deprecations](#volatile-deprecations)
- [[[nodiscard("reason")]]](#nodiscardreason)
- [class types in non-type template parameters](#class-types-in-non-type-template-parameters)
- [constexpr virtual functions](#constexpr-virtual-functions)
- [C++20 constexpr relaxations](#c20-constexpr-relaxations)
- [explicit(bool)](#explicitbool)
- [immediate functions](#immediate-functions)
- [using enum](#using-enum)
- [lambda capture of parameter pack](#lambda-capture-of-parameter-pack)
- [char8_t](#char8_t)
- [constinit](#constinit)
- [__VA_OPT__](#__va_opt__)
- [less typename disambiguation](#less-typename-disambiguation)
- [signed integers are two's complement](#signed-integers-are-twos-complement)
- [consistent bit-shift behavior](#consistent-bit-shift-behavior)
- [parenthesized aggregate initialization](#parenthesized-aggregate-initialization)
- [array new bound deduction](#array-new-bound-deduction)
- [C++20 core language refinements](#c20-core-language-refinements)

C++20 includes the following new library features:

- [ranges library](#ranges-library)
- [text formatting](#text-formatting)
- [concepts library](#concepts-library)
- [coroutine library](#coroutine-library)
- [calendar and time-zone library](#calendar-and-time-zone-library)
- [std::source_location](#stdsource_location)
- [synchronized buffered output streams](#synchronized-buffered-output-streams)
- [std::span](#stdspan)
- [bit operations](#bit-operations)
- [math constants](#math-constants)
- [std::endian](#stdendian)
- [std::is_constant_evaluated](#stdis_constant_evaluated)
- [std::make_shared supports arrays](#stdmake_shared-supports-arrays)
- [starts_with and ends_with on strings](#starts_with-and-ends_with-on-strings)
- [associative container contains](#associative-container-contains)
- [std::bit_cast](#stdbit_cast)
- [std::midpoint and std::lerp](#stdmidpoint-and-stdlerp)
- [std::to_array](#stdto_array)
- [std::bind_front](#stdbind_front)
- [uniform container erasure](#uniform-container-erasure)
- [three-way comparison helpers](#three-way-comparison-helpers)
- [std::lexicographical_compare_three_way](#stdlexicographical_compare_three_way)
- [std::jthread and stop tokens](#stdjthread-and-stop-tokens)
- [latches, barriers, and semaphores](#latches-barriers-and-semaphores)
- [atomic updates](#atomic-updates)
- [standard-library three-way comparisons](#standard-library-three-way-comparisons)
- [safe integral comparisons](#safe-integral-comparisons)
- [std::remove_cvref and std::type_identity](#stdremove_cvref-and-stdtype_identity)
- [std::to_address and std::assume_aligned](#stdto_address-and-stdassume_aligned)
- [allocator construction helpers](#allocator-construction-helpers)
- [make_unique_for_overwrite and make_shared_for_overwrite](#make_unique_for_overwrite-and-make_shared_for_overwrite)
- [heterogeneous unordered lookup](#heterogeneous-unordered-lookup)
- [execution::unseq](#executionunseq)
- [std::ssize](#stdssize)
- [bounded and unbounded array traits](#bounded-and-unbounded-array-traits)
- [char8_t library support](#char8_t-library-support)
- [C++20 constexpr library expansion](#c20-constexpr-library-expansion)
- [feature-test macros and version header](#feature-test-macros-and-version-header)
- [standard library header units](#standard-library-header-units)
- [C++20 standard-library refinements](#c20-standard-library-refinements)

C++17 includes the following new language features:

- [template argument deduction for class templates](#template-argument-deduction-for-class-templates)
- [deduction guides](#deduction-guides)
- [declaring non-type template parameters with auto](#declaring-non-type-template-parameters-with-auto)
- [fold expressions](#fold-expressions)
- [new rules for auto deduction from braced-init-list](#new-rules-for-auto-deduction-from-braced-init-list)
- [constexpr lambda](#constexpr-lambda)
- [lambda capture this by value](#lambda-capture-this-by-value)
- [inline variables](#inline-variables)
- [nested namespaces](#nested-namespaces)
- [namespace and using-declaration improvements](#namespace-and-using-declaration-improvements)
- [structured bindings](#structured-bindings)
- [selection statements with initializer](#selection-statements-with-initializer)
- [constexpr if](#constexpr-if)
- [static_assert with no message](#static_assert-with-no-message)
- [noexcept as part of the type system](#noexcept-as-part-of-the-type-system)
- [new evaluation order rules](#new-evaluation-order-rules)
- [guaranteed copy elision](#guaranteed-copy-elision)
- [temporary materialization conversion](#temporary-materialization-conversion)
- [utf-8 character literals](#utf-8-character-literals)
- [hexadecimal floating-point literals](#hexadecimal-floating-point-literals)
- [direct-list-initialization of enums](#direct-list-initialization-of-enums)
- [C++17 attributes](#c17-attributes)
- [__has_include](#__has_include)
- [typename in template template parameters](#typename-in-template-template-parameters)
- [aggregate initialization with base classes](#aggregate-initialization-with-base-classes)
- [range-for with different begin and end types](#range-for-with-different-begin-and-end-types)
- [pack expansions in using-declarations](#pack-expansions-in-using-declarations)
- [over-aligned allocation](#over-aligned-allocation)
- [ignored unknown attributes](#ignored-unknown-attributes)
- [C++17 removals](#c17-removals)

C++17 includes the following new library features:

- [std::variant](#stdvariant)
- [std::optional](#stdoptional)
- [std::any](#stdany)
- [std::string_view](#stdstring_view)
- [std::invoke](#stdinvoke)
- [std::apply and std::make_from_tuple](#stdapply-and-stdmake_from_tuple)
- [std::filesystem](#stdfilesystem)
- [std::byte](#stdbyte)
- [node handles and splicing for maps and sets](#node-handles-and-splicing-for-maps-and-sets)
- [try_emplace and insert_or_assign](#try_emplace-and-insert_or_assign)
- [parallel algorithms](#parallel-algorithms)
- [std::sample](#stdsample)
- [std::clamp](#stdclamp)
- [std::reduce and transform_reduce](#stdreduce-and-transform_reduce)
- [prefix sum algorithms](#prefix-sum-algorithms)
- [gcd and lcm](#gcd-and-lcm)
- [std::not_fn](#stdnot_fn)
- [string conversion to/from numbers](#string-conversion-tofrom-numbers)
- [rounding functions for chrono durations and timepoints](#rounding-functions-for-chrono-durations-and-timepoints)
- [polymorphic memory resources](#polymorphic-memory-resources)
- [uninitialized memory algorithms](#uninitialized-memory-algorithms)
- [std::weak_from_this](#stdweak_from_this)
- [std::aligned_alloc and aligned new](#stdaligned_alloc-and-aligned-new)
- [shared_ptr array support](#shared_ptr-array-support)
- [std::as_const](#stdas_const)
- [searchers](#searchers)
- [logical type traits and std::void_t](#logical-type-traits-and-stdvoid_t)
- [type trait variable templates](#type-trait-variable-templates)
- [new C++17 type traits](#new-c17-type-traits)
- [non-member size, empty, and data](#non-member-size-empty-and-data)
- [mathematical special functions](#mathematical-special-functions)
- [3D std::hypot](#3d-stdhypot)
- [hardware interference sizes](#hardware-interference-sizes)
- [std::launder](#stdlaunder)
- [std::uncaught_exceptions](#stduncaught_exceptions)
- [std::scoped_lock](#stdscoped_lock)
- [std::timespec_get](#stdtimespec_get)
- [standard-library deduction guides](#standard-library-deduction-guides)
- [C++17 standard-library refinements](#c17-standard-library-refinements)

C++14 includes the following new language features:

- [binary literals](#binary-literals)
- [digit separators](#digit-separators)
- [generic lambda expressions](#generic-lambda-expressions)
- [lambda capture initializers](#lambda-capture-initializers)
- [return type deduction](#return-type-deduction)
- [decltype(auto)](#decltypeauto)
- [relaxing constraints on constexpr functions](#relaxing-constraints-on-constexpr-functions)
- [variable templates](#variable-templates)
- [[[deprecated]] attribute](#deprecated-attribute)
- [sized deallocation](#sized-deallocation)
- [new/delete elision](#newdelete-elision)
- [aggregates with default member initializers](#aggregates-with-default-member-initializers)

C++14 includes the following new library features:

- [user-defined literals for standard library types](#user-defined-literals-for-standard-library-types)
- [compile-time integer sequences](#compile-time-integer-sequences)
- [std::make_unique](#stdmake_unique)
- [shared timed mutexes and shared locks](#shared-timed-mutexes-and-shared-locks)
- [std::exchange](#stdexchange)
- [std::quoted](#stdquoted)
- [transparent comparators and heterogeneous lookup](#transparent-comparators-and-heterogeneous-lookup)
- [tuple by type and tuple aliases](#tuple-by-type-and-tuple-aliases)
- [type trait aliases](#type-trait-aliases)
- [std::is_null_pointer and std::is_final](#stdis_null_pointer-and-stdis_final)
- [dual-range algorithm overloads](#dual-range-algorithm-overloads)
- [std::make_reverse_iterator](#stdmake_reverse_iterator)
- [C++14 constexpr library refinements](#c14-constexpr-library-refinements)
- [C++14 standard-library refinements](#c14-standard-library-refinements)

C++11 includes the following new language features:

- [move semantics](#move-semantics)
- [rvalue references](#rvalue-references)
- [forwarding references](#forwarding-references)
- [variadic templates](#variadic-templates)
- [initializer lists](#initializer-lists)
- [static assertions](#static-assertions)
- [auto](#auto)
- [lambda expressions](#lambda-expressions)
- [decltype](#decltype)
- [type aliases](#type-aliases)
- [nullptr](#nullptr)
- [strongly-typed enums](#strongly-typed-enums)
- [forward-declared enums and fixed underlying enum types](#forward-declared-enums-and-fixed-underlying-enum-types)
- [attributes](#attributes)
- [[[carries_dependency]]](#carries_dependency)
- [constexpr](#constexpr)
- [literal types](#literal-types)
- [delegating constructors](#delegating-constructors)
- [inheriting constructors](#inheriting-constructors)
- [user-defined literals](#user-defined-literals)
- [explicit virtual overrides](#explicit-virtual-overrides)
- [final specifier](#final-specifier)
- [default functions](#default-functions)
- [deleted functions](#deleted-functions)
- [range-based for loops](#range-based-for-loops)
- [special member functions for move semantics](#special-member-functions-for-move-semantics)
- [converting constructors](#converting-constructors)
- [explicit conversion functions](#explicit-conversion-functions)
- [inline namespaces](#inline-namespaces)
- [non-static data member initializers](#non-static-data-member-initializers)
- [right angle brackets](#right-angle-brackets)
- [ref-qualified member functions](#ref-qualified-member-functions)
- [trailing return types](#trailing-return-types)
- [noexcept specifier and operator](#noexcept-specifier-and-operator)
- [alignas and alignof](#alignas-and-alignof)
- [thread-local storage](#thread-local-storage)
- [long long](#long-long)
- [char32_t and char16_t](#char32_t-and-char16_t)
- [unicode string literals](#unicode-string-literals)
- [raw string literals](#raw-string-literals)
- [generalized unions](#generalized-unions)
- [generalized PODs](#generalized-pods)
- [memory model](#memory-model)
- [C99 preprocessor compatibility](#c99-preprocessor-compatibility)
- [extended friend declarations](#extended-friend-declarations)
- [expression SFINAE](#expression-sfinae)
- [magic statics](#magic-statics)
- [local and unnamed types as template arguments](#local-and-unnamed-types-as-template-arguments)
- [sizeof on non-static data members](#sizeof-on-non-static-data-members)
- [extern templates](#extern-templates)
- [garbage collector support interface](#garbage-collector-support-interface)

C++11 includes the following new library features:

- [std::move](#stdmove)
- [std::forward](#stdforward)
- [std::thread](#stdthread)
- [mutexes and locks](#mutexes-and-locks)
- [condition variables](#condition-variables)
- [futures, promises, and packaged tasks](#futures-promises-and-packaged-tasks)
- [std::async](#stdasync)
- [atomics library](#atomics-library)
- [std::to_string and numeric string conversions](#stdto_string-and-numeric-string-conversions)
- [type traits](#type-traits)
- [smart pointers](#smart-pointers)
- [std::chrono](#stdchrono)
- [tuples](#tuples)
- [std::tie](#stdtie)
- [std::array](#stdarray)
- [std::forward_list](#stdforward_list)
- [unordered containers](#unordered-containers)
- [std::make_shared](#stdmake_shared)
- [std::ref and std::reference_wrapper](#stdref-and-stdreference_wrapper)
- [std::begin and std::end](#stdbegin-and-stdend)
- [std::cbegin, cend, crbegin, and crend](#stdcbegin-cend-crbegin-and-crend)
- [std::function](#stdfunction)
- [std::bind and std::mem_fn](#stdbind-and-stdmem_fn)
- [std::hash](#stdhash)
- [regular expressions](#regular-expressions)
- [random number library](#random-number-library)
- [system error library](#system-error-library)
- [exception propagation library](#exception-propagation-library)
- [std::initializer_list](#stdinitializer_list)
- [move iterators](#move-iterators)
- [allocator traits and scoped allocators](#allocator-traits-and-scoped-allocators)
- [std::unique_ptr](#stdunique_ptr)
- [std::weak_ptr](#stdweak_ptr)
- [std::enable_shared_from_this](#stdenable_shared_from_this)
- [std::addressof](#stdaddressof)
- [std::pointer_traits](#stdpointer_traits)
- [std::aligned_storage and std::aligned_union](#stdaligned_storage-and-stdaligned_union)
- [std::ratio](#stdratio)
- [std::type_index](#stdtype_index)
- [new C++11 algorithms](#new-c11-algorithms)
- [container emplace operations](#container-emplace-operations)
- [iterator improvements](#iterator-improvements)
- [fixed-width integer types](#fixed-width-integer-types)
- [floating-point environment](#floating-point-environment)
- [unicode conversion functions and facets](#unicode-conversion-functions-and-facets)
- [money, time, and hexfloat I/O manipulators](#money-time-and-hexfloat-io-manipulators)
- [non-COW std::basic_string](#non-cow-stdbasic_string)

## C++23 Language Features

<a id="if-consteval--if-not-consteval"></a>

### if consteval / if not consteval

`if consteval` selects a branch when evaluation is manifestly constant-evaluated. `if not consteval` selects the opposite branch.

```cpp
consteval int compile_time_only(int x) { return x * 2; }

constexpr int f(int x) {
  if consteval {
    return compile_time_only(x);
  } else {
    return x;
  }
}
```

<a id="deducing-this--explicit-object-parameter"></a>

### Deducing this / explicit object parameter

An explicit object parameter lets a member function name and constrain the object parameter directly.

```cpp
struct Box {
  int value{};

  auto get(this auto&& self) -> decltype(auto) {
    return std::forward_like<decltype(self)>(self.value);
  }
};
```

### Multidimensional subscript operator

`operator[]` can take more than one argument.

```cpp
struct Matrix {
  int data[4][4]{};
  int& operator[](std::size_t r, std::size_t c) { return data[r][c]; }
};

Matrix m;
m[1, 2] = 42;
```

### static operator() and static operator[]

Call and subscript operators can be declared `static` when they do not need an object.

```cpp
struct Twice {
  static int operator()(int x) { return x * 2; }
};

int n = Twice{}(21);
```

### Static lambdas

A lambda call operator can be `static` when the lambda captures nothing.

```cpp
auto f = [] static (int x) { return x + 1; };
int y = f(1);
```

### auto(x) and auto{x} decay-copy

`auto(expr)` and `auto{expr}` create a prvalue copy using `auto` deduction.

```cpp
int i = 1;
int& r = i;
auto copy = auto(r); // int, not int&
```

### [[assume(expr)]]

`[[assume(expr)]]` tells the optimizer that an expression can be assumed true. Reaching code where the assumption is false has undefined behavior.

```cpp
int divide_by_positive(int x, int y) {
  [[assume(y > 0)]];
  return x / y;
}
```

### Attributes on lambdas

Attributes can be applied directly to lambda expressions and their call operators.

```cpp
auto f = [] [[nodiscard]] (int x) { return x + 1; };
```

### Extended floating-point types

Optional fixed-width floating-point typedefs are available in `<stdfloat>` when supported.

```cpp
#include <stdfloat>

std::float32_t x = 1.0F32;
std::float64_t y = 1.0F64;
```

### #elifdef and #elifndef

The preprocessor gains direct `#elifdef` and `#elifndef` directives.

```cpp
#ifdef USE_A
// ...
#elifdef USE_B
// ...
#endif
```

### #warning

`#warning` emits a diagnostic without failing preprocessing.

```cpp
#ifndef FAST_PATH
#warning "FAST_PATH is disabled"
#endif
```

<a id="size_t-literal-suffix-z--z"></a>

### size_t literal suffix z / Z

Integer literals can use a `z` or `Z` suffix for the signed version of `std::size_t`; `uz` gives `std::size_t`.

```cpp
auto n = 0uz; // std::size_t
```

### Whitespace trimming before line splicing

Whitespace before a backslash-newline splice is handled portably.

```cpp
#define SUM(a, b) a + \   
                  b
```

### Simpler implicit move

Returning local variables and parameters can move in more cases.

```cpp
std::unique_ptr<int> make(std::unique_ptr<int> p) {
  return p; // moves
}
```

### Increasing range-based for safety

Temporaries in range-for initializers live long enough for the loop.

```cpp
for (int x : make_vector_wrapper().items()) {
  use(x);
}
```

### CTAD from inherited constructors

Class template argument deduction can use inherited constructors.

```cpp
template<class T>
struct Base { Base(T) {} };

template<class T>
struct Derived : Base<T> {
  using Base<T>::Base;
};

Derived d(42); // Derived<int>
```

### Labels at the end of compound statements

A label can appear at the end of a block.

```cpp
void f(bool b) {
  if (b) goto done;
done:
}
```

### Alias declarations in init-statements

An init-statement can be an alias declaration.

```cpp
if (using T = int; sizeof(T) == 4) {
  // ...
}
```

### Optional empty lambda parameter list

Some lambda forms no longer require an empty `()` parameter list.

```cpp
auto f = [] mutable { return 1; };
```

### Narrowing contextual bool conversions in static_assert and if constexpr

Contextual conversions to `bool` are permitted in more constant-expression contexts when the conversion is not problematic.

```cpp
constexpr int one = 1;
static_assert(one);
```

### Mandated declaration-order layout

Non-static data members are laid out in declaration order.

```cpp
struct S {
  int a;
  int b; // appears after a in object layout
};
```

### Character set and encoding changes

C++23 clarifies source and literal character set rules.

```cpp
auto s = "text"; // governed by the ordinary literal encoding
```

### Named universal character escapes

Universal character names can use Unicode names.

```cpp
auto s = "\N{LATIN CAPITAL LETTER A}";
```

### Delimited escape sequences

Hex, octal, and Unicode escapes can use braces.

```cpp
auto s = "\x{41}\u{0042}\o{103}"; // "ABC"
```

### Portable UTF-8 source-file encoding

The standard specifies support for UTF-8 as a portable source encoding.

```cpp
// A UTF-8 source file can portably contain ordinary source characters.
```

### C++23 constexpr relaxations

`constexpr` functions are allowed to contain more constructs, including labels and some static locals when usable in constant evaluation.

```cpp
constexpr int f(int x) {
  static constexpr int base = 1;
  return x + base;
}
```

### C++23 core language refinements

C++23 includes smaller core-language changes that are user-visible but often not headline features.

```cpp
static_assert(sizeof(int) == 4); // non-value-dependent static_assert diagnostics are clarified
```

Examples include changes to lambda trailing-return-type scope, meaningful exports, upward propagation for `consteval`, Unicode Annex 31 identifier syntax, allowing repeated attributes, unknown pointers/references in constant expressions, equality-operator lookup fixes, and `char8_t` compatibility fixes.

## C++23 Library Features

### Standard library modules std and std.compat

C++23 provides standard-library modules.

```cpp
import std;

int main() {
  std::println("{}", 42);
}
```

### Stacktrace library

`std::stacktrace` captures an approximate call stack.

```cpp
#include <stacktrace>
#include <print>

void f() {
  std::println("{}", std::stacktrace::current());
}
```

### std::expected

`std::expected<T, E>` stores either a value `T` or an error `E`.

```cpp
std::expected<int, std::string> parse(std::string_view s) {
  if (s == "42") return 42;
  return std::unexpected("not an integer");
}
```

### Monadic operations for std::optional and std::expected

`and_then`, `transform`, and `or_else` compose optional/expected computations.

```cpp
auto value = parse("42")
  .transform([](int x) { return x * 2; })
  .or_else([](auto) { return std::expected<int, std::string>{0}; });
```

### std::move_only_function

`std::move_only_function` is a move-only callable wrapper.

```cpp
std::move_only_function<void()> f =
  [p = std::make_unique<int>(1)] { use(*p); };
```

### std::bind_back

`std::bind_back` binds trailing arguments to a callable.

```cpp
auto minus_from_10 = std::bind_back(std::minus<>{}, 10);
int x = minus_from_10(3); // -7
```

### std::byteswap

`std::byteswap` reverses byte order.

```cpp
auto x = std::byteswap(std::uint32_t{0x11223344});
```

### std::forward_like

`std::forward_like<T>(x)` forwards `x` with cv-ref qualifiers modeled after `T`.

```cpp
auto&& y = std::forward_like<const Widget&>(widget);
```

### std::invoke_r

`std::invoke_r<R>` invokes a callable and converts the result to `R`.

```cpp
int x = std::invoke_r<int>([] { return 3.14; });
```

### std::to_underlying

Converts an enum to its underlying type.

```cpp
enum class Color : unsigned { red = 1 };
auto n = std::to_underlying(Color::red);
```

### std::unreachable

Marks a control path as impossible.

```cpp
int f(bool b) {
  if (b) return 1;
  std::unreachable();
}
```

### std::mdspan

`std::mdspan` is a non-owning multidimensional view.

```cpp
std::array<int, 6> data{};
std::mdspan<int, std::extents<std::size_t, 2, 3>> m(data.data());
m[1, 2] = 42;
```

### Flat associative container adaptors

`std::flat_map`, `std::flat_set`, and multi variants store sorted data in underlying sequence containers.

```cpp
std::flat_map<int, std::string> m;
m.emplace(1, "one");
```

### std::generator

`std::generator` is a coroutine-based generator.

```cpp
std::generator<int> ints() {
  co_yield 1;
  co_yield 2;
}
```

### Spanstream

Span streams use externally supplied character buffers.

```cpp
char buf[32]{};
std::ospanstream out{std::span<char>{buf}};
out << 42;
```

### std::print and std::println

Formatted output without explicitly using `std::cout`.

```cpp
std::print("answer = {}", 42);
std::println(" done");
```

### Contains for strings and string views

Strings and string views can test substring containment directly.

```cpp
std::string s = "modern cpp";
bool ok = s.contains("cpp");
```

### std::basic_string::resize_and_overwrite

Resizes a string and lets a callback write into the buffer.

```cpp
std::string s;
s.resize_and_overwrite(5, [](char* p, std::size_t n) {
  std::fill_n(p, n, 'x');
  return n;
});
```

### Rvalue substr overloads

`substr` on rvalue strings can avoid some unnecessary allocation/copy work.

```cpp
std::string tail = std::string{"abcdef"}.substr(3);
```

### String and string_view nullptr construction disabled

Constructing string or string view from `nullptr` is ill-formed.

```cpp
// std::string s = nullptr; // error
```

### Explicit string_view range constructor

`std::string_view` gains an explicit range constructor.

```cpp
std::array chars{'a', 'b'};
std::string_view sv{chars.begin(), chars.end()};
```

### Input/output pointer adapters

`std::out_ptr` and `std::inout_ptr` adapt smart pointers for C APIs that use `T**`.

```cpp
std::unique_ptr<CHandle, Deleter> h;
c_create(std::out_ptr(h));
```

### std::allocate_at_least

Allocators can allocate at least a requested number of elements and report the actual count.

```cpp
std::allocator<int> a;
auto result = a.allocate_at_least(10);
a.deallocate(result.ptr, result.count);
```

### std::start_lifetime_as

Starts the lifetime of an implicit-lifetime object in storage.

```cpp
alignas(int) unsigned char storage[sizeof(int)]{};
int* p = std::start_lifetime_as<int>(storage);
```

### New type traits

C++23 adds traits such as `std::is_scoped_enum`, `std::is_implicit_lifetime`, `std::reference_constructs_from_temporary`, and `std::reference_converts_from_temporary`.

```cpp
enum class E {};
static_assert(std::is_scoped_enum_v<E>);
```

### Constexpr library expansion

More standard-library components can be used in constant evaluation.

```cpp
constexpr auto f() {
  std::bitset<8> b{"1010"};
  return b.count();
}
```

### Formatted output and formatter improvements

Formatting supports more standard types, including ranges, tuples, escaped strings, `thread::id`, and stacktraces.

```cpp
std::string s = std::format("{}", std::vector{1, 2, 3});
```

### fstream exclusive mode

File streams can open files in exclusive creation mode.

```cpp
std::ofstream out("new.txt", std::ios::out | std::ios::noreplace);
```

### ostream support for volatile pointers

Streams can print `const volatile void*`.

```cpp
volatile int x{};
std::cout << static_cast<const volatile void*>(&x);
```

### Container range construction and insertion

Containers gain range-aware construction and insertion APIs such as `assign_range`, `insert_range`, and `append_range`.

```cpp
std::vector<int> v;
v.append_range(std::views::iota(0, 3));
```

### Heterogeneous erasure for associative containers

Associative containers can erase using heterogeneous key types when comparators support it.

```cpp
std::map<std::string, int, std::less<>> m;
m.erase(std::string_view{"key"});
```

### std::stack and std::queue iterator-pair constructors

Container adaptors can be constructed from iterator pairs.

```cpp
std::vector<int> v{1, 2, 3};
std::queue<int> q(v.begin(), v.end());
```

### std::span and std::string_view trivially copyable

The standard requires these view types to be trivially copyable.

```cpp
static_assert(std::is_trivially_copyable_v<std::span<int>>);
```

### C compatibility stdatomic.h

C++23 adds a C compatibility `<stdatomic.h>` header.

```cpp
#include <stdatomic.h>

std::atomic_int value{};
```

### Tuple-like and common-reference improvements

C++23 improves interoperability between tuple-like types, `std::tuple`, `std::pair`, `std::reference_wrapper`, and common-reference machinery.

```cpp
std::array<int, 2> a{1, 2};
std::tuple<int, int> t = a;

std::reference_wrapper<int> r = a[0];
using R = std::common_reference_t<decltype(r), int&>;
```

### C++23 ranges additions

C++23 expands ranges with new views and algorithms.

```cpp
auto indexed = std::views::enumerate(std::vector{10, 20});
auto chunks = std::views::iota(0, 10) | std::views::chunk(3);
bool has = std::ranges::contains(std::vector{1, 2, 3}, 2);
auto v = std::ranges::to<std::vector>(std::views::iota(0, 3));
```

Notable additions include `views::zip`, `views::zip_transform`, `views::adjacent`, `views::adjacent_transform`, `views::pairwise`, `views::pairwise_transform`, `views::chunk`, `views::chunk_by`, `views::slide`, `views::stride`, `views::cartesian_product`, `views::as_const`, `views::as_rvalue`, `views::enumerate`, `views::repeat`, `views::join_with`, and algorithms such as `ranges::contains`, `contains_subrange`, `starts_with`, `ends_with`, `find_last`, `fold_left`, and `fold_right`.
`std::ranges::to` constructs containers from ranges.

### C++23 library refinements

C++23 includes many smaller library refinements alongside the new headers and range adaptors.

```cpp
std::vector<int> v;
v.insert_range(v.end(), std::views::iota(0, 3));
```

Examples include relaxed `time_point` clock requirements, allocator non-deduction-context fixes in container deduction guides, default template arguments for `std::pair` forwarding constructors, conditional `noexcept` for `std::exchange` and `std::apply`, freestanding-library additions, move-only comparison concept support, non-ranges algorithms accepting ranges iterators, explicit multi-argument view constructors, prohibiting user specializations of `std::allocator_traits`, and chrono/format/ranges defect-resolution improvements with visible behavior.

### C++23 deprecations and removals

C++23 removes or deprecates several old facilities.

```cpp
// std::aligned_storage is deprecated; prefer explicit storage and lifetime tools.
alignas(T) std::byte storage[sizeof(T)];
```

Examples include removing garbage-collection support interfaces, deprecating `std::aligned_storage` and `std::aligned_union`, deprecating `std::numeric_limits::has_denorm`, and changing comma expressions in subscripts because multidimensional `operator[]` exists.

## C++20 Language Features

### Modules

Modules are a replacement/complement for textual header inclusion.

```cpp
export module math;

export int add(int a, int b) {
  return a + b;
}
```

### Coroutines

Coroutines are functions that can suspend and resume with `co_await`, `co_yield`, or `co_return`.

```cpp
task<int> answer() {
  co_return 42;
}
```

### Concepts

Concepts are named compile-time predicates used to constrain templates.

```cpp
template<class T>
concept Addable = requires(T a, T b) { a + b; };

template<Addable T>
T add(T a, T b) { return a + b; }
```

### Abbreviated function templates

Function parameters can use constrained or unconstrained `auto`.

```cpp
void print_range(std::ranges::range auto&& r) {
  for (auto&& e : r) std::cout << e;
}
```

### Three-way comparison

`<=>` expresses three-way ordering and can generate relational operators.

```cpp
struct Point {
  int x, y;
  auto operator<=>(const Point&) const = default;
};
```

### Designated initializers

Aggregates can initialize members by name in declaration order.

```cpp
struct S { int x; int y; };
S s{.x = 1, .y = 2};
```

### Template syntax for lambdas

Lambdas can have an explicit template parameter list.

```cpp
auto size = []<class T>(const std::vector<T>& v) { return v.size(); };
```

### Range-based for loop with initializer

A range-for loop can have an init-statement.

```cpp
for (auto v = std::vector{1, 2, 3}; int x : v) {
  std::cout << x;
}
```

### [[likely]] and [[unlikely]] attributes

These attributes hint branch likelihood.

```cpp
if (ok()) [[likely]] {
  fast_path();
}
```

### [[no_unique_address]]

Allows empty members to occupy no unique storage.

```cpp
struct Holder {
  [[no_unique_address]] std::allocator<int> alloc;
  int value;
};
```

<a id="explicit-lambda-capture-of-this-with--this"></a>

### Explicit lambda capture of this with [=, this]

C++20 allows explicitly capturing `this` together with a by-copy default capture.

```cpp
struct S {
  int value{};
  auto f() {
    return [=, this] { return value; };
  }
};
```

### Deprecate implicit capture of this

Implicitly capturing `this` with `[=]` is deprecated.

```cpp
auto f() {
  return [=, this] { return member; };
}
```

### Default member initializers for bit-fields

Bit-fields can have default member initializers.

```cpp
struct Flags {
  unsigned enabled : 1 = 1;
};
```

### CTAD improvements

C++20 improves class template argument deduction, including cases involving initializer-list constructors.

```cpp
template<class T>
struct Box {
  Box(std::initializer_list<T>) {}
};

Box b{1, 2, 3}; // Box<int>
```

### Lambdas in unevaluated contexts

Lambdas can appear in unevaluated contexts such as `decltype`.

```cpp
using F = decltype([](int x) { return x + 1; });
```

### Default-constructible and assignable stateless lambdas

Captureless lambda closure types are default-constructible and assignable.

```cpp
auto f = [](int x) { return x + 1; };
using F = decltype(f);
F g{};
g = f;
```

### Conditional trivial special member functions

Special member functions can be conditionally trivial depending on subobjects and constraints.

```cpp
template<class T>
struct Wrapper {
  T value;
  Wrapper(const Wrapper&) requires std::copy_constructible<T> = default;
};
```

### Destroying delete

Destroying delete combines destruction and deallocation customization.

```cpp
struct X {
  virtual ~X() = default;
  void operator delete(X* p, std::destroying_delete_t) {
    p->~X();
    ::operator delete(p);
  }
};
```

### Aggregate and CTAD refinements

C++20 tightens aggregate rules and extends CTAD for aliases and aggregates.

```cpp
template<class T>
struct Agg { T value; };

Agg a{42}; // Agg<int>
```

### Nested inline namespaces

Nested namespace syntax can mark a namespace inline.

```cpp
namespace lib::inline v2 {
void api();
}
```

### Stronger Unicode requirements

C++20 strengthens Unicode support requirements for source text and identifiers.

```cpp
int cafe = 1; // ordinary identifiers remain unchanged; Unicode rules are stricter
```

### Conversion to arrays of unknown bound

Pointers/references to arrays of known bound can convert to arrays of unknown bound.

```cpp
int a[3]{};
int (*p)[] = &a;
```

### Volatile deprecations

C++20 deprecates several uses of `volatile`, such as volatile compound assignment and some parameter/return uses.

```cpp
volatile int x = 0;
// ++x; // deprecated use pattern in modern C++
```

### [[nodiscard("reason")]]

`[[nodiscard]]` can include a reason string.

```cpp
[[nodiscard("check the error code")]]
int do_work();
```

### Class types in non-type template parameters

Structural class types can be non-type template parameters.

```cpp
struct Key { int v; constexpr bool operator==(const Key&) const = default; };
template<Key K> struct S {};
S<Key{1}> s;
```

### Constexpr virtual functions

Virtual calls can occur in constant evaluation.

```cpp
struct B { virtual constexpr int f() const = 0; };
struct D : B { constexpr int f() const override { return 1; } };
constexpr D d;
static_assert(d.f() == 1);
```

### C++20 constexpr relaxations

C++20 permits more operations in constant evaluation, including dynamic allocation when deallocated before evaluation ends.

```cpp
constexpr int f() {
  auto p = new int(1);
  int v = *p;
  delete p;
  return v;
}
```

### explicit(bool)

`explicit` can depend on a constant expression.

```cpp
template<class T>
struct Box {
  explicit(!std::is_convertible_v<T, int>) Box(T) {}
};
```

### Immediate functions

`consteval` functions must produce compile-time results.

```cpp
consteval int square(int x) { return x * x; }
constexpr int n = square(4);
```

### using enum

Imports enumerators into scope.

```cpp
enum class Color { red, green };
using enum Color;
Color c = red;
```

### Lambda capture of parameter pack

Parameter packs can be captured directly.

```cpp
template<class... Args>
auto capture(Args... args) {
  return [...args = std::move(args)] { return sizeof...(args); };
}
```

### char8_t

`char8_t` is a distinct type for UTF-8 code units.

```cpp
char8_t c = u8'a';
auto s = u8"text"; // const char8_t*
```

### constinit

Requires static/thread storage variables to be initialized statically.

```cpp
constinit int global = 42;
```

### __VA_OPT__

Variadic macros can conditionally include tokens when arguments are present.

```cpp
#define LOG(fmt, ...) printf(fmt __VA_OPT__(,) __VA_ARGS__)
```

### Less typename disambiguation

C++20 removes some cases where `typename` was required for dependent type names.

```cpp
template<class T>
using value_type_t = T::value_type;
```

### Signed integers are two's complement

Signed integer representation is standardized as two's complement.

```cpp
static_assert(-1 == ~0);
```

### Consistent bit-shift behavior

C++20 specifies more consistent shift behavior, especially for signed integers.

```cpp
int x = -1 >> 1;
```

### Parenthesized aggregate initialization

Aggregates can be initialized with parentheses.

```cpp
struct S { int x; int y; };
S s(1, 2);
```

### Array new bound deduction

Array `new` can deduce bounds in more cases.

```cpp
auto p = new int[]{1, 2, 3};
delete[] p;
```

### C++20 core language refinements

C++20 includes smaller core-language refinements that affect templates, comparisons, lambdas, constant evaluation, and object lifetime.

```cpp
struct S {
  int x;
  friend bool operator==(const S&, const S&) = default;
};
```

Examples include simplified implicit lambda capture, `const&`-qualified member pointers, adjusted access checks for specializations, ADL changes for invisible function templates, constexpr-needed rules, structured-binding/range-for customization-point lookup fixes, user-declared-constructor aggregate restrictions, comparison consistency improvements, defaulted comparison changes, defaulted functions with differing exception specifications, lambda capture and structured-binding storage-class changes, pseudo-destructor lifetime effects, and narrowing from `T*` to `bool`.

## C++20 Library Features

### Ranges library

Ranges provide composable views, range algorithms, and iterator/sentinel abstractions.

```cpp
auto even_squares =
  std::views::iota(0, 10)
  | std::views::filter([](int x) { return x % 2 == 0; })
  | std::views::transform([](int x) { return x * x; });
```

### Text formatting

`std::format` provides Python-like type-safe formatting.

```cpp
std::string s = std::format("{} = {}", "answer", 42);
```

### Concepts library

The standard library defines reusable concepts.

```cpp
template<std::integral T>
T twice(T x) { return x * 2; }
```

### Coroutine library

`<coroutine>` provides low-level coroutine handles and suspend helpers.

```cpp
std::coroutine_handle<> h;
std::suspend_always always;
```

### Calendar and time-zone library

`<chrono>` gains calendars, dates, and time-zone support.

```cpp
using namespace std::chrono;
year_month_day d = 2026y / June / 17;
```

### std::source_location

Captures file, line, column, and function information.

```cpp
void log(std::string_view msg,
         std::source_location loc = std::source_location::current()) {
  std::cout << loc.file_name() << ':' << loc.line() << ' ' << msg;
}
```

### Synchronized buffered output streams

`std::osyncstream` avoids interleaved output from multiple threads.

```cpp
std::osyncstream{std::cout} << "thread-safe line\n";
```

### std::span

`std::span` is a non-owning view over contiguous elements.

```cpp
void print(std::span<const int> xs) {
  for (int x : xs) std::cout << x;
}
```

### Bit operations

`<bit>` adds bit utilities.

```cpp
std::popcount(0b1011u);
std::has_single_bit(8u);
std::rotl(1u, 3);
```

### Math constants

`<numbers>` provides mathematical constants.

```cpp
double area = std::numbers::pi * r * r;
```

### std::endian

Reports native byte order.

```cpp
if constexpr (std::endian::native == std::endian::little) {
  // little-endian
}
```

### std::is_constant_evaluated

Returns true when called during constant evaluation.

```cpp
constexpr int f() {
  return std::is_constant_evaluated() ? 1 : 2;
}
```

### std::make_shared supports arrays

`make_shared` can create arrays.

```cpp
auto p = std::make_shared<int[]>(10);
```

### starts_with and ends_with on strings

Strings and string views gain prefix/suffix checks.

```cpp
std::string s = "hello.cpp";
bool ok = s.ends_with(".cpp");
```

### Associative container contains

Maps and sets gain `contains`.

```cpp
std::set<int> s{1, 2};
bool has = s.contains(2);
```

### std::bit_cast

Safely copies object representation between same-sized trivially copyable types.

```cpp
auto bits = std::bit_cast<std::uint32_t>(1.0f);
```

### std::midpoint and std::lerp

Numeric interpolation helpers.

```cpp
auto m = std::midpoint(a, b);
auto x = std::lerp(0.0, 10.0, 0.25);
```

### std::to_array

Converts arrays or braced lists to `std::array`.

```cpp
auto a = std::to_array({1, 2, 3});
```

### std::bind_front

Binds leading arguments.

```cpp
auto add = [](int a, int b) { return a + b; };
auto add10 = std::bind_front(add, 10);
```

### Uniform container erasure

`std::erase` and `std::erase_if` work across standard containers.

```cpp
std::vector v{1, 2, 3, 2};
std::erase(v, 2);
```

### Three-way comparison helpers

Helpers interpret comparison category values.

```cpp
auto c = 1 <=> 2;
bool lt = std::is_lt(c);
```

### std::lexicographical_compare_three_way

Lexicographically compares ranges with `<=>`.

```cpp
auto c = std::lexicographical_compare_three_way(a.begin(), a.end(), b.begin(), b.end());
```

### std::jthread and stop tokens

`std::jthread` joins automatically and supports cooperative cancellation.

```cpp
std::jthread t([](std::stop_token st) {
  while (!st.stop_requested()) work();
});
t.request_stop();
```

### Latches, barriers, and semaphores

C++20 adds coordination primitives.

```cpp
std::latch done(2);
std::counting_semaphore<4> sem(1);
```

### Atomic updates

Atomics gain wait/notify, `atomic_ref`, floating-point support, and smart-pointer specializations.

```cpp
std::atomic<int> flag{0};
flag.wait(0);
flag.store(1);
flag.notify_one();
```

### Standard-library three-way comparisons

Many standard-library types gain `<=>` and defaulted comparison support.

```cpp
std::vector a{1, 2};
std::vector b{1, 3};
bool less = (a <=> b) < 0;
```

### Safe integral comparisons

Compare signed and unsigned integers safely.

```cpp
bool b = std::cmp_less(-1, 1u);
bool ok = std::in_range<unsigned>(42);
```

### std::remove_cvref and std::type_identity

Metaprogramming utilities.

```cpp
using T = std::remove_cvref_t<const int&>;
using U = std::type_identity_t<int>;
```

### std::to_address and std::assume_aligned

Pointer utilities for generic code and optimization hints.

```cpp
int* p = std::to_address(vec.begin());
auto* aligned = std::assume_aligned<16>(p);
```

### Allocator construction helpers

Helpers centralize uses-allocator construction.

```cpp
auto args = std::uses_allocator_construction_args<T>(alloc, value);
```

### make_unique_for_overwrite and make_shared_for_overwrite

Creates objects/arrays without value-initializing when overwrite is intended.

```cpp
auto p = std::make_unique_for_overwrite<int[]>(1024);
```

### Heterogeneous unordered lookup

Unordered containers support heterogeneous lookup with transparent hash/equality.

```cpp
std::unordered_map<std::string, int, Hash, Eq> m;
m.find(std::string_view{"key"});
```

### execution::unseq

Adds an unsequenced execution policy.

```cpp
std::for_each(std::execution::unseq, v.begin(), v.end(), f);
```

### std::ssize

Returns signed size.

```cpp
auto n = std::ssize(vec);
```

### Bounded and unbounded array traits

Traits detect array bounds.

```cpp
static_assert(std::is_bounded_array_v<int[3]>);
static_assert(std::is_unbounded_array_v<int[]>);
```

### char8_t library support

Library facilities support `char8_t` and UTF-8 conversions.

```cpp
std::u8string s = u8"text";
```

### C++20 constexpr library expansion

Many algorithms and library types become usable in constant evaluation.

```cpp
constexpr bool ok = [] {
  std::array a{3, 1, 2};
  std::sort(a.begin(), a.end());
  return a[0] == 1;
}();
```

### Feature-test macros and version header

`<version>` exposes feature-test macros for the implementation.

```cpp
#include <version>
#ifdef __cpp_lib_format
// std::format is available
#endif
```

### Standard library header units

C++20 makes standard-library headers importable as header units in module-aware implementations.

```cpp
import <vector>;

std::vector<int> v{1, 2, 3};
```

### C++20 standard-library refinements

C++20 includes many smaller but user-visible library refinements.

```cpp
static_assert(std::is_layout_compatible_v<int, int>);

std::vector<int> v{1, 2, 3};
std::shift_left(v.begin(), v.end(), 1);
```

Examples include `std::memory_order` becoming scoped, `[[nodiscard]]` applied across the library, `std::shift_left` / `std::shift_right`, `std::unwrap_ref_decay` / `std::unwrap_reference`, `std::destroying_delete_t`, `std::is_layout_compatible`, pointer-interconvertibility traits, improvements to `std::span`, `std::basic_stringbuf` buffer access, `std::basic_string::reserve` no longer shrinking, and comparison support for unordered containers.

## C++17 Language Features

### Template argument deduction for class templates

Class template parameters can be deduced from constructors.

```cpp
std::pair p{1, 2.0}; // std::pair<int, double>
```

### Deduction guides

Deduction guides customize CTAD.

```cpp
template<class It>
Container(It, It) -> Container<typename std::iterator_traits<It>::value_type>;
```

### Declaring non-type template parameters with auto

`auto` can deduce non-type template parameter types.

```cpp
template<auto N>
struct Constant {};

Constant<42> c;
```

### Fold expressions

Fold expressions reduce parameter packs.

```cpp
template<class... Ts>
auto sum(Ts... xs) {
  return (... + xs);
}
```

### New rules for auto deduction from braced-init-list

Direct-list `auto` with one element deduces that element type.

```cpp
auto x{1};      // int
auto y = {1};   // std::initializer_list<int>
```

### Constexpr lambda

Lambdas can be evaluated at compile time.

```cpp
constexpr auto twice = [](int x) { return x * 2; };
static_assert(twice(21) == 42);
```

### Lambda capture this by value

`[*this]` captures a copy of the current object.

```cpp
auto f() const {
  return [*this] { return value; };
}
```

### Inline variables

Variables can be `inline`, allowing one definition across translation units.

```cpp
struct Config {
  static inline int value = 42;
};
```

### Nested namespaces

Nested namespaces can be declared compactly.

```cpp
namespace a::b::c {
int x;
}
```

### Namespace and using-declaration improvements

C++17 allows multiple names in one using-declaration and avoids repeating attribute namespaces.

```cpp
using std::begin, std::end;

[[gnu::always_inline, gnu::hot]]
void fast();
```

### Structured bindings

Decompose tuple-like or aggregate objects.

```cpp
auto [it, inserted] = map.insert({1, "one"});
```

### Selection statements with initializer

`if` and `switch` can include init-statements.

```cpp
if (auto it = m.find(k); it != m.end()) {
  use(it->second);
}
```

### Constexpr if

`if constexpr` discards branches at compile time.

```cpp
template<class T>
void f(T x) {
  if constexpr (std::is_integral_v<T>) use_int(x);
}
```

### static_assert with no message

The message argument became optional.

```cpp
static_assert(sizeof(int) >= 4);
```

### noexcept as part of the type system

Function types include whether they are non-throwing.

```cpp
using F = void() noexcept;
```

### New evaluation order rules

C++17 tightens sequencing for many expressions.

```cpp
std::cout << f() << g(); // left operand is sequenced before right in each << step
```

### Guaranteed copy elision

Certain prvalue initializations do not require move/copy constructors.

```cpp
T make() {
  return T{};
}
```

### Temporary materialization conversion

C++17 formalizes when prvalues materialize temporary objects.

```cpp
struct S { int x; };
int n = S{42}.x; // the prvalue S is materialized to access x
```

### UTF-8 character literals

`u8'x'` is a UTF-8 character literal of type `char` in C++17.

```cpp
char c = u8'a';
```

### Hexadecimal floating-point literals

Floating literals can be written in hexadecimal.

```cpp
double x = 0x1.8p+1; // 3.0
```

### Direct-list-initialization of enums

Enums can be initialized from values with braces when non-narrowing.

```cpp
enum byte : unsigned char {};
byte b{42};
```

### C++17 attributes

C++17 adds `[[fallthrough]]`, `[[nodiscard]]`, and `[[maybe_unused]]`.

```cpp
[[nodiscard]] bool ok();
[[maybe_unused]] int debug = 0;
```

### __has_include

Checks whether a header is available.

```cpp
#if __has_include(<optional>)
#include <optional>
#endif
```

### typename in template template parameters

`typename` can be used where `class` was previously required.

```cpp
template<template<typename> typename Wrapper>
struct Use {};
```

### Aggregate initialization with base classes

Aggregates may have public base classes.

```cpp
struct B { int x; };
struct D : B { int y; };
D d{{1}, 2};
```

### Range-for with different begin and end types

The begin and end expressions of a range-for loop can have different types, enabling sentinel-style ranges.

```cpp
for (char c : null_terminated_chars(ptr)) {
  use(c);
}
```

### Pack expansions in using-declarations

Using-declarations can expand parameter packs.

```cpp
template<class... Bases>
struct Overload : Bases... {
  using Bases::operator()...;
};
```

### Over-aligned allocation

C++17 adds allocation support for over-aligned types.

```cpp
struct alignas(64) Block { int data[16]; };
auto* p = new Block;
delete p;
```

### Ignored unknown attributes

Unknown attributes are ignored rather than rejected, preserving portability.

```cpp
[[vendor::custom_hint]]
void f();
```

### C++17 removals

C++17 removes or forbids several obsolete features.

```cpp
// register int x;      // deprecated/removed use
// void f() throw(int); // dynamic exception spec removed
```

Examples include trigraph removal, dynamic exception specification removal, `register` keyword removal as a storage class, and `bool` increment removal.

## C++17 Library Features

### std::variant

Type-safe discriminated union.

```cpp
std::variant<int, std::string> v = "text";
std::string s = std::get<std::string>(v);
```

### std::optional

Represents an optional value.

```cpp
std::optional<int> maybe(bool b) {
  if (b) return 1;
  return std::nullopt;
}
```

### std::any

Type-safe storage for one value of any copyable type.

```cpp
std::any a = 42;
int x = std::any_cast<int>(a);
```

### std::string_view

Non-owning view of string data.

```cpp
std::string_view trim_left(std::string_view s) {
  s.remove_prefix(std::min(s.find_first_not_of(' '), s.size()));
  return s;
}
```

### std::invoke

Uniformly invokes functions, member pointers, and callables.

```cpp
std::invoke(&Widget::run, widget, 1);
```

### std::apply and std::make_from_tuple

`apply` calls a callable with tuple elements; `make_from_tuple` constructs an object from tuple elements.

```cpp
auto t = std::tuple{1, 2};
int x = std::apply(std::plus<>{}, t);
auto p = std::make_from_tuple<std::pair<int, int>>(t);
```

### std::filesystem

Portable filesystem paths and operations.

```cpp
for (const auto& e : std::filesystem::directory_iterator(".")) {
  std::cout << e.path() << '\n';
}
```

### std::byte

Distinct byte type for object representations.

```cpp
std::byte b{0x2a};
auto n = std::to_integer<int>(b);
```

### Node handles and splicing for maps and sets

Associative containers can extract and insert nodes without reallocating elements.

```cpp
auto node = map.extract("old");
node.key() = "new";
map.insert(std::move(node));
```

### try_emplace and insert_or_assign

Map insertion APIs avoid unnecessary construction or assign existing values.

```cpp
m.try_emplace(key, expensive_arg);
m.insert_or_assign(key, value);
```

### Parallel algorithms

Many algorithms accept execution policies.

```cpp
std::sort(std::execution::par, v.begin(), v.end());
```

### std::sample

Randomly samples elements without replacement.

```cpp
std::sample(v.begin(), v.end(), std::back_inserter(out), 5, rng);
```

### std::clamp

Clamps a value between bounds.

```cpp
int x = std::clamp(n, 0, 100);
```

### std::reduce and transform_reduce

Reduction algorithms, with optional parallel execution.

```cpp
auto sum = std::reduce(v.begin(), v.end());
auto dot = std::transform_reduce(a.begin(), a.end(), b.begin(), 0);
```

### Prefix sum algorithms

Inclusive/exclusive scans and transform scans.

```cpp
std::inclusive_scan(v.begin(), v.end(), out.begin());
std::transform_exclusive_scan(v.begin(), v.end(), out.begin(), 0, std::plus<>{}, square);
```

### GCD and LCM

Integer greatest common divisor and least common multiple.

```cpp
auto g = std::gcd(12, 18);
auto l = std::lcm(12, 18);
```

### std::not_fn

Creates a negating function wrapper.

```cpp
auto odd = std::not_fn([](int x) { return x % 2 == 0; });
```

### String conversion to/from numbers

`std::to_chars` and `std::from_chars` are low-level non-allocating conversions.

```cpp
char buf[16];
auto [p, ec] = std::to_chars(buf, buf + 16, 123);
```

### Rounding functions for chrono durations and timepoints

Chrono gains `floor`, `ceil`, `round`, and `abs`.

```cpp
using namespace std::chrono;
auto s = round<seconds>(milliseconds{1500});
```

### Polymorphic memory resources

`std::pmr` provides runtime-polymorphic allocation.

```cpp
std::pmr::monotonic_buffer_resource pool;
std::pmr::vector<int> v{&pool};
```

### Uninitialized memory algorithms

Algorithms construct and destroy objects in raw storage.

```cpp
std::uninitialized_value_construct_n(ptr, n);
std::destroy_n(ptr, n);
```

### std::weak_from_this

Obtains a weak pointer from `enable_shared_from_this`.

```cpp
auto w = shared_from_this_object.weak_from_this();
```

### std::aligned_alloc and aligned new

Support for aligned allocation.

```cpp
void* p = std::aligned_alloc(64, 1024);
std::free(p);
```

### shared_ptr array support

`std::shared_ptr` can manage arrays.

```cpp
std::shared_ptr<int[]> p(new int[10]);
```

### std::as_const

Produces a const lvalue reference.

```cpp
auto& c = std::as_const(obj);
```

### Searchers

Search algorithm helpers for efficient substring/range search.

```cpp
auto searcher = std::boyer_moore_searcher(needle.begin(), needle.end());
auto it = std::search(haystack.begin(), haystack.end(), searcher);
```

### Logical type traits and std::void_t

Trait combinators and detection helper.

```cpp
template<class T>
using value_type_t = typename T::value_type;

template<class T>
using has_value_type = std::void_t<value_type_t<T>>;
```

### Type trait variable templates

Traits gain `_v` helpers.

```cpp
static_assert(std::is_integral_v<int>);
```

### New C++17 type traits

Traits such as `is_swappable`, `is_invocable`, `is_aggregate`, and `has_unique_object_representations`.

```cpp
static_assert(std::is_invocable_v<decltype([]{})>);
```

### Non-member size, empty, and data

Generic access to container/array properties.

```cpp
auto n = std::size(array);
auto p = std::data(array);
```

### Mathematical special functions

Special functions such as beta, zeta, and Legendre polynomials.

```cpp
double x = std::riemann_zeta(2.0);
```

### 3D std::hypot

`std::hypot` supports three arguments.

```cpp
double d = std::hypot(x, y, z);
```

### Hardware interference sizes

Constants expose cache-line interference hints.

```cpp
alignas(std::hardware_destructive_interference_size) std::atomic<int> counter;
```

### std::launder

Obtains a usable pointer after certain object lifetime changes.

```cpp
T* p = std::launder(reinterpret_cast<T*>(&storage));
```

### std::uncaught_exceptions

Returns the number of active uncaught exceptions.

```cpp
int before = std::uncaught_exceptions();
```

### std::scoped_lock

Locks multiple mutexes with deadlock avoidance.

```cpp
std::scoped_lock lock(m1, m2);
```

### std::timespec_get

C time query function added to C++.

```cpp
std::timespec ts;
std::timespec_get(&ts, TIME_UTC);
```

### Standard-library deduction guides

Standard library templates gain deduction guides.

```cpp
std::vector v{1, 2, 3}; // std::vector<int>
```

### C++17 standard-library refinements

C++17 includes smaller library facilities and refinements alongside the headline vocabulary types.

```cpp
static_assert(std::bool_constant<true>::value);

std::shared_mutex m;
std::shared_lock lock(m);
```

Examples include `std::bool_constant`, `std::shared_mutex`, transparent `std::owner_less<void>`, `std::allocator_traits::is_always_equal`, minimum incomplete-type support for `vector`/`list`/`forward_list`, changed `emplace_back` return types for some containers, `shared_ptr::weak_type`, `std::hash<std::filesystem::path>`, constexpr improvements for iterators, arrays, range access, `char_traits`, and chrono duration/time_point members.

## C++14 Language Features

### Binary literals

Integer literals can be written in base 2.

```cpp
auto mask = 0b1010'0101;
```

### Digit separators

Single quotes can separate digits in numeric literals.

```cpp
auto million = 1'000'000;
```

### Generic lambda expressions

Lambda parameters can use `auto`.

```cpp
auto id = [](auto x) { return x; };
```

### Lambda capture initializers

Captures can introduce initialized data members in the closure.

```cpp
auto f = [p = std::make_unique<int>(1)] { return *p; };
```

### Return type deduction

Functions can deduce return type from `return` statements.

```cpp
auto add(int a, int b) {
  return a + b;
}
```

### decltype(auto)

`decltype(auto)` preserves reference and cv qualifiers during deduction.

```cpp
decltype(auto) get_ref(int& x) {
  return x;
}
```

### Relaxing constraints on constexpr functions

`constexpr` functions can contain local variables, loops, and branches.

```cpp
constexpr int factorial(int n) {
  int r = 1;
  for (int i = 2; i <= n; ++i) r *= i;
  return r;
}
```

### Variable templates

Variables can be templated.

```cpp
template<class T>
constexpr T pi = T(3.1415926535897932385L);
```

### [[deprecated]] attribute

Marks entities as deprecated.

```cpp
[[deprecated("use new_api")]]
void old_api();
```

### Sized deallocation

Deallocation functions can receive object size.

```cpp
void operator delete(void* p, std::size_t size) noexcept {
  std::free(p);
}
```

### new/delete elision

Implementations may combine or elide allocations in more cases.

```cpp
auto p = new T;
delete p;
```

### Aggregates with default member initializers

Aggregates can have default member initializers.

```cpp
struct S { int x = 1; int y; };
S s{.y = 2};
```

## C++14 Library Features

### User-defined literals for standard library types

Standard suffixes create strings, chrono durations, and complex values.

```cpp
using namespace std::chrono_literals;
using namespace std::string_literals;
auto s = "hello"s;
auto t = 10ms;
```

### Compile-time integer sequences

`std::integer_sequence` represents integer packs.

```cpp
template<std::size_t... I>
void f(std::index_sequence<I...>);

f(std::make_index_sequence<3>{});
```

### std::make_unique

Creates `std::unique_ptr` safely.

```cpp
auto p = std::make_unique<int>(42);
```

### Shared timed mutexes and shared locks

Reader/writer locking primitives.

```cpp
std::shared_timed_mutex m;
std::shared_lock read_lock(m);
```

### std::exchange

Replaces a value and returns the old one.

```cpp
auto old = std::exchange(x, 0);
```

### std::quoted

Stream manipulator for quoted strings.

```cpp
std::cout << std::quoted("hello world");
```

### Transparent comparators and heterogeneous lookup

Transparent comparators allow lookup with compatible key types.

```cpp
std::set<std::string, std::less<>> s;
s.find(std::string_view{"key"});
```

### Tuple by type and tuple aliases

Tuples can be accessed by unique element type, and tuple traits gain alias helpers such as `std::tuple_element_t`.

```cpp
std::tuple<int, std::string> t{1, "one"};
auto& s = std::get<std::string>(t);
using T = std::tuple_element_t<0, decltype(t)>;
```

### Type trait aliases

Type traits gain `_t` aliases.

```cpp
using T = std::remove_reference_t<int&>;
```

### std::is_null_pointer and std::is_final

C++14 adds additional type traits.

```cpp
static_assert(std::is_null_pointer<decltype(nullptr)>::value);
static_assert(!std::is_final<int>::value);
```

### Dual-range algorithm overloads

Algorithms such as `equal`, `mismatch`, and `is_permutation` gain range-pair overloads.

```cpp
bool same = std::equal(a.begin(), a.end(), b.begin(), b.end());
```

### std::make_reverse_iterator

Creates reverse iterators with type deduction.

```cpp
auto rit = std::make_reverse_iterator(v.end());
```

### C++14 constexpr library refinements

C++14 makes more standard-library components usable in constant expressions.

```cpp
constexpr std::array<int, 2> a{{1, 2}};
static_assert(a[0] == 1);

constexpr std::complex<double> z{1.0, 2.0};
```

Examples include constexpr support for parts of `<complex>`, `<chrono>`, `<array>`, `<initializer_list>`, `<utility>`, and `<tuple>`, plus fixes for non-const constexpr member functions.

### C++14 standard-library refinements

C++14 adds smaller library utilities and fixes.

```cpp
using C = std::integral_constant<int, 3>;
static_assert(C{}() == 3);
```

Examples include improved `std::integral_constant`, empty forward iterators, SFINAE-friendly `std::result_of`, `std::tuple_element_t`, and standard-library type trait refinements.

## C++11 Language Features

### Move semantics

Move semantics transfer resources from objects that can be treated as expiring.

```cpp
std::vector<int> a = make_vector();
std::vector<int> b = std::move(a);
```

### Rvalue references

`T&&` binds to rvalues for non-template `T`.

```cpp
void f(std::string&& s);
f(std::string{"tmp"});
```

### Forwarding references

`T&&` with deduced `T` preserves lvalue/rvalue category.

```cpp
template<class T>
void wrapper(T&& x) {
  call(std::forward<T>(x));
}
```

### Variadic templates

Templates can accept parameter packs.

```cpp
template<class... Ts>
struct TypeList {};
```

### Initializer lists

Braced lists can initialize objects and bind to `std::initializer_list`.

```cpp
std::vector<int> v{1, 2, 3};
```

### Static assertions

Compile-time assertions.

```cpp
static_assert(sizeof(void*) >= 4, "pointer too small");
```

### auto

`auto` deduces variable types.

```cpp
auto it = v.begin();
```

### Lambda expressions

Anonymous function objects with captures.

```cpp
int base = 10;
auto add = [base](int x) { return base + x; };
```

### decltype

Gets the declared type or expression type.

```cpp
decltype(expr) value = expr;
```

### Type aliases

`using` creates aliases and alias templates.

```cpp
template<class T>
using Vec = std::vector<T>;
```

### nullptr

Type-safe null pointer literal.

```cpp
int* p = nullptr;
```

### Strongly-typed enums

Scoped enums avoid implicit integer conversion and name leakage.

```cpp
enum class Color { red, green };
Color c = Color::red;
```

### Forward-declared enums and fixed underlying enum types

Enums can specify underlying type and be forward declared.

```cpp
enum class Error : int;
enum class Error : int { ok, fail };
```

### Attributes

Standard attribute syntax.

```cpp
[[noreturn]] void fatal();
```

### [[carries_dependency]]

`[[carries_dependency]]` marks dependency propagation for some low-level concurrent code.

```cpp
[[carries_dependency]] int* get_pointer();

void consume([[carries_dependency]] int* p);
```

### constexpr

Marks values/functions usable in constant expressions.

```cpp
constexpr int square(int x) { return x * x; }
```

### Literal types

Types usable in constant expressions under literal-type rules.

```cpp
struct Point {
  int x;
  constexpr Point(int x) : x(x) {}
};
```

### Delegating constructors

Constructors can call other constructors in the same class.

```cpp
struct S {
  S(int x) : x(x) {}
  S() : S(0) {}
  int x;
};
```

### Inheriting constructors

Derived classes can inherit base constructors.

```cpp
struct D : Base {
  using Base::Base;
};
```

### User-defined literals

Custom literal suffixes.

```cpp
long double operator"" _deg(long double d) { return d * 3.14159L / 180; }
auto r = 90.0_deg;
```

### Explicit virtual overrides

`override` checks that a function overrides a base virtual.

```cpp
void draw() override;
```

### Final specifier

Prevents overriding or deriving.

```cpp
struct Leaf final {};
```

### Default functions

Explicitly requests compiler-generated special member functions.

```cpp
struct S {
  S() = default;
};
```

### Deleted functions

Explicitly disables functions.

```cpp
struct NonCopyable {
  NonCopyable(const NonCopyable&) = delete;
};
```

### Range-based for loops

Iterates over ranges.

```cpp
for (int x : v) {
  std::cout << x;
}
```

### Special member functions for move semantics

Classes can define move constructors and move assignment.

```cpp
struct S {
  S(S&&) noexcept = default;
  S& operator=(S&&) noexcept = default;
};
```

### Converting constructors

Constructors can convert from argument types, with braced initialization preventing narrowing.

```cpp
struct S { S(int); };
S s = 1;
```

### Explicit conversion functions

Conversion operators can be explicit.

```cpp
struct S {
  explicit operator bool() const { return true; }
};
```

### Inline namespaces

Members of inline namespaces are visible as members of the enclosing namespace.

```cpp
namespace api {
inline namespace v2 {
void f();
}
}
```

### Non-static data member initializers

Members can have default initializers.

```cpp
struct S { int x = 0; };
```

### Right angle brackets

Nested template closers no longer need spaces.

```cpp
std::vector<std::vector<int>> v;
```

### Ref-qualified member functions

Member functions can be overloaded for lvalue/rvalue `*this`.

```cpp
struct S {
  int& get() &;
  int&& get() &&;
};
```

### Trailing return types

Return types can appear after the parameter list.

```cpp
auto add(int a, int b) -> int { return a + b; }
```

### Noexcept specifier and operator

`noexcept` specifies and queries throwing behavior.

```cpp
void f() noexcept;
static_assert(noexcept(f()));
```

### alignas and alignof

Controls and queries alignment.

```cpp
struct alignas(64) CacheLine { int x; };
auto a = alignof(CacheLine);
```

### Thread-local storage

`thread_local` gives each thread its own object.

```cpp
thread_local int counter = 0;
```

### long long

Standardizes a type at least 64 bits wide.

```cpp
long long big = 9'000'000'000LL;
```

### char32_t and char16_t

Character types for UTF-16 and UTF-32 code units.

```cpp
char16_t c16 = u'a';
char32_t c32 = U'a';
```

### Unicode string literals

String literal prefixes for UTF encodings.

```cpp
auto a = u8"text";
auto b = u"text";
auto c = U"text";
```

### Raw string literals

String literals without escape processing.

```cpp
auto re = R"(\d+\.\d+)";
```

### Generalized unions

Unions can contain non-trivial members, with manual lifetime management.

```cpp
union U {
  std::string s;
  int i;
  U() : i(0) {}
  ~U() {}
};
```

### Generalized PODs

C++11 refines POD into trivial and standard-layout concepts.

```cpp
static_assert(std::is_standard_layout<S>::value);
```

### Memory model

C++11 defines a multithreaded memory model and data-race rules.

```cpp
std::atomic<int> ready{0};
ready.store(1, std::memory_order_release);
```

### C99 preprocessor compatibility

C++11 incorporates C99 preprocessor behavior, including variadic macros.

```cpp
#define LOG(fmt, ...) std::printf(fmt, __VA_ARGS__)
```

### Extended friend declarations

Friend declarations can name template parameters and types more flexibly.

```cpp
template<class T>
class Friend;

class X {
  template<class T>
  friend class Friend;
};
```

### Expression SFINAE

Substitution failure applies to more expression contexts, enabling detection idioms.

```cpp
template<class T>
auto has_begin(int) -> decltype(std::declval<T&>().begin(), std::true_type{});

template<class>
auto has_begin(...) -> std::false_type;
```

### Magic statics

Function-local static initialization is thread-safe.

```cpp
Logger& logger() {
  static Logger instance;
  return instance;
}
```

### Local and unnamed types as template arguments

Local types can be used as template arguments.

```cpp
void f() {
  struct Local {};
  std::vector<Local> v;
}
```

### sizeof on non-static data members

`sizeof` can name a non-static data member without an object.

```cpp
struct S { int x; };
static_assert(sizeof(S::x) == sizeof(int));
```

### Extern templates

Suppresses implicit instantiation in a translation unit.

```cpp
extern template class std::vector<int>;
```

### Garbage collector support interface

C++11 included minimal reachability/GC support hooks, later removed in C++23.

```cpp
std::declare_reachable(p);
std::undeclare_reachable(p);
```

## C++11 Library Features

### std::move

Casts to an rvalue reference.

```cpp
auto p2 = std::move(p1);
```

### std::forward

Preserves value category in forwarding references.

```cpp
template<class T>
void f(T&& x) { g(std::forward<T>(x)); }
```

### std::thread

Represents a thread of execution.

```cpp
std::thread t([] { work(); });
t.join();
```

### Mutexes and locks

Mutex and lock types support mutual exclusion.

```cpp
std::mutex m;
std::lock_guard<std::mutex> lock(m);
```

### Condition variables

Block threads until notified.

```cpp
std::condition_variable cv;
std::unique_lock lock(m);
cv.wait(lock, [] { return ready; });
```

### Futures, promises, and packaged tasks

Communicate asynchronous results.

```cpp
std::promise<int> p;
std::future<int> f = p.get_future();
p.set_value(42);
```

### std::async

Runs a callable asynchronously or lazily and returns a future.

```cpp
auto fut = std::async(std::launch::async, compute);
auto value = fut.get();
```

### Atomics library

Atomic objects and operations.

```cpp
std::atomic<int> x{0};
x.fetch_add(1);
```

### std::to_string and numeric string conversions

Conversions between numbers and strings.

```cpp
auto s = std::to_string(42);
int n = std::stoi("42");
```

### Type traits

Compile-time type queries and transformations.

```cpp
static_assert(std::is_integral<int>::value);
using T = std::remove_reference<int&>::type;
```

### Smart pointers

`unique_ptr`, `shared_ptr`, and `weak_ptr` manage dynamic objects.

```cpp
auto p = std::make_shared<int>(42);
```

### std::chrono

Time points, durations, and clocks.

```cpp
auto start = std::chrono::steady_clock::now();
```

### Tuples

Fixed-size heterogeneous collections.

```cpp
auto t = std::make_tuple(1, "x");
auto x = std::get<0>(t);
```

### std::tie

Creates a tuple of lvalue references.

```cpp
int a;
std::string b;
std::tie(a, b) = std::tuple{1, "x"};
```

### std::array

Fixed-size array container.

```cpp
std::array<int, 3> a{1, 2, 3};
```

### std::forward_list

Singly linked list.

```cpp
std::forward_list<int> xs{1, 2, 3};
```

### Unordered containers

Hash-based associative containers.

```cpp
std::unordered_map<std::string, int> m;
```

### std::make_shared

Creates `shared_ptr` with a single allocation for object/control block.

```cpp
auto p = std::make_shared<Widget>();
```

### std::ref and std::reference_wrapper

Stores references in copyable wrappers.

```cpp
int x = 0;
auto r = std::ref(x);
```

### std::begin and std::end

Generic begin/end, including raw arrays.

```cpp
int a[] = {1, 2};
auto first = std::begin(a);
```

### std::cbegin, cend, crbegin, and crend

Const and reverse range access helpers.

```cpp
auto first = std::cbegin(v);
auto last = std::cend(v);
auto rfirst = std::crbegin(v);
```

### std::function

Type-erased callable wrapper.

```cpp
std::function<int(int)> f = [](int x) { return x + 1; };
```

### std::bind and std::mem_fn

Callable adapters.

```cpp
auto f = std::bind(std::plus<>{}, 1, std::placeholders::_1);
```

### std::hash

Hash function object used by unordered containers.

```cpp
std::size_t h = std::hash<std::string>{}("key");
```

### Regular expressions

Regex matching and replacement.

```cpp
bool ok = std::regex_match("123", std::regex{R"(\d+)"});
```

### Random number library

Engines and distributions.

```cpp
std::mt19937 rng(std::random_device{}());
std::uniform_int_distribution<int> dist(1, 6);
```

### System error library

Portable error codes and categories.

```cpp
std::error_code ec = std::make_error_code(std::errc::invalid_argument);
```

### Exception propagation library

Store and rethrow exceptions across threads.

```cpp
std::exception_ptr ep = std::current_exception();
```

### std::initializer_list

Library type backing braced initializer-list arguments.

```cpp
void f(std::initializer_list<int> xs);
f({1, 2, 3});
```

### Move iterators

Iterators that move from dereferenced elements.

```cpp
std::vector<std::string> dst(std::make_move_iterator(src.begin()),
                             std::make_move_iterator(src.end()));
```

### Allocator traits and scoped allocators

Generic allocator interface and nested-container allocator propagation.

```cpp
using traits = std::allocator_traits<std::allocator<int>>;
```

### std::unique_ptr

Exclusive-ownership smart pointer.

```cpp
std::unique_ptr<int> p(new int(42));
```

### std::weak_ptr

Non-owning observer for `shared_ptr` control blocks.

```cpp
std::weak_ptr<int> w = shared;
if (auto s = w.lock()) use(*s);
```

### std::enable_shared_from_this

Allows an object owned by `shared_ptr` to create more `shared_ptr`s to itself.

```cpp
struct S : std::enable_shared_from_this<S> {
  std::shared_ptr<S> self() { return shared_from_this(); }
};
```

### std::addressof

Gets the real address even if `operator&` is overloaded.

```cpp
T* p = std::addressof(obj);
```

### std::pointer_traits

Generic pointer-like type traits.

```cpp
using P = std::pointer_traits<int*>::element_type;
```

### std::aligned_storage and std::aligned_union

Raw aligned storage utilities, later deprecated.

```cpp
typename std::aligned_storage<sizeof(T), alignof(T)>::type storage;
```

### std::ratio

Compile-time rational arithmetic.

```cpp
using half = std::ratio<1, 2>;
```

### std::type_index

Wrapper around `std::type_info` usable in associative containers.

```cpp
std::unordered_map<std::type_index, std::string> names;
names[typeid(int)] = "int";
```

### New C++11 algorithms

Adds algorithms such as `all_of`, `any_of`, `none_of`, `copy_if`, `copy_n`, `find_if_not`, `iota`, `is_sorted`, `is_heap`, `is_permutation`, `minmax`, `shuffle`, and partition helpers.

```cpp
bool all_even = std::all_of(v.begin(), v.end(), [](int x) { return x % 2 == 0; });
```

### Container emplace operations

Containers can construct elements in place.

```cpp
std::vector<std::string> v;
v.emplace_back(10, 'x');
```

### Iterator improvements

Utilities such as `std::next` and `std::prev`.

```cpp
auto second = std::next(v.begin());
```

### Fixed-width integer types

`<cstdint>` provides types such as `std::int32_t` and `std::uint64_t`.

```cpp
std::uint64_t id = 0;
```

### Floating-point environment

`<cfenv>` controls floating-point flags and rounding.

```cpp
std::feclearexcept(FE_ALL_EXCEPT);
```

### Unicode conversion functions and facets

C++11 added Unicode conversion functions and locale facets.

```cpp
std::wstring_convert<std::codecvt_utf8_utf16<char16_t>, char16_t> conv;
```

### Money, time, and hexfloat I/O manipulators

C++11 adds and updates I/O manipulators for money, time, and hexadecimal floating-point formatting.

```cpp
std::cout << std::hexfloat << 1.5;
std::cout << std::put_time(&tm, "%F");
```

### Non-COW std::basic_string

C++11 effectively disallows copy-on-write `std::basic_string` implementations by requiring iterator and reference behavior incompatible with COW.

```cpp
std::string a = "x";
std::string b = a;
b[0] = 'y'; // must not modify a
```

## References

- ISO C++11, C++14, C++17, C++20, and C++23 standard feature sets.
- cppreference language and library feature summaries.
- WG21 proposal history for C++20 and C++23 features.
