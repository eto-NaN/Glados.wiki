# 🧠 Kong Abstract Syntax Tree (AST)

This document describes the **AST (Abstract Syntax Tree)** data structures used internally by the Kong compiler.  
The AST represents parsed source code in a structured, type-rich format, before semantic analysis and bytecode generation.

---

## 🧩 Overview

Every AST node is wrapped with a **line count** for debugging and error reporting:
```haskell
type Wrapper a = (LineCount, a)
```

---

## 🔢 Basic Aliases

| Alias | Definition | Description |
|--------|-------------|-------------|
| `AstInt` | `Int` | Integer literal |
| `AstSymbol` | `String` | Symbol or identifier name |
| `AstBool` | `Bool` | Boolean literal |
| `AstChar` | `Char` | Character literal |
| `AstFloat` | `Double` | Floating-point literal |

---

## 🧮 Type System

### `Type`
Represents any Kong type, wrapped with a `LineCount` for positional context.

```haskell
type Type = Wrapper TypeRaw
```

### `TypeRaw`
Defines all supported types and modifiers.

| Constructor | Example | Description |
|--------------|----------|-------------|
| `TInt` | `Int` | Integer type |
| `TBool` | `Bool` | Boolean type |
| `TChar` | `Khar` | Character type |
| `TString` | `String` | String type (alias for `Khar<>`) |
| `TFloat` | `Float` | Floating point type |
| `TKonst Type` | `Konst Int` | Constant modifier (immutable) |
| `TStrong Type` | `Strong Int` | Long modifier |
| `TKong Type` | `Kong Int` | Unsigned modifier |
| `TStruct String` | `Strukt Person` | Struct type (by name) |
| `TTrait String` | `Trait Printable` | Trait type (by name) |
| `TArray Type AExpression` | `Int[3]` | Array type with fixed size |
| `TVector Type AExpression` | `Int<i>` | Vector type with dynamic/variable size |
| `TTuple [Type]` | `|Int, Float|` | Tuple type |
| `TCustom String` | `Type MyAlias = Int` | Type alias |
| `TFunc [Type] Type` | `(Int, Int) -> Int` | Function type |
| `TRef Type` | `&Int` | Reference type |

---

## 🔢 Numeric Literals

### `AstNumber`
Represents numeric and primitive literal values.

| Constructor | Example | Description |
|--------------|----------|-------------|
| `AInteger AstInt` | `42` | Integer literal |
| `ABool AstBool` | `True` / `False` | Boolean literal |
| `AChar AstChar` | `'a'` | Character literal |
| `AFloat AstFloat` | `3.14` | Floating-point literal |

---

## 💾 Values

### `AstValue`
A wrapped `AstValueRaw`, representing literal and compound values.

### `AstValueRaw`
| Constructor | Example | Description |
|--------------|----------|-------------|
| `ANumber AstNumber` | `42`, `True`, `'a'` | Numeric or primitive value |
| `AString String` | `"Hello"` | String literal |
| `ATuple [AExpression]` | `|1, 2|` | Tuple literal |
| `AArray [AExpression]` | `[1, 2, 3]` | Array literal |
| `AVector [AExpression]` | `<1, 2, 3>` | Vector literal |
| `AStruct [(String, AExpression)]` | `{ age: 20, name: "Bob" }` | Struct literal |
| `AVarCall String` | `x` | Variable reference |
| `ALambda [Ast] Type [Ast]` | `Funk(x: Int): Int { Return x + 1; }` | Inline function (lambda) |

---

## 🔍 Access Expressions

### `AstAccess`
Represents all ways to access fields, elements, or tuples.

### `AstAccessRaw`

| Constructor | Example | Description |
|--------------|----------|-------------|
| `AArrayAccess` | `arr[2]` | Access element at index in array |
| `AVectorAccess` | `vec<idx>` | Access element in a vector |
| `ATupleAccess` | `tuple|0|` | Access element in a tuple by position |
| `AStructAccess` | `person.name` | Access field(s) of a struct |

Each access stores the **base expression** and **access target(s)** (index or field names).

---

## ⚙️ Expressions

### `AExpression`
A wrapped `AExpressionRaw`, representing any evaluated expression.

### `AExpressionRaw`

| Constructor | Example | Description |
|--------------|----------|-------------|
| `AValue AstValue` | `42`, `"abc"` | Literal or variable value |
| `AAccess AstAccess` | `x[1]`, `obj.field` | Access expression |
| `AAttribution` | `x = 5` | Variable assignment |
| `ACall` | `add(1, 2)` | Function call |
| `AMethodCall` | `person.greet("Hi")` | Method call on an object |
| `ACast Type AExpression` | `Kast(Float, x)` | Type cast expression |

---

## 🏗️ AST Nodes

### `Ast`
The top-level wrapper for any Kong statement or declaration.

### `AstRaw`
Represents all constructs in the Kong language grammar.

#### Declarations & Definitions

| Constructor | Example | Description |
|--------------|----------|-------------|
| `AExpress AExpression` | `x = 1 + 2;` | Expression statement |
| `AStruktDef { struktName, struktFields }` | `Strukt Person { Int age; String name; }` | Structure definition |
| `ATraitDef { traitName, traitMethods }` | `Trait Printable { print(Self): Void; }` | Trait interface definition |
| `ATraitImpl { implTrait, traitType, implMethods }` | `Impl Printable for Person { Funk print(Self s): Void { ... } }` | Trait implementation |
| `ATypeAlias { aliasName, aliasType }` | `Type Age = Int;` | Type alias declaration |
| `AVarDecl { varType, varName, varValue }` | `Int x = 5;` | Variable declaration (with optional initializer) |
| `AInclude { includeFrom, includeItems }` | `Inklude("math", ["sqrt", "pow"]);` | Module import statement |

#### Control Flow

| Constructor | Example | Description |
|--------------|----------|-------------|
| `AIf { ifCond, ifThen, ifElse }` | `If (x > 0) { ... } Else { ... }` | Conditional branch |
| `AReturn { returnValue }` | `Return x + 1;` | Return statement |
| `ABlock [Ast]` | `{ ... }` | Block of statements |
| `ALoop { loopInit, loopCond, loopIncr, loopBody }` | `For (i = 0; i < 5; i++) { ... }` | Classic for-loop |
| `AForIn { forInVar, forInIter, forInBody }` | `For (x In array) { ... }` | Foreach-style loop |

---

## 🧩 Summary

The **Kong AST** is a rich, typed, and structured representation of parsed source code, designed for:

- Semantic analysis (type checking, symbol resolution)
- Code generation (bytecode emission)
- Language features such as traits, structs, lambdas, and custom types

Each node preserves **source line information** via the `Wrapper` type to enable meaningful compiler diagnostics.

---
