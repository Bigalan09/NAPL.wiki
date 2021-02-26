NAPL provides access to a wide variety of primitives. A sample includes:

## Data Types
* `number` - Includes integers and decimals.
* `char` - Unicode values like 'a', 'α' and '∞'.
* `bool` - either `true` or `false`.
* `null`
* arrays like `[1, 2, 3]`
* tuples like `(1, true)`

Variables can always be type annotated. Note that NAPL can also infer types from context.

```
fn main() {
    // Variables can be type annotated.
    var logical: bool = true;
    var a_number: number = 1.0;
    var a_string: string = "hello";

    // Variable types can be inferred.
    var logical_infer = true;
    var a_number_infer = 1.0;
    var a_string_infer = "world";
        
    // A mutable variable's value can be changed.
    var mut mutable = 12; // Mutable
    mutable = 21;
    
    // Error! The type of a variable cannot be changed.
    mutable = true;
}
```