The standard library contains functions which can be used throughout the language, no importing required.

## Print
`print()` outputs a string to the console.
```
fn main () {
  print("Hello"); // Outputs a string to the console
}
```

## Clock
`clock()` returns the milliseconds passed since the start of the program.
```
fn main () {
  var ms = clock(); // Gets the milliseconds passed since the start of the program.
  print(ms); // Outputs the returned value of clock
}
```