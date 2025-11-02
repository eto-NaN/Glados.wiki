# References in Kong

Kong supports pass-by-reference for function parameters, allowing functions to directly modify the original variables. Any changes made to a referenced parameter within the function body affect the variable outside the function's scope.

Parameters can be passed as references using the '&' keyword in the function.

Here's an exemple:

```python
Funk swap(Int &a, Int &b) -> Int {
    Int temp = a;

    a = b;
    b = temp;
    Return 0;
}

Funk main() -> Int {
    Int a = 6;
    Int b = 7;

    print(a, b); 
    swap(a, b);
    print(a, b);
    Return 0;
}
```

Result:

```bash
(6, 7)
(7, 6)
```

## References in vectors, arrays, tuples and strukts.

