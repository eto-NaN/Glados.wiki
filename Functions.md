To run your Kong program, you first need a main function.

In Kong, functions are designed like this: Funk name(params) -> returnType {body}

The main function is prototyped like this:

```python
Funk main() -> Int {
  print("Hello World");
  Return 0;
} // -> Helllo World
```

You can assign return values of functions to the variables you create:

```python
Funk add(Int: a, Int: b) -> Int {
  Return a + b;
}

Funk main() -> Int {
  Int a = 6;
  Int b = 7;
  Int sum = add(a, b);
  
  print(sum);
}
// -> 13
```