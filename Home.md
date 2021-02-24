# NAPL Programming Language Wiki

NAPL (Not Another Programming Language) is a programming language built purely for fun and educational purposes.

NAPL Wiki provides the language definitions to illustrate the NAPL language.

* [Hello World](https://github.com/Bigalan09/NAPL/wiki/1---Hello-World) - A traditional hello world example.
* [Primitives](https://github.com/Bigalan09/NAPL/wiki/2---Primatives) - Learn about string, numbers and other primitives.
* [Variable Bindings](https://github.com/Bigalan09/NAPL/wiki/3---Variable-Bindings) - Mutable bindings.
* [Expressions](https://github.com/Bigalan09/NAPL/wiki/4---Expressions)
* [Flow of Control](https://github.com/Bigalan09/NAPL/wiki/5---Flow-of-Control) - if/else, for, and others.
* [Functions](https://github.com/Bigalan09/NAPL/wiki/6---Functions) - Learn about Methods, Closures and High Order Functions.

## Language Specification
Must Have:
- Comments `//` or `/*  */`
- Statically typed variables but can be defined and the context inferred. `var name = "This is NAPL";` or `var name: string = "This is NAPL";`
- Data types: `string`, `number`, `boolean`, `null`
- Custom types `struct` and `enum`
- Variables can be defined as arrays. `var digits = [1, 2, 3]` or `var digits: number[] = [1, 2, 3];`
- Variables are by default immutable, add the keyword ` mut` to make a variable mutable. `var mut name = "name";`
- Precedence and grouping `var average = (min + max) / 2;`
- A basic standard library containing `print()` and `clock()`.
- Control Flow: `if/else` statements, `while` loop, `for` loop
- Functions
```
fn addPair(a: number, b: number): number {
  return a + b;
}
```
- Higher order functions
```
fn addPair(a: number, b: number): number {
  return a + b;
}

fn do(a: fn): fn {
  return a;
}

print(do(addPair)(1, 2)); // Prints "3".
```
- Function recursion.
```
fn fibonacci(n: number): number {
    if (n < 2) {
        return 1;
    } else {
        return fibonacci(n - 2) + fibonacci(n - 1);
    }
}

print(fibonacci(5));
```
