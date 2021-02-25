
## Functions
```
fn sum(a: number, b: number): number {
  return a + b;
}
```

## Higher Order Functions
```
fn sum(a: number, b: number): number {
  return a + b;
}

fn wrap(a: Fn()): Fn() {
  return a;
}

print(wrap(addPair)(1, 2)); // Prints "3".
```

## Function Recursion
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