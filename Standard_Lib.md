# Kong Standard Library (LibKong)

The Kong Standard Library (LibKong) is a collection of ready-to-use functions that allow you to perform common operations without having to reimplement them yourself.

## 📚 Table of Contents

- [How to Use the Library](#how-to-use-the-library)
- [Math Module](#math-module)
- [Khar Module](#khar-module)
- [Utility Functions](#utility-functions)

## How to Use the Library

To use a function from the standard library, you must include it in your Kong file with the `Inklude` directive:

```kong
Inklude module_name (function_name)
```

**Example:**
```kong
Inklude Math/abs (abs)
Inklude Khar/isDigit (isDigit)

Funk main() -> Int {
    Int number = abs(-42);
    print(number);  // Output: 42
    Return 0;
}
```

## Math Module

The Math module contains all common mathematical functions. All functions in this module are accessible in the `Math/` folder.

### Integer Functions (Int)

#### `abs(Int a) -> Int`
Returns the absolute value of an integer.

**Example:**
```kong
Inklude Math/abs (abs)

Int result = abs(-10);  // result = 10
```

---

#### `max(Int a, Int b) -> Int`
Returns the larger of two numbers.

**Example:**
```kong
Inklude Math/max (max)

Int largest = max(5, 12);  // largest = 12
```

---

#### `min(Int a, Int b) -> Int`
Returns the smaller of two numbers.

**Example:**
```kong
Inklude Math/min (min)

Int smallest = min(5, 12);  // smallest = 5
```

---

#### `mod(Int a, Int b) -> Int`
Returns the remainder of the division of `a` by `b` (modulo operation).

**Example:**
```kong
Inklude Math/mod (mod)

Int remainder = mod(17, 5);  // remainder = 2
```

---

#### `pow(Int a, Int b) -> Int`
Calculates `a` to the power of `b` (a^b) for integers.

**Example:**
```kong
Inklude Math/pow (pow)

Int result = pow(2, 3);  // result = 8 (2^3)
```

---

### Floating Point Functions (Float)

#### `fabs(Float a) -> Float`
Returns the absolute value of a floating point number.

**Example:**
```kong
Inklude Math/fabs (fabs)

Float result = fabs(-3.14);  // result = 3.14
```

---

#### `fmax(Float a, Float b) -> Float`
Returns the larger of two floating point numbers.

**Example:**
```kong
Inklude Math/fmax (fmax)

Float largest = fmax(3.14, 2.71);  // largest = 3.14
```

---

#### `fmin(Float a, Float b) -> Float`
Returns the smaller of two floating point numbers.

**Example:**
```kong
Inklude Math/fmin (fmin)

Float smallest = fmin(3.14, 2.71);  // smallest = 2.71
```

---

#### `fmod(Float a, Float b) -> Float`
Returns the remainder of the division of `a` by `b` for floating point numbers.

**Example:**
```kong
Inklude Math/fmod (fmod)

Float remainder = fmod(5.5, 2.0);  // remainder = 1.5
```

---

#### `powf(Float a, Float b) -> Float`
Calculates `a` to the power of `b` for floating point numbers.

**Example:**
```kong
Inklude Math/powf (powf)

Float result = powf(2.0, 3.0);  // result = 8.0
```

---

#### `sqrt(Float a) -> Float`
Returns the square root of a number.

**Example:**
```kong
Inklude Math/sqrt (sqrt)

Float root = sqrt(16.0);  // root = 4.0
```

---

### Rounding Functions

#### `ceil(Float a) -> Float`
Rounds a number up (towards positive infinity).

**Example:**
```kong
Inklude Math/ceil (ceil)

Float result = ceil(3.2);  // result = 4.0
```

---

#### `floor(Float a) -> Float`
Rounds a number down (towards negative infinity).

**Example:**
```kong
Inklude Math/floor (floor)

Float result = floor(3.8);  // result = 3.0
```

---

#### `round(Float a) -> Float`
Rounds a number to the nearest integer.

**Example:**
```kong
Inklude Math/round (round)

Float result = round(3.5);  // result = 4.0
```

---

### Exponential and Logarithmic Functions

#### `exp(Float a) -> Float`
Returns e^a (exponential of `a`).

**Example:**
```kong
Inklude Math/exp (exp)

Float result = exp(1.0);  // result ≈ 2.718
```

---

#### `log(Float a) -> Float`
Returns the natural logarithm (base e) of `a`.

**Example:**
```kong
Inklude Math/log (log)

Float result = log(2.718);  // result ≈ 1.0
```

---

## Khar Module

The Khar (Character) module contains functions to manipulate and check characters. All functions in this module are accessible in the `Khar/` folder.

### Verification Functions

#### `isAlpha(Khar k) -> Bool`
Checks if a character is an alphabetic letter (a-z).

**Example:**
```kong
Inklude Khar/isAlpha (isAlpha)

Bool is_letter = isAlpha('a');  // is_letter = True
Bool not_letter = isAlpha('5');  // not_letter = False
```

---

#### `isAlphaNum(Khar k) -> Bool`
Checks if a character is a letter or a digit.

**Example:**
```kong
Inklude Khar/isAlphaNum (isAlphaNum)

Bool is_alphanum = isAlphaNum('a');  // is_alphanum = True
Bool is_alphanum2 = isAlphaNum('5'); // is_alphanum2 = True
Bool not_alphanum = isAlphaNum('!');  // not_alphanum = False
```

---

#### `isDigit(Khar k) -> Bool`
Checks if a character is a digit (0-9).

**Example:**
```kong
Inklude Khar/isDigit (isDigit)

Bool is_digit = isDigit('5');  // is_digit = True
Bool not_digit = isDigit('a');  // not_digit = False
```

---

#### `isLower(Khar k) -> Bool`
Checks if a character is a lowercase letter.

**Example:**
```kong
Inklude Khar/isLower (isLower)

Bool is_lowercase = isLower('a');  // is_lowercase = True
Bool not_lowercase = isLower('A');  // not_lowercase = False
```

---

#### `isUpper(Khar k) -> Bool`
Checks if a character is an uppercase letter.

**Example:**
```kong
Inklude Khar/isUpper (isUpper)

Bool is_uppercase = isUpper('A');  // is_uppercase = True
Bool not_uppercase = isUpper('a');  // not_uppercase = False
```

---

### Conversion Functions

#### `toLower(Khar k) -> Khar`
Converts an uppercase character to lowercase. If the character is not uppercase, it remains unchanged.

**Example:**
```kong
Inklude Khar/toLower (toLower)

Khar lowercase = toLower('A');  // lowercase = 'a'
Khar already_lower = toLower('a');   // already_lower = 'a'
```

---

#### `toUpper(Khar k) -> Khar`
Converts a lowercase character to uppercase. If the character is not lowercase, it remains unchanged.

**Example:**
```kong
Inklude Khar/toUpper (toUpper)

Khar uppercase = toUpper('a');  // uppercase = 'A'
Khar already_upper = toUpper('A');   // already_upper = 'A'
```

---

## Utility Functions

### `readInt() -> Int`
*(To be documented - check implementation)*

---

## 💡 Usage Tips

1. **Use only what you need**: Only include the functions you actually need in your program.

2. **Check types**: Be careful to use the right version of a function (`abs` for Int, `fabs` for Float).

3. **Combine functions**: You can combine multiple library functions to create more complex operations.

**Complete example:**
```kong
Inklude Math/pow (pow)
Inklude Math/abs (abs)
Inklude Khar/isDigit (isDigit)

Funk calculate_absolute_power(Int base, Int exponent) -> Int {
    Int result = pow(base, exponent);
    Return abs(result);
}

Funk main() -> Int {
    Int value = calculate_absolute_power(-2, 3);
    print(value);  // Output: 8
    
    Khar c = '5';
    If (isDigit(c)) {
        print("It's a digit!");
    }
    
    Return 0;
}
```

---

## 📝 Important Notes

- All standard library functions are written in pure Kong and can be viewed in their respective files.
- You can use the source code of library functions as inspiration to learn how to write your own functions.
- If a function doesn't exist yet in the standard library, you are encouraged to add it!

---

## 🤝 Contributing

To add a new function to the standard library:

1. Create a `.kong` file in the appropriate module (`Math/` or `Khar/`)
2. Implement your function
3. Document it in this README
4. Ensure it works with test examples

---

**Happy coding with Kong! 🦍**
