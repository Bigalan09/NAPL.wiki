The standard library contains functions which can be used throughout the language, no importing required.

## Print
`print()` outputs a string to the console.
```
fn main () {
  print("Hello"); // Outputs a string to the console
}
```

## Println
`println()` outputs a string to the console and moves the cursor to a new line.
```
fn main () {
  println("Hello"); // Outputs a string to the console and appends a `\n` to the end of the string.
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