NAPL provides type safety via static typing. Variable bindings can be type annotated when declared. However, in most cases, the compiler will be able to infer the type of the variable from the context, heavily reducing the annotation burden.

Values (like literals) can be bound to variables, using the let binding.

## Mutability
Variable bindings are immutable by default, but this can be overridden using the mut modifier.
```
fn main() {
    var immutable_binding = 1;
    var mut mutable_binding = 1;

    print("Before mutation: ");
    print(mutable_binding);
    print("\n");

    // Ok
    mutable_binding += 1;

    print("After mutation: ");
    print(mutable_binding);
    print("\n");

    // Error!
    _immutable_binding += 1;
}

```
The compiler will throw a detailed diagnostic about mutability errors.