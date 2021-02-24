
## Functions
```
fn addPair(a: number, b: number): number {
  return a + b;
}
```

## Higher order functions
```
fn addPair(a: number, b: number): number {
  return a + b;
}

fn do(a: fn): fn {
  return a;
}

print(do(addPair)(1, 2)); // Prints "3".
```

## Function recursion.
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