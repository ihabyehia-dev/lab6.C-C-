# C Lab - Recursion and Input Validation

Practice writing and testing C functions, with a separate main program.

## Main exercises
- Calculate integer powers
- Calculate Fibonacci values
- Read an integer constrained to a specified range

## Files
`lab4.c` and `lab4main.c` contain the main assignment; `lab4practice.c` and `lab4practicemain.c` contain additional practice.

## Build
```bash
gcc -Wall -Wextra lab4.c lab4main.c -o lab4
./lab4
```

Compile the practice pair separately when needed.

## Example checks
Compare `power(2, 3)` with 8, and `fibonacci(5)` with 5. Also test recursion base cases and invalid input.
