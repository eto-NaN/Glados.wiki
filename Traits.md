# Traits in Kong

## What are Traits?

Traits are a way to define shared behavior that different types can implement. Think of them as a contract or interface - they specify **what** methods a type should have, without defining **how** those methods work.


## Basic Syntax

### Defining a Trait

To define a trait, use the `Trait` keyword followed by the trait name and a list of method signatures:

```kong
Trait TraitName {
    method_name(parameter_types) -> ReturnType;
    another_method(params) -> ReturnType;
}
```

**Important**: Method signatures in traits only declare the method name, parameters, and return type. They don't include the implementation (no function body with `{}`).

### Example: Simple Trait

```kong
Trait Printable {
    print() -> String;
}
```

This defines a trait called `Printable` that requires one method: `print()`, which takes no parameters and returns a `String`.

## Implementing a Trait

Once you've defined a trait, you need to **implement** it for specific types. This means providing the actual code for each method.

### Implementation Syntax

```kong
Impl TraitName TypeName {
    method_name(self, parameters) -> ReturnType {
        // Method implementation
    }
}
```

**Key points**:
- Use the `Impl` keyword
- Specify which trait you're implementing and for which type
- Each method must include `self` as the first parameter (representing the instance)
- Provide the complete implementation with a function body

### Example: Implementing Printable for a Struct

```kong
Strukt Point {
    Int x;
    Int y;
}

Impl Printable Point {
    print(self) -> String {
        Return "Point";
    }
}
```

Now any `Point` can use the `print()` method!

## Using the `Self` Type

When defining traits, you can use the special `Self` keyword to refer to "whatever type implements this trait."

### Example: Comparable Trait

```kong
Trait Comparable {
    compare(Self) -> Int;
}
```

Here, `compare` takes a parameter of type `Self`, meaning:
- If `Point` implements `Comparable`, the method signature becomes `compare(Point) -> Int`
- If `Circle` implements `Comparable`, it becomes `compare(Circle) -> Int`

This ensures you're comparing objects of the same type!

### Implementation with Self

```kong
Impl Comparable Point {
    compare(self, Point other) -> Int {
        Int dist1 = (self{x} * self{x}) + (self{y} * self{y});
        Int dist2 = (other{x} * other{x}) + (other{y} * other{y});
        
        If (dist1 `>` dist2) {
            Return 1;    // self is farther from origin
        } Else {
            If (dist1 `<` dist2) {
                Return -1;  // other is farther from origin
            } Else {
                Return 0;   // equal distance
            }
        }
    }
}
```

Notice how `Self` in the trait became `Point` in the implementation.

## Calling Trait Methods

Once a type implements a trait, you can call the trait methods using **dot notation**:

```kong
Point p = {x=5, y=10};
String result = p.print();  // Calls the print() method
```

You can also pass objects to functions that use their trait methods:

```kong
Funk describe_point(Point p) -> String {
    Return p.print();
}
```

## Multiple Method Traits

A trait can define multiple methods:

```kong
Trait Arithmetic {
    add(Self) -> Self;
    multiply(Int) -> Self;
}
```

When implementing, you must provide **all** methods:

```kong
Impl Arithmetic Point {
    add(self, Point other) -> Point {
        Point result = {x = self{x} + other{x}, y = self{y} + other{y}};
        Return result;
    }
    
    multiply(self, Int factor) -> Point {
        Point result = {x = self{x} * factor, y = self{y} * factor};
        Return result;
    }
}
```

If you forget to implement any method, the compiler will give you an error!

## Built-in Traits

Kong doesn't currently have built-in traits, but common patterns include:

### Common Trait Patterns

1. **Printable**: For types that can be converted to strings
   ```kong
   Trait Printable {
       print() -> String;
   }
   ```

2. **Comparable**: For types that can be compared
   ```kong
   Trait Comparable {
       compare(Self) -> Int;
   }
   ```

3. **Arithmetic**: For types that support mathematical operations
   ```kong
   Trait Arithmetic {
       add(Self) -> Self;
       multiply(Int) -> Self;
   }
   ```

## Complete Example

Here's a complete example showing everything together:

```kong
// Define a struct
Strukt Point {
    Int x;
    Int y;
}

// Define traits
Trait Printable {
    print() -> String;
}

Trait Arithmetic {
    add(Self) -> Self;
    multiply(Int) -> Self;
}

// Implement Printable for Point
Impl Printable Point {
    print(self) -> String {
        Return "Point";
    }
}

// Implement Arithmetic for Point
Impl Arithmetic Point {
    add(self, Point other) -> Point {
        Point result = {x = self{x} + other{x}, y = self{y} + other{y}};
        Return result;
    }
    
    multiply(self, Int factor) -> Point {
        Point result = {x = self{x} * factor, y = self{y} * factor};
        Return result;
    }
}

// Use the traits
Funk main() -> Int {
    Point p1 = {x=3, y=4};
    Point p2 = {x=5, y=6};
    
    // Use Arithmetic trait
    Point sum = p1.add(p2);       // sum = {x=8, y=10}
    Point scaled = p1.multiply(2); // scaled = {x=6, y=8}
    
    // Use Printable trait
    String name = p1.print();      // name = "Point"
    
    Return 0;
}
```

## How to Implement Your Own Trait

Follow these steps to create and use a trait:

### Step 1: Define the Trait

Think about what behavior you want to share, then write the method signatures:

```kong
Trait MyTrait {
    method1(Type param) -> ReturnType;
    method2() -> ReturnType;
}
```

### Step 2: Create a Type

Define a struct (or use an existing type):

```kong
Strukt MyType {
    Int field1;
    String field2;
}
```

### Step 3: Implement the Trait

Provide the implementation for each method:

```kong
Impl MyTrait MyType {
    method1(self, Type param) -> ReturnType {
        // Your implementation here
        // You can access self{field1} and self{field2}
    }
    
    method2(self) -> ReturnType {
        // Your implementation here
    }
}
```

### Step 4: Use It!

```kong
MyType obj = {field1 = 42, field2 = "hello"};
obj.method1(someParam);
obj.method2();
```

## Common Mistakes and Tips

### ❌ Common Mistake #1: Forgetting `self`

```kong
// WRONG - missing self parameter
Impl Printable Point {
    print() -> String {  // ❌ Error!
        Return "Point";
    }
}

// CORRECT
Impl Printable Point {
    print(self) -> String {  // ✅ 
        Return "Point";
    }
}
```

### ❌ Common Mistake #2: Wrong Parameter Type with `Self`

```kong
Trait Comparable {
    compare(Self) -> Int;
}

// WRONG - using generic type instead of concrete type
Impl Comparable Point {
    compare(self, Self other) -> Int {  // ❌ Error!
        // ...
    }
}

// CORRECT - Self becomes Point in implementation
Impl Comparable Point {
    compare(self, Point other) -> Int {  // ✅
        // ...
    }
}
```

### ❌ Common Mistake #3: Missing Methods

```kong
Trait Arithmetic {
    add(Self) -> Self;
    multiply(Int) -> Self;
}

// WRONG - only implements one method
Impl Arithmetic Point {
    add(self, Point other) -> Point {  // ❌ Error: missing multiply!
        // ...
    }
}

// CORRECT - implements all methods
Impl Arithmetic Point {
    add(self, Point other) -> Point {
        // ...
    }
    multiply(self, Int factor) -> Point {
        // ...
    }
}
```

### ✅ Tip: Access Fields with `self{field}`

When implementing trait methods, use `self{fieldname}` to access struct fields:

```kong
Impl Arithmetic Point {
    add(self, Point other) -> Point {
        // Access fields using self{x} and other{x}
        Point result = {x = self{x} + other{x}, y = self{y} + other{y}};
        Return result;
    }
}
```

## Summary

- **Traits** define shared behavior (like contracts or interfaces)
- **Define** traits with `Trait Name { methods; }`
- **Implement** traits with `Impl TraitName TypeName { method bodies }`
- Use **`Self`** in trait definitions to refer to the implementing type
- Always include **`self`** as the first parameter in implementations
- Call trait methods using **dot notation**: `object.method()`
- You must implement **all methods** declared in a trait

Traits make your code more organized, flexible, and reusable. Start simple, and as you get comfortable, you can create more complex trait hierarchies!
