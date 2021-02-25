NAPL provides type safety via static typing. Variable bindings must be type annotated when declared.

## Mutability
Variable bindings are immutable by default, but this can be overridden using the `mut` modifier.
```
fn main() {
    var immutable_binding: number = 1;
    var mut mutable_binding: number = 1;

    print("Before mutation: ");
    println(mutable_binding);

    // Ok
    mutable_binding += 1;

    print("After mutation: ");
    println(mutable_binding);

    // Error!
    _immutable_binding += 1;
}

```
The compiler will throw an errors about mutability.