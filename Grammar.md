# Kong Language - Formal Grammar Specification (BNF)

## Introduction

This document provides a formal description of the Kong programming language grammar using Backus-Naur Form (BNF) notation. Kong is a statically-typed, imperative programming language with support for functions, structures, traits, and various data types.

## Notation Conventions

- `<non-terminal>` : Non-terminal symbols (grammar rules)
- `"terminal"` : Terminal symbols (literal keywords and operators)
- `|` : Alternative (or)
- `[ ]` : Optional (zero or one occurrence)
- `{ }` : Repetition (zero or more occurrences)
- `( )` : Grouping
- `::=` : Definition (is defined as)

## Lexical Elements

### Comments

```bnf
<comment> ::= <line-comment> | <block-comment>
<line-comment> ::= "//" <any-char-except-newline>* <newline>
<block-comment> ::= "/*" <any-char>* "*/"
```

### Identifiers

```bnf
<identifier> ::= <letter> { <letter> | <digit> | "_" }
<letter> ::= "a" | "b" | ... | "z" | "A" | "B" | ... | "Z"
<digit> ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

### Literals

```bnf
<integer-literal> ::= [ "-" ] <digit> { <digit> }
<float-literal> ::= [ "-" ] <digit> { <digit> } "." <digit> { <digit> }
<boolean-literal> ::= "True" | "False"
<character-literal> ::= "'" <any-char> "'"
<string-literal> ::= '"' { <any-char-except-quote> } '"'
```

### Keywords

```bnf
<keyword> ::= "Funk" | "Strukt" | "Type" | "Trait" | "Impl" | "Inklude"
           | "If" | "Else" | "While" | "For" | "In" | "Return"
           | "Konst" | "Int" | "Float" | "Bool" | "Khar" | "String"
           | "Kong" | "Strong" | "True" | "False" | "self" | "Self"
           | "Kast"
```

### Operators

```bnf
<infix-operator> ::= "+" | "-" | "*" | "/" | "%" | "^" 
                  | "==" | "!=" | "<" | ">" | "<=" | ">=" 
                  | "&&" | "||" | "!" | "&" | "?"
<assignment-operator> ::= "=" | "+=" | "-=" | "*=" | "/=" | "^=" | "%="
<increment-operator> ::= "++"
```

## Program Structure

```bnf
<program> ::= { <top-level-declaration> }

<top-level-declaration> ::= <function-definition>
                         | <struct-definition>
                         | <trait-definition>
                         | <trait-implementation>
                         | <type-alias>
                         | <include-declaration>
                         | <variable-declaration> ";"
```

## Type System

```bnf
<type> ::= <base-type> [ "Konst" ]
        | <reference-type>
        | <array-type>
        | <vector-type>
        | <tuple-type>
        | <function-type>
        | <custom-type>

<base-type> ::= "Int"
             | "Float"
             | "Bool"
             | "Khar"
             | "String"
             | "Kong" <type>          (* unsigned *)
             | "Strong" <type>        (* long *)
             | <identifier>           (* custom type *)

<reference-type> ::= <type> "&"

<array-type> ::= <type> "[" <expression> "]"

<vector-type> ::= <type> "<" <expression> ">"

<tuple-type> ::= "|" <type> { "," <type> } "|"

<function-type> ::= "(" "(" { <type> } ")" "->" <type> ")"

<custom-type> ::= <identifier>
```

## Declarations

### Variable Declaration

```bnf
<variable-declaration> ::= <type> <identifier> [ "=" <expression> ]
```

### Function Definition

```bnf
<function-definition> ::= "Funk" <identifier> "(" <parameter-list> ")" "->" <type> <block>

<parameter-list> ::= [ <parameter> { "," <parameter> } ]

<parameter> ::= <type> <identifier> [ "=" <expression> ]
```

### Struct Definition

```bnf
<struct-definition> ::= "Strukt" <identifier> "{" { <struct-field> } "}"

<struct-field> ::= <type> <identifier> ";"
```

### Trait Definition

```bnf
<trait-definition> ::= "Trait" <identifier> "{" { <trait-method-signature> } "}"

<trait-method-signature> ::= <identifier> "(" { <type> } ")" "->" <type> ";"
```

### Trait Implementation

```bnf
<trait-implementation> ::= "Impl" <identifier> <type> "{" { <method-definition> } "}"

<method-definition> ::= <identifier> "(" [ "&" ] "self" [ "," <parameter-list> ] ")" "->" <type> <block>
```

### Type Alias

```bnf
<type-alias> ::= "Type" <identifier> "=" <type> ";"
```

### Include Declaration

```bnf
<include-declaration> ::= "Inklude" <string-literal> [ "(" <identifier-list> ")" ]

<identifier-list> ::= <identifier> { "," <identifier> }
```

## Statements

```bnf
<statement> ::= <variable-declaration> ";"
             | <expression-statement>
             | <if-statement>
             | <while-statement>
             | <for-statement>
             | <for-in-statement>
             | <return-statement>
             | <block>

<expression-statement> ::= <expression> ";"

<block> ::= "{" { <statement> } "}"
```

### Control Flow Statements

```bnf
<if-statement> ::= "If" "(" <expression> ")" <block> [ "Else" ( <block> | <if-statement> ) ]

<while-statement> ::= "While" "(" <expression> ")" <block>

<for-statement> ::= "For" "(" [ <variable-declaration> | <expression> ] ";" 
                               <expression> ";" 
                               [ <expression> ] ")" <block>

<for-in-statement> ::= "For" <identifier> "In" <expression> <block>

<return-statement> ::= "Return" <expression> ";"
```

## Expressions

```bnf
<expression> ::= <assignment-expression>
              | <infix-expression>
              | <prefix-expression>
              | <postfix-expression>
              | <primary-expression>

<assignment-expression> ::= <primary-expression> <assignment-operator> <expression>
                         | <primary-expression> "+="  <expression>
                         | <primary-expression> "-="  <expression>
                         | <primary-expression> "*="  <expression>
                         | <primary-expression> "/="  <expression>
                         | <primary-expression> "^="  <expression>
                         | <primary-expression> "%="  <expression>

<infix-expression> ::= <expression> "`" <identifier> "`" <expression>
                    | <expression> <infix-operator> <expression>
                    | <infix-operator> <expression>    (* prefix usage *)

<prefix-expression> ::= "++" <primary-expression>
                     | <infix-operator> <expression>

<postfix-expression> ::= <primary-expression> "++"

<primary-expression> ::= <literal>
                      | <identifier>
                      | <function-call>
                      | <method-call>
                      | <array-access>
                      | <vector-access>
                      | <tuple-access>
                      | <struct-access>
                      | <struct-literal>
                      | <array-literal>
                      | <vector-literal>
                      | <tuple-literal>
                      | <lambda-expression>
                      | <cast-expression>
                      | "(" <expression> ")"
```

### Function and Method Calls

```bnf
<function-call> ::= <expression> "(" <argument-list> ")"

<method-call> ::= <expression> "." <identifier> "(" <argument-list> ")"

<argument-list> ::= [ <expression> { "," <expression> } ]
```

### Access Expressions

```bnf
<array-access> ::= <expression> "[" <expression> "]"

<vector-access> ::= <expression> "<" <expression> ">"

<tuple-access> ::= <expression> "|" <expression> "|"

<struct-access> ::= <expression> "{" <identifier> { "," <identifier> } "}"
```

### Literal Expressions

```bnf
<literal> ::= <integer-literal>
           | <float-literal>
           | <boolean-literal>
           | <character-literal>
           | <string-literal>

<struct-literal> ::= "{" <field-initializer-list> "}"

<field-initializer-list> ::= [ <field-initializer> { "," <field-initializer> } ]

<field-initializer> ::= <identifier> "=" <expression>

<array-literal> ::= "[" <expression-list> "]"

<vector-literal> ::= "<" <expression-list> ">"

<tuple-literal> ::= "|" <expression-list> "|"

<expression-list> ::= [ <expression> { "," <expression> } ]
```

### Lambda Expression

```bnf
<lambda-expression> ::= "(" <parameter-list> ")" "->" <type> <block>
```

### Cast Expression

```bnf
<cast-expression> ::= "Kast" "(" <type> "," <expression> ")"
```

## Operator Precedence (Highest to Lowest)

1. **Primary expressions**: literals, identifiers, parenthesized expressions, access operations
2. **Postfix operators**: `++`, function calls `()`, method calls `.method()`, array/vector/tuple access
3. **Prefix operators**: `++`, unary `-`, unary `+`, `!`
4. **Multiplicative**: `*`, `/`, `%`
5. **Additive**: `+`, `-`
6. **Relational**: `<`, `>`, `<=`, `>=`
7. **Equality**: `==`, `!=`
8. **Logical AND**: `&&`
9. **Logical OR**: `||`
10. **Infix functions**: `` `func` ``
11. **Assignment**: `=`, `+=`, `-=`, `*=`, `/=`, `^=`, `%=`

## Semantic Rules

### Type Modifiers

- **Konst**: Declares a constant type that cannot be modified after initialization
- **Kong**: Unsigned modifier for numeric types
- **Strong**: Long modifier for extended precision numeric types
- **Reference (`&`)**: Pass-by-reference for function parameters

### Special Identifiers

- **self**: Refers to the current instance in trait method implementations
- **Self**: Refers to the implementing type in trait definitions

### String Representation

Strings in Kong are represented as vectors of characters:
```
String = Khar<dynamic_size>
```

### Method Resolution

Methods defined in trait implementations are accessible via dot notation:
```
object.method_name(args)
```

Internally, trait methods are stored with mangled names:
```
TypeName$method_name
```

## Example Programs

### Example 1: Simple Function

```kong
Funk factorial(Int n) -> Int {
    If (n `==` 0) {
        Return 1;
    }
    Return n * factorial(n - 1);
}
```

### Example 2: Struct with Trait

```kong
Strukt Point {
    Int x;
    Int y;
}

Trait Printable {
    print() -> String;
}

Impl Printable Point {
    print(self) -> String {
        Return "Point";
    }
}
```

### Example 3: Generic Types

```kong
Funk sum_vector(Int<3> vec) -> Int {
    Return vec<0> + vec<1> + vec<2>;
}
```

### Example 4: References

```kong
Funk swap(Int &a, Int &b) -> Int {
    Int temp = a;
    a = b;
    b = temp;
    Return 0;
}
```

## Notes

1. **Whitespace**: Whitespace (spaces, tabs, newlines) is generally insignificant except for separating tokens and in string literals.

2. **Semicolons**: Required to terminate:
   - Variable declarations
   - Expression statements
   - Type aliases
   - Struct field declarations
   - Trait method signatures

3. **Case Sensitivity**: Kong is case-sensitive. Keywords use specific capitalization (e.g., `Funk`, `If`, `While`).

4. **Type Inference**: Variable types must be explicitly declared; Kong does not support type inference.

5. **Compile-time Sizes**: Array and vector sizes must be known at compile time or use expressions evaluable at compile time.

6. **String Handling**: Strings are treated as character vectors and support standard vector operations.

## Reserved Words

The following identifiers are reserved and cannot be used as variable or function names:

```
Funk, Strukt, Type, Trait, Impl, Inklude, If, Else, While, For, In, Return,
Konst, Int, Float, Bool, Khar, String, Kong, Strong, True, False, self, Self, Kast
```

## Grammar Summary

This grammar defines Kong as an imperative, statically-typed language with:
- First-class functions and lambda expressions
- Algebraic data types (structs, tuples)
- Trait-based polymorphism
- Compile-time type checking
- Reference and value semantics
- Comprehensive collection types (arrays, vectors)

The language emphasizes explicit type declarations and structured control flow while providing modern features like trait implementations and method syntax.
