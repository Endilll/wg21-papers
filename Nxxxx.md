---
title: "Unevaluated operands"
document: Nxxxx
date: 2026-12-03
audience: WG14
author:
  - name: Vlad Serebrennikov
    email: <serebrennikov.vladislav@gmail.com>
  - name: Aaron Ballman
    email: <aaron@aaronballman.com>
toc: true
toc-depth: 2
---

# Abstract

[N3909](https://open-std.org/JTC1/SC22/WG14/www/docs/n3909.htm) "Discarded VI" introduces a notion of "discarded". We believe that one of the aspects of it is harmul to portability of programs. Additionally, we find the term "discarded" confusing given its usage in the C Standard itself, and unnecessarily conflicting with the pre-existing term "unevaluated operand" that C++ introduced decades ago, and open-source implementations of C picked for their internal needs.

# "Not evaluated" alone is not sufficient

Some expressions do not require evaluation, because the value of the expression is not relevant to program semantics.
This happens in two distinct scenarios the Standard needs to distinguish:

1) Functions and objects within an expression that have to be defined somewhere in the program.
2) Functions and objects within an expression that don't have to be defined anywhere in the program.

An example of (1) is with `some_object` in:

```c
extern int some_object;
int i = 1;
i ? 2 : some_object;
```

An example of (2) is with `another_object` in:

```c
extern int another_object;
alignof(another_object);
```

## Why "unevaluated operand"?

This paper chose the term "unevaluted operand" for expressions whose value is not needed and which do not cause definitions to be need for linking (described as scenario 2 in the previous section) over other alternatives, because it's the term that the existing implementations use to refer to the likes of the operand of `sizeof`. We were able to confirm such usage in Clang, GCC, EDG, MSVC, and SDCC. We also inspected the source code of TCC, but we didn't find any terms used to describe the operand of `sizeof`. We believe the C Standard should use the existing term to avoid an unnecessary confusion for implementers.

# Operands of logical operators have to have definitions

One of the changes N3909 proposes is to "discard" (make an unevaluated operand) the second operand of the logical AND and OR operators if the first operand is an integral constant expression equal to 0. This hurts portability of programs, because correctness of a program will depend on a quality-of-implementation matter of constant evaluation capabilities ([Compiler Explorer](https://godbolt.org/z/Yd44vz91n)):

```c
#include <string.h>

extern int i; // definition of 'i' is never provided

int main() {
  return strlen("") && i;
}
```

Clang, GCC, and SDCC compile and link this program without issuing diagnostics, while TCC issues a diagnostic that `i` is not defined. We believe the status quo is that this program has undefined behavior, because it violates [N3886 6.9.1 paragraph 6](https://cstd.eisie.net/n3886.html#6.9.1p6), while N3909 will make this example well-formed.

Clang and GCC would also reject this program if `-fno-builtin` is passed. For reference, C++ considers this program "ill-formed; no diagnostics required" per [N5054 [basic.def.odr] paragraph 12](https://eel.is/c++draft/basic.def.odr#12.sentence-1), which is what C considers the undefined behavior.

# Approach

- Subexpressions are defined as expressions which are not full expressions.
- An example is added that makes it clear that array length expressions are a subexpression of the expression that contains the type-name (e.g. `alignof`).
- A term "unevaluated operand" is introduced.
- Subexpressions of an unevaluated operand are unevaluated operands themselves, except for array length expressions.
- Unevaluated operands are not evaluated.
- Unevaluated operands do not cause definitions to be needed for linking.
- Certain operands of `sizeof`, `alignof`, `_Countof`, `typeof`, `_Generic` are specified to be unevaluated in their respective subclauses; two enumerations of them in 6.9.1 "External definitions" are removed.
- In contrast to N3909, operands of the logical AND and OR are _not_ unevaluated, i.e. they are needed for linking.

# Proposed wording

:::draftnote
Until publication I'm quoting all the wording that talks about evaluation and program execution, so that it's all in one place for us to consider.
:::

## 3.1 access (verb)

> [4]{.pnum} Note 3 to entry: Expressions that are not evaluated do not access objects.

## 5.2.2.4 Program semantics

Change 5.2.2.4 paragraph 3 as follows:

> [3]{.pnum} _Evaluation_ of an expression in general includes both value computations and initiation of side effects.
> Value computation for an lvalue expression includes determining the identity of the designated object.
> [In some contexts, _unevaluated operands_ appear (6.5.2.1, 6.5.4.5, 6.7.3.6); unevaluated operands are not evaluated.]{.add}
>
> [4]{.pnum} [. . .]
>
> [5]{.pnum} In the abstract machine, all expressions are evaluated as specified by the semantics.
> An actual implementation is not required to evaluate part of an expression if it can deduce that its value is not used and that no needed side effects are produced (including any caused by calling a function or through volatile access to an object).
>
> [6]{.pnum} [. . .] The least requirements on a conforming implementation are:
>
> - Volatile accesses to objects are evaluated strictly according to the rules of the abstract machine.
> - At program termination, all data written into files shall be identical to the result that execution of the program according to the abstract semantics would have produced.
> - The input and output dynamics of interactive devices shall take place as specified in 7.24.3.
>   The intent of these requirements is that unbuffered or line-buffered output appear as soon as possible, to ensure that prompting messages appear prior to a program waiting for input.
>
> This is the _observable behavior_ of the program.

## 5.3.5.3.3 Characteristics of floating types `<float.h>`

> [28]{.pnum} Each of the signaling NaN macros
> ```c
>       FLT_SNAN
>       DBL_SNAN
>       LDBL_SNAN
> ```
> is defined if and only if the respective type contains signaling NaNs.
> They expand to a constant expression of the respective type representing a signaling NaN.
> If a signaling NaN macro, optionally preceded by the unary + or - operator, is used as an initializer that is evaluated at translation time to initialize an object of the same type, the object is initialized with a signaling NaN value.

## 6.2.4 Storage durations of objects

> [2]{.pnum} The lifetime of an object is the portion of program execution during which storage is guaranteed to be reserved for it.
> An object exists, has a constant address, if any,^20)^ and retains its last-stored value throughout its lifetime.^21)^
> If an object is referred to outside of its lifetime, the behavior is undefined.
> If a pointer value is used in an evaluation after the object the pointer points to (or just past) reaches the end of its lifetime, the behavior is undefined.
> The representation of a pointer object becomes indeterminate when the object the pointer points to (or just past) reaches the end of its lifetime.
>
> [footnote20]{.pnum} The term "constant address" means that two pointers to the object constructed at possibly different times will compare equal.
> The address can be different during two different executions of the same program.
>
> [footnote21]{.pnum} In the case of a volatile object, the last store is not required to be explicit in the program.
>
> [3]{.pnum} [. . .]
>
> [4]{.pnum} An object whose identifier is declared with the storage-class specifier `thread_local` has _thread storage duration_.
> Its explicit or implicit initializer is evaluated prior to program execution, its lifetime is the entire execution of the thread for which it is created, and its stored value is initialized with the previously determined value when the thread is started.
> There is a distinct object per thread, and use of the declared name in an expression refers to the object associated with the thread evaluating the expression.
> The result of attempting to indirectly access an object with thread storage duration from a thread other than the one with which the object is associated is implementation-defined.
>
> [5]{.pnum} [. . .]
>
> [6]{.pnum} For such an object that has a known constant size, see 6.2.5, its lifetime extends from entry into the block with which it is associated until execution of that block ends in any way.
> (Entering an enclosed block or calling a function suspends, but does not end, execution of the current block.)
> If the block is entered recursively, a new instance of the object is created each time.
> The initial representation of the object is indeterminate.
> If an initialization is specified for the object and it is not specified with `constexpr`, it is performed each time the declaration or compound literal is reached in the execution of the block; if it is specified with `constexpr` the initializer is evaluated once at translation time and the new instance of the object is initialized to that fixed value each time the specification is reached; otherwise, the representation of the object becomes indeterminate each time the declaration is reached.
>
> [7]{.pnum} [. . .]
>
> [8]{.pnum} A non-lvalue expression with structure or union type, where the structure or union contains a member with array type (including, recursively, members of all contained structures and unions) refers to an object with automatic storage duration and temporary lifetime.^23)^
> Its lifetime begins when the expression is evaluated and its initial value is the value of the expression.
> Its lifetime ends when the evaluation of the containing full expression ends.
> Any attempt to modify an object with temporary lifetime results in undefined behavior.
> An object with temporary lifetime behaves as if it were declared with the type of its value for the purposes of effective type.
> Such an object may not have a unique address.
>
> [footnote23]{.pnum} The address of such an object is taken implicitly when an array member is accessed.

## 6.3.3.1 Lvalues, arrays, and function designators

> [1]{.pnum} An lvalue is an expression (with an object type other than `void`) that potentially designates an object;^43)^ if an lvalue does not designate an object when it is evaluated, the behavior is undefined.
> When an object is said to have a particular type, the type is specified by the lvalue used to designate the object.
> A _modifiable lvalue_ is an lvalue that does not have array type, does not have an incomplete type, does not have a const-qualified type, and if it is a structure or union, does not have any member (including, recursively, any member or element of all contained aggregates or unions) with a const-qualified type.
>
> [footnote43]{.pnum} The name "lvalue" comes originally from the assignment expression `E1 = E2`, in which the left operand `E1` is required to be a (modifiable) lvalue.
> It is perhaps better considered as representing an object "locator value".
> What is sometimes called "rvalue" is in this document described as the "value of an expression".
> An obvious example of an lvalue is an identifier of an object.
> As a further example, if `E` is a unary expression that is a pointer to an object, `*E` is an lvalue that designates the object to which `E` points.

## 6.3.3.2 void

> [1]{.pnum} An expression that has type `void` is a `void` _expression_.
> If an expression of any other type is evaluated as a void expression, its value or designator is discarded.
> (A void expression is evaluated for its side effects.)

## 6.4.9 Preprocessing numbers

### Semantics

> [4]{.pnum} A preprocessing number does not have type or a value; it acquires both after a successful conversion (as part of translation phase 7 (5.2.1.2)) to a floating or integer literal.
> This notwithstanding for the evaluation of expressions within conditional source inclusion (6.10.2) and to determine the `limit` parameter for binary resource inclusion (6.10.4), preprocessing numbers which have the form of an integer literal are interpreted as such.
> For the determination of a line number in a `#line` directive (6.10.6), digit sequences that match the requirements for a preprocessing number are interpreted as numbers as well and the interpretation is of a decimal integer, even if the leading digit is `0`.

## 6.5.1 Expressions

### Semantics

Change 6.5.1 paragraph 4 as follows:

> [4]{.pnum} The grouping of operators and operands is indicated by the syntax.^67)^
> [A subexpression _S_ of an unevaluated operand is an unevaluated operand, unless _S_ is an array length expression.]{.add}
> Except as specified later, side effects and value computations of subexpressions are unsequenced.^68)^
>
> [footnote67]{.pnum} The syntax specifies the precedence of operators in the evaluation of an expression, which is the same as the order of the major subclauses of this subclause, highest precedence first. Thus, for example, the expressions allowed as the operands of the binary `+` operator (6.5.7) are those expressions defined in 6.5.2 through 6.5.7. The exceptions are cast expressions (6.5.5) as operands of unary operators (6.5.4), and an operand contained between any of the following pairs of operators: grouping parentheses `()` (6.5.2), generic selection parentheses `()` (6.5.2.1), subscripting brackets `[]` (6.5.3.2), function-call parentheses `()` (6.5.3.3), and the conditional operator `?:` (6.5.16).
> Within each major subclause, the operators have the same precedence. Left- or right-associativity is indicated in each subclause by the syntax for the expressions discussed therein.
>
> [footnote68]{.pnum} In an expression that is evaluated more than once during the execution of a program, unsequenced and indeterminately sequenced evaluations of its subexpressions can be performed inconsistently in different evaluations.
>
> [5]{.pnum} [. . .]
>
> [6]{.pnum} If an _exceptional condition_ occurs during the evaluation of an expression (that is, if the result is not mathematically defined or not in the range of representable values for its type), the behavior is undefined.

## 6.5.2.1 Generic selection

### Semantics

Change 6.5.2.1 paragraph 3 as follows:

> [3]{.pnum} The generic controlling operand[, array length expressions, and typeof operators contained in the type names of generic associations are not evaluated]{.rm} [is an unevaluated operand]{.add}.
> If a generic selection has a generic association with a type name that is compatible with the controlling type, then the result expression of the generic selection is the expression in that generic association.
> Otherwise, the result expression of the generic selection is the expression in the default generic association.
> None of the expressions from any other generic association of the generic selection is evaluated.

::: draftnote
The operand of `typeof` operators is specified as an unevaluated operand in 6.7.3.6. Constant array length expressions need to be evaluated in order to determine the compatibility of array types, and non-constant array length expression are replaced with `*` per N3348, so the specification of `_Generic` needs not to be concerned with array length expressions.
:::

## 6.5.3.3 Function calls

### Semantics

> [4]{.pnum} An argument can be an expression of any complete object type.
> In preparing for the call to a function, the arguments are evaluated, and each parameter is assigned the value of the corresponding argument.^77)^
>
> [footnote77]{.pnum} A function can change the values of its parameters, but these changes cannot affect the values of the arguments.
> On the other hand, it is possible to pass a pointer to an object, and the function can then change the value of the object pointed to.
> A parameter declared to have array or function type is adjusted to have a pointer type as described in 6.7.7.4.

## 6.5.3.6 Compound literals

### Semantics

> [5]{.pnum} For a _compound literal_ associated with function prototype scope:
>
> - the type is determined as if in block scope and no object is created;
> - if it is a compound literal constant it is evaluated at translation time;
> - if it is not a compound literal constant, neither the compound literal as a whole nor any of the initializers are evaluated.
>
> Otherwise, a compound literal provides access to an unnamed object whose value, type, storage duration, initializer, and other properties are as if given by the definition syntax in the constraints.
>
> [6]{.pnum} [. . .]
>
> [7]{.pnum} If the storage-class specifiers are absent or contain `constexpr`, `static`, `register`, or `thread_local` the behavior is as if the object were declared and initialized in the corresponding scope with these storage-class specifiers; if another storage-class specifier is present, the behavior is undefined.
> If the storage-class specifier `constexpr` is present, the initializer is evaluated at translation time.
> Otherwise, if the storage duration is automatic, the initializer is evaluated at each evaluation of the compound literal; if the storage duration is static or thread the initializer is (as if) evaluated once prior to program startup.

## 6.5.4.3 Address and indirection operators

### Semantics

> [3]{.pnum} The unary `&` operator yields the address of its operand.
> If the operand has type "_type_", the result has type "pointer to _type_".
> If the operand is the result of a unary `*` operator, neither that operator nor the `&` operator is evaluated and the result is as if both were omitted, except that the constraints on the operators still apply and the result is not an lvalue.
> Similarly, if the operand is the result of a `[]` operator, neither the `&` operator nor the access to the value that is implied by the `[]` is evaluated and the result is as if the `&` operator were removed and the `[]` operator were changed to a `+` operator.
> Otherwise, the result is a pointer to the object or function designated by its operand.

## 6.5.4.5 The `sizeof`, `_Countof`, and `alignof` operators

### Semantics

Changes 6.5.4.5 paragraphs 2 and 5 as follows:

> [2]{.pnum} The `sizeof` operator yields the size (in bytes) of its operand, which can be an expression or the parenthesized name of a type.
> The size is determined from the type of the operand.
> The result is an integer.
> If the type of the operand does not have a known constant size, the operand is evaluated; otherwise, the operand is [not evaluated]{.rm} [an unevaluated operand]{.add} and the expression is an integer constant expression.
>
> [3]{.pnum} The `alignof` operator yields the alignment requirement of its operand type.
> The operand is [not evaluated]{.rm} [an unevaluted operand]{.add} and the expression is an integer constant expression.
> When applied to an array type [_T_]{.add}, the result is the alignment requirement of the element type[, and the array length expressions of _T_ is an unevaluated operand]{.add}.

::: draftnote
Generally, array length expressions are evaluated even if the type-name is an unevaluated operand. However, the status quo of GCC, Clang and SDCC is that array length expressions in this case are unevaluated operands, too ([Compiler Explorer](https://godbolt.org/z/oW7nEcn3x)).
:::

> [4]{.pnum} [. . .]
>
> [5]{.pnum} The `_Countof` operator yields the number of elements of its operand.
> The number of elements is determined from the type of the operand.
> The result is an integer.
> If the number of elements of the array type is variable, the operand is evaluated; otherwise, the operand is [not evaluated]{.rm} [an unevaluated operand]{.add} and the expression is an integer constant expression.

## 6.5.5 Cast operators

### Semantics

> [5]{.pnum} Array length expressions and typeof operators contained in a type name used with a cast operator are evaluated whenever the cast expression is evaluated.

## 6.5.7 Additive operators

### Semantics

> [9]{.pnum} When an expression that has integer type is added to or subtracted from a pointer, the result has the type of the pointer operand.
> If the pointer operand points to an element of an array object, and the array is large enough, the result points to an element offset from the original element such that the difference of the subscripts of the resulting and original array elements equals the integer expression.
> In other words, if the expression `P` points to the _i_^th^ element of an array object, the expressions `(P)+N` (equivalently, `N+(P)`) and `(P)-N` (where `N` has the value _n_) point to, respectively, the _(i + n)_^th^ and _(i − n)_^th^ elements of the array object, provided they exist.
> Moreover, if the expression `P` points to the last element of an array object, the expression `(P)+1` points one past the last element of the array object, and if the expression `Q` points one past the last element of an array object, the expression `(Q)-1` points to the last element of the array object.
> If the pointer operand is not null, and the pointer operand and result do not point to elements of the same array object or one past the last element of the array object, the behavior is undefined.
> If the pointer operand is a null pointer value and the integer operand is nonzero, the behavior is undefined.^89)^
> If the addition or subtraction produces an overflow, the behavior is undefined.
> If the pointer operand is null or the result points one past the last element of the array object, it shall not be used as the operand of a unary `*` operator that is evaluated.
>
> [footnote89]{.pnum} Thus, the expression `ptr + N` (where `ptr` is a null pointer value) is defined to result in a null pointer value when `N` is zero and has undefined behavior otherwise.

## 6.5.14 Logical AND operator

### Semantics

> [4]{.pnum} Unlike the bitwise binary `&` operator, the `&&` operator guarantees left-to-right evaluation; if the second operand is evaluated, there is a sequence point between the evaluations of the first and second operands.
> If the first operand compares equal to 0, the second operand is not evaluated.

## 6.5.15 Logical OR operator

### Semantics

> [4]{.pnum} Unlike the bitwise `|` operator, the `||` operator guarantees left-to-right evaluation; if the second operand is evaluated, there is a sequence point between the evaluations of the first and second operands. If the first operand compares unequal to 0, the second operand is not evaluated.

## 6.5.16 Conditional operator

### Constraints

Change 6.5.16 paragraph 5 as follows:

> [5]{.pnum} If one operand is a pointer to a variably modified type and the other operand is a null pointer constant or has type `nullptr_t`, the variably modified type shall not depend on array length expressions that would remain [unevaluated]{.rm} [not evaluated]{.add} when the corresponding operand is not evaluated.
> When recursively forming a composite type to determine the result type, no composite type shall be formed from an array of unknown length that is not part of a declaration for a function parameter and an array whose length expression remains [unevaluated]{.rm} [not evaluated]{.add} when the corresponding operand is not evaluated.

### Semantics

> [6]{.pnum} The first operand is evaluated; there is a sequence point between its evaluation and the evaluation of the second or third operand (whichever is evaluated).
> The second operand is evaluated only if the first compares unequal to 0; the third operand is evaluated only if the first compares equal to 0; the result is the value of the second or third operand (whichever is evaluated), converted to the type described subsequently in this subclause.^94)^
>
> [footnote94]{.pnum} A conditional expression does not yield an lvalue.
>
> [7]{.pnum} [. . .]
>
> [9]{.pnum} All array length expressions that are not an integer constant expression and which are part of the type of the operand that is not evaluated are treated as unspecified lengths in the determination of type compatibility and when forming the composite type according to 6.2.7.

## 6.5.17.3 Compound assignment

### Semantics

> [4]{.pnum} A _compound assignment_ of the form `E1 op= E2` is equivalent to the simple assignment expression `E1 = E1 op (E2)`, except that the lvalue `E1` is evaluated only once, and with respect to an indeterminately sequenced function call, the operation of a compound assignment is a single evaluation.
> If `E1` has an atomic type, compound assignment is a read-modify-write operation with `memory_order_seq_cst` memory order semantics.

## 6.5.18 Comma operator

### Semantics

> [2]{.pnum} The left operand of a comma operator is evaluated as a void expression; there is a sequence point between its evaluation and that of the right operand.
> Then the right operand is evaluated; the result has its type and value.^97)^
>
> [footnote97]{.pnum} A comma operator does not yield an lvalue.

## 6.6.1 Constant expressions

### Semantics

> [4]{.pnum} An expression that evaluates to a constant is required in several contexts.
> The most general form appears in initializers for objects whose value is determined at translation time or program startup, such as objects with static storage duration or with the `constexpr` specifier.
> Additionally, for some uses the property of an expression E being an integer constant expression or not changes the semantics of the program.
> In particular, it determines if an array declaration `T A[E]` denotes a VLA or not and thus if a seemingly benign expression `sizeof(A)` is determined at translation time or evaluated each time when it is met during the program execution.
>
> [5]{.pnum} Constant expressions do not contain assignment, increment, decrement, function-call, or comma operators, except when they are contained within a subexpression that is not evaluated.
> Additionally, such a constant expression is, or evaluates to, a null pointer constant (6.3.3.3) or one of the categories that are described in this clause:
>
> - a compound literal constant,
> - named constant,
> - an integer constant expression,
> - an arithmetic constant expression,
> - an address constant, or
> - an address constant for a complete object type plus or minus an integer constant expression.

Change 6.6.1 paragraph 6 as follows:

> [6]{.pnum} NOTE 2 [The operand of a `alignof` operator is not evaluated.]{.add} The operand of a `typeof` (6.7.3.6), `sizeof`, [or]{.add} `_Countof`[, or `alignof`]{.rm} operator is usually not evaluated (6.5.4.5).

::: draftnote
Unevaluated operands are not evaluated, so the first sentence in paragraph 5 applies to them without any changes.
:::

## 6.7.2 Storage-class specifiers

### Constraints

> [19]{.pnum} NOTE 3 The constraints for `constexpr` objects are intended to enforce checks for portability at translation time.
>
> ```c
>       constexpr unsigned int minusOne = -1; // constraint violation
>       constexpr unsigned int uint_max = -1U; // ok
>       constexpr double onethird = 1.0/3.0; // possible constraint violation
>       constexpr double onethirdtrunc = (double)(1.0/3.0); // ok
>       constexpr _Decimal32 small = DEC64_TRUE_MIN * 0; // constraint violation
> ```
> If a truncation of excess precision changes the value in the initializer of `onethird`, a constraint is violated and a diagnostic is required.
> In contrast to that, the explicit conversion in the initializer for `onethirdtrunc` ensures that the definition is valid.
> Similarly, the initializer of `small` has a quantum exponent that is larger than the largest possible quantum exponent for `_Decimal32`.
>
> [20]{.pnum} NOTE 4 Similarly, implementation-defined behavior related to the `char` type of the elements of the string literal "`\xFF`" can cause constraint violations at translation time [. . .]

## 6.7.3.6 Typeof specifiers

### Semantics

Change 6.7.3.6 paragraph 4 as follows:

> [4]{.pnum} The typeof specifier applies the typeof operators to an expression (6.5.1) or a type name.
> If the typeof operators are applied to an expression, they yield the type of their operand.^117)^
> Otherwise, they designate the same type as the type name with any nested typeof specifier evaluated.^118)^
> If the type of the operand is a variably modified type, the operand is evaluated; otherwise, the operand is [not evaluated]{.rm} [an unevaluated operand]{.add}.
>
> [footnote117]{.pnum} When applied to a parameter declared to have array or function type, the typeof operators yield the adjusted (pointer) type (see 6.9.2).
>
> [footnote118]{.pnum} If the typeof specifier argument is itself a typeof specifier, the operand will be evaluated before evaluating the current typeof operator. This happens recursively until a typeof specifier is no longer the operand.
>
> [5]{.pnum} [. . .]
>
> [10]{.pnum} EXAMPLE 5 Variable length arrays with typeof operators perform the operation at execution time rather than translation time.
>
> ```c
> #include <stddef.h>
> size_t vla_size (int n) {
>       typedef char vla_type[n + 3];
>       vla_type b; // variable length array
>       return sizeof(
>             typeof_unqual(b)
>       ); // execution-time sizeof, translation-time typeof operation
> }
> int main () {
>       return (int)vla_size(10); // vla_size returns 13
> }
> ```

## 6.7.6 Alignment specifier

> [3]{.pnum} The constant expression shall be an integer constant expression.
> It shall evaluate to a valid fundamental alignment, or to a valid extended alignment supported by the implementation for an object of the storage duration (if any) being declared, or to zero.

## 6.7.7.3 Array declarators

### Constraints

> [1]{.pnum} In addition to optional type qualifiers and the keyword `static`, the `[` and `]` can delimit an expression or `*`.
> If they delimit an expression, called the _array length expression_, the expression shall have an integer type.
> If the expression is a constant expression, it shall have a value greater than zero.
> The element type shall not be an incomplete or function type.
> The optional type qualifiers and the keyword static shall appear only in a declaration of a function parameter with an array type, and then only in the outermost array type derivation.

### Semantics

> [4]{.pnum} If the array length expression is not present, the array type is an incomplete type.
> If there is `*` instead of an array length expression, the array type is a variable length array type of unspecified array length, which can only be used as part of the nested sequence of declarators or abstract declarators for a parameter declaration or as part of such a sequence in a type name of a generic association, not including anything inside an array length expression in one of those declarators;^133)^ such arrays are nonetheless complete types.
> If the array length expression is an integer constant expression and the element type has a known constant size, the array type has a known constant size; otherwise, the array type is a variable length array type.^134)^

Change 6.7.7.3 paragraph 5 as follows and add a note after it:

> [5]{.pnum} If the array length expression is not an integer constant expression: if it occurs in a declaration at function prototype scope or in a type name of a generic association (as described above), it is treated as if it were replaced by `*`; otherwise, each time it is evaluated it shall have a value greater than zero.
> The size of each instance of a variable length array type does not change during its lifetime.
> [Where an array length expression is part of the operand of the typeof or `sizeof` operators and changing the value of the array length expression would not affect the result of the operator, it is unspecified whether or not the array length expression is evaluated.
> Where an array length expression is part of the operand with a `_Countof` operator and changing the value of the array length expression would not affect the result of the operator, the array length expression is not evaluated.
> Where an array length expression is part of the operand of an `alignof` operator, that expression is not evaluated.]{.rm}
>
> ::: add
> [5a]{.pnum} NOTE Array length expressions are evaluated even when the type-name is an unevaluated operand (6.5.1), except for operand of `alignof`.
> :::
>
> [footnote133]{.pnum} They cannot be used in function declarations that are definitions (see 6.7.7.4 and 6.9.2).
>
> [footnote134]{.pnum} Variable length arrays with automatic storage duration are a conditional feature that implementations are not required to support; see 6.10.10.4.

::: draftnote
Removal of the `sizeof` sentence: it is no longer needed because 5.2.2.4 already allows the behavior under the as-if rule.

Removal of the `_Countof` sentence: this repairs a defect introduced by N3369. There is no way to change an array length expression which is part of an operand of `_Countof` without also affecting the result of the operator. The array length expression must always be evaluated. Otherwise, how can `_Countof` return the array length?

The sentence about `alignof` is moved to 6.5.4.5.
:::

## 6.7.9 Type definitions

### Semantics

> [3]{.pnum} In a declaration whose storage-class specifier is typedef, each declarator defines an identifier to be a typedef name that denotes the type specified for the identifier in the way described in 6.7.7.
> Any array length expressions associated with variable length array declarators and typeof operators are evaluated each time the declaration of the typedef name is reached in the order of execution.
> A typedef declaration does not introduce a new type, only a synonym for the type so specified.
> That is, in the following declarations:
> ```c
>       typedef T type_ident;
>       type_ident D;
> ```
> `type_ident` is defined as a typedef name with the type specified by the declaration specifiers in `T` (known as _T_), and the identifier in `D` has the type _"derived-declarator-type-list T"_ where the _derived-declarator-type-list_ is specified by the declarators of `D`. A typedef name shares the same name space as other identifiers declared in ordinary declarators.
> If the identifier is redeclared in an enclosed block, the type of the inner declaration shall not be inferred (6.7.10).

## 6.8.1 Statements and blocks

### Semantics

> [3]{.pnum} A _block_ is either a primary block, a secondary block, or the block associated with a function definition; it allows a set of declarations and statements to be grouped into one syntactic unit.
> Whenever a block _B_ appears in the syntax production as part of the definition of an enclosing block _A_, scopes of identifiers and lifetimes of objects that are associated with _B_ do not extend to the parts of _A_ that are outside of _B_.
> The initializers of objects that have automatic storage duration, and any array length expressions and typeof operators in declarations of ordinary identifiers with block scope, are evaluated and the values are stored in the objects (the representation of objects without an initializer becomes indeterminate) each time the declaration is reached in the order of execution, as if it were a statement, and within each declaration in the order that declarators appear.

Change 6.8.1 paragraph 4 as follows:

> [4]{.pnum} A _full expression_ is an expression that is not part of another expression, nor part of a declarator or abstract declarator.
> There is also an implicit full expression in which the non-constant array length expressions for a variably modified type are evaluated; within that full expression, the evaluation of different array length expressions are unsequenced with respect to one another.
> There is a sequence point between the evaluation of a full expression and the evaluation of the next full expression to be evaluated.
> [A _subexpression_ is an expression that is not a full expression.]{.add}
>
> [5]{.pnum} NOTE Each of the following is a full expression:
>
> - a full declarator for a variably modified type,
> - an initializer that is not part of a compound literal,
> - the expression in an expression statement,
> - the controlling expression of a selection statement (`if` or `switch`),
> - the controlling expression of a `while` or `do` statement,
> - each of the (optional) expressions of a `for` statement,
> - the (optional) expression in a `return` statement.
>
> While a constant expression satisfies the definition of a full expression, evaluating it does not depend on nor produce any side effects, so the sequencing implications of being a full expression are not relevant to a constant expression.

Add a new paragraph with an example after paragraph 5:

> ::: add
> [5a]{.pnum} EXAMPLE
>
> ```c
>       constexpr int i = 12;
>       sizeof(int[i]);
> ```
>
> The `i` in `int[i]` is a subexpression of the `sizeof` expression, because `int[i]` is an abstract declarator, which means `i` is not a full expression. Therefore, `i` is evaluated, even though the operand of `sizeof` is an unevaluated operand (6.5.4.5) and is not evaluated (5.2.2.4).
> :::

## 6.8.4 Expression and null statements

### Semantics

> [2]{.pnum} The attribute specifier sequence appertains to the expression.
> The expression in an expression statement is evaluated as a void expression for its side effects.^156)^
>
> [footnote156]{.pnum} Such as assignments, and function calls which have side effects.

## 6.9.1 External definitions

Change 6.9.1 paragraphs 4 and 6 as follows:

### Constraints

> [4]{.pnum} There shall be no more than one external definition for each identifier declared with internal linkage in a translation unit.
> Moreover, if an identifier declared with internal linkage is used in an expression [E]{.add} there shall be exactly one external definition for the identifier in the translation unit, unless [it]{.rm} [E]{.add} is[:]{.rm} [an unevaluated operand.]{.add}
>
> - [part of the operand of a `sizeof` operator which is an integer constant expression;]{.rm}
> - [part of the operand of a `_Countof` operator which is an integer constant expression;]{.rm}
> - [part of the operand of an `alignof` operator;]{.rm}
> - [part of the controlling expression of a generic selection;]{.rm}
> - [part of the expression in a generic association that is not the result expression of its generic selection;]{.rm}
> - [or, part of the operand of any typeof operator whose result is not a variably modified type.]{.rm}

### Semantics

> [5]{.pnum} [. . .]
>
> [6]{.pnum} An _external definition_ is an external declaration that is also a definition of a function (other than an inline definition) or an object.
> If an identifier declared with external linkage is used in an expression [(other than as part of the operand of a typeof operator whose result is not a variably modified type, part of the controlling expression of a generic selection, part of the expression in a generic association that is not the result expression of its generic selection, or part of a sizeof, _Countof, or alignof operator that is an integer constant expression)]{.rm} [that is not an unevaluated operand]{.add}, somewhere in the entire program there shall be exactly one external definition for the identifier; otherwise, there shall be no more than one.^167)^
>
> [footnote167]{.pnum} If an identifier declared with external linkage is not used in an expression, there need be no external definition for it.

## 6.10.4.1 #embed preprocessing directive

### Semantics

> [11]{.pnum} Either form of the #embed directive specified previously behaves as specified later in this subclause.
> The values of the integer constant expressions in the expanded sequence are determined by an implementation-defined mapping of the resource’s data.
> Each integer constant expression’s value is in the range from `0` to (2 ^_embed&nbsp;element&nbsp;width_^ ) − 1, inclusive.^177)^
> If:
>
> - the list of integer constant expressions is used to initialize an array of a type compatible with `unsigned char`, or compatible with `char` if `char` cannot hold negative values; and,
> - he embed element width is equal to `CHAR_BIT` (5.3.5.3.2),
>
> then the contents of the initialized elements of the array are as-if the resource’s binary data is `fread` (7.24.8.1) into the array at translation time.
>
> [footnote177]{.pnum} For example, an embed element width of 8 will yield a range of values from 0 to 255, inclusive.

### Recommended practice

> [16]{.pnum} Implementations should take into account translation-time bit and byte orders as well as execution-time bit and byte orders to more appropriately represent the resource’s binary data from the directive.
> This maximizes the chance that, if the resource referenced at translation time through the `#embed` directive is the same one accessed through execution-time means, the data that is e.g. `fread` or similar into contiguous storage will compare bit-for-bit equal to an array of character type initialized from an `#embed` directive’s expanded contents.

## 7.16.2.5 The `va_start` macro

### Description

> [4]{.pnum} Only the first argument passed to `va_start` is evaluated.
> If any additional arguments expand to include unbalanced parentheses, or a preprocessing token that does not convert to a token, the behavior is undefined.
>
> [5]{.pnum} NOTE The macro allows additional arguments to be passed for `va_start` for compatibility with older versions of the library only.

### Returns

> [6]{.pnum} [. . .]

### Recommended practice

Change 7.16.2.5 paragraph 7 as follows:

> [7]{.pnum} Additional arguments beyond the first given to the `va_start` macro may be expanded and used in unspecified contexts where they are [unevaluated operands]{.rm} [not evaluated]{.add}.
> For example, an implementation diagnoses potentially erroneous input for an invocation of `va_start` such as:
>
> ```c
>       #include <stdarg.h>
>       void miaou (...) {
>             va_list vl;
>             va_start(vl, 1, 3.0, "12", xd); // diagnostic encouraged
>             /* ... */
>             va_end(vl);
>       }
> ```
>
> Simultaneously, `va_start` usage consistent with older revisions of this document should not produce a diagnostic:
>
> ```c
>       #include <stdarg.h>
>       void neigh (int last_arg, ...) {
>             va_list vl;
>             va_start(vl, last_arg); // no diagnostic
>             /* ... */
>             va_end(vl);
>       }
> ```