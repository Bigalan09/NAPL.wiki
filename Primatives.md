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

    var a_float: number = 1.0;  // Regular annotation

    // Or a default will be used.
    var default_float   = 3.0; // `f64`
    var default_integer = 7;   // `i32`
        
    // A mutable variable's value can be changed.
    var mut mutable = 12; // Mutable `i32`
    mutable = 21;
    
    // Error! The type of a variable can't be changed.
    mutable = true;
}
```