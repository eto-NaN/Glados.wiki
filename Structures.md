In kong, you can declare structures. Structures are a way to group several related variables into one place. Each variable in the structure is known as a member of the structure. Unlike an array, a structure can contain many different data types

Here is a definition of a Person strukt, containing a Integer and a String:

```python
Strukt Person {
    Strong Int age;
    String name;
}

Funk main() -> Int {
    Person p;
    
    p{name} = "Ilias Grosy";
    p{age} = 67;
    Return 0;
}
```

You can also define multiple members in one line:

```python
Strukt Person {
    Strong Int age;
    String name;
}

Funk main() -> Int {
    Person p;
    
    p{name, name} = |"Ilias Grosy", 67|;
    Return 0;
}
```