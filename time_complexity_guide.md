# Time Complexity Analysis Guide

A comprehensive guide to understanding time complexity through practical Python examples.

## Table of Contents
- [Question 1: Simple Sequential Loops](#question-1-simple-sequential-loops)
- [Question 2: Nested Loops (Square)](#question-2-nested-loops-square)
- [Question 3: Integer to String Conversion](#question-3-integer-to-string-conversion)
- [Question 4: Loop with Exponential Inner Loop](#question-4-loop-with-exponential-inner-loop)
- [Question 5: Triangular Nested Loop](#question-5-triangular-nested-loop)
- [Question 7: Two Different Lists](#question-7-two-different-lists)
- [Question 8: Triple Nested Loop](#question-8-triple-nested-loop)
- [Question 9: List Reversal](#question-9-list-reversal)
- [Question 10: Recursive Factorial](#question-10-recursive-factorial)
- [Question 11: Naive Fibonacci](#question-11-naive-fibonacci)

---

## Question 1: Simple Sequential Loops

### Code
```python
L = [1,2,3,4,5]
sum = 0
for i in L:
    sum = sum + 1
print(sum)
product = 1
for i in L:
    product = product * i
print(product)
```

### Time Complexity: **O(n)**

### Explanation
- **First loop**: Iterates through L once → O(n)
- **Second loop**: Iterates through L once → O(n)
- **Total**: O(n) + O(n) = O(2n) = **O(n)**

We drop constant coefficients in Big O notation.

**Note**: The first loop has a bug - it adds 1 instead of i, so sum will be 5 (count) rather than 15 (sum).

---

## Question 2: Nested Loops (Square)

### Code
```python
L = [1,2,3,4,5]
for i in L:
    for j in L:
        print(f"{i}, {j}")
```

### Time Complexity: **O(n²)**

### Explanation
- **Outer loop**: n iterations
- **Inner loop**: n iterations for each outer iteration
- **Total operations**: n × n = n²

For L with 5 elements:
- i = 1: j runs 5 times
- i = 2: j runs 5 times
- i = 3: j runs 5 times
- i = 4: j runs 5 times
- i = 5: j runs 5 times
- **Total: 25 operations**

### General Rule
k nested loops each running n times → **O(n^k)**

---

## Question 3: Integer to String Conversion

### Code
```python
def intToStr(i):
    digits = '0123456789'
    if i == 0:
        return '0'
    result = ''
    while i > 0:
        result = digits[i%10] + result
        i = i//10
    return result
print(intToStr(123))
```

### Time Complexity: **O(log n)**

### Explanation
- Each iteration divides i by 10
- Loop continues until i becomes 0
- Number of iterations = number of digits in i
- Number of digits in n ≈ log₁₀(n)

**Example for intToStr(123)**:
1. i = 123 → extract 3, i = 12
2. i = 12 → extract 2, i = 1
3. i = 1 → extract 1, i = 0
4. **Total: 3 iterations (3 digits)**

### Key Insight
Any algorithm that repeatedly divides a number by a constant has O(log n) complexity.

---

## Question 4: Loop with Exponential Inner Loop

### Code
```python
n = 1000
int i,j,k = 0
for(i=n/2; i<=n; i++){
    for(j=2; j<=n; j=j*2){
        k=k+n/2
    }
}
```

### Time Complexity: **O(n log n)**

### Explanation

**Outer loop**:
```
for(i=n/2; i<=n; i++)
```
- Runs from n/2 to n
- Iterations: n - n/2 + 1 ≈ **O(n)**

**Inner loop**:
```
for(j=2; j<=n; j=j*2)
```
- j doubles each time: 2, 4, 8, 16, 32, ...
- Continues while j ≤ n
- Number of iterations: **O(log₂ n)**

**Total**: O(n) × O(log n) = **O(n log n)**

**Example with n = 1000**:
- Outer: ~500 iterations
- Inner: ~10 iterations (since 2¹⁰ = 1024)
- Total: 500 × 10 = 5000 operations

---

## Question 5: Triangular Nested Loop

### Code
```python
L = [1,2,3,4,5]
for i in range(0, len(L)):
    for j in range(i+1, len(L)):
        print(f'{i},{j}')
```

### Time Complexity: **O(n²)**

### Explanation
- Inner loop starts at `i+1`, not 0
- Creates a triangular pattern of iterations
- Fewer iterations as i increases

**For L = [1,2,3,4,5] (n=5)**:
- i = 0: j from 1 to 4 → 4 iterations
- i = 1: j from 2 to 4 → 3 iterations
- i = 2: j from 3 to 4 → 2 iterations
- i = 3: j from 4 to 4 → 1 iteration
- i = 4: no iterations → 0 iterations
- **Total: 4+3+2+1+0 = 10 operations**

**Formula**: n(n-1)/2 = (n² - n)/2 = 0.5n² - 0.5n

Dropping constants and lower terms: **O(n²)**

### Comparison
- Regular nested loop: n² operations
- Triangular loop: n²/2 operations
- Both are **O(n²)** (constants ignored)

This pattern is common for generating pairs/combinations without duplicates.

---

## Question 7: Two Different Lists

### Code
```python
A = [1,2,3,4]
B = [2,3,4,5,6]
for i in A:
    for j in B:
        if i < j:
            print(f'{i},{j}')
```

### Time Complexity: **O(n × m)**

where n = len(A) and m = len(B)

### Explanation
- **Outer loop**: iterates through A → n iterations
- **Inner loop**: iterates through B → m iterations (for each i)
- **Condition check**: O(1) constant time
- **Total**: n × m iterations

**For A = [1,2,3,4] and B = [2,3,4,5,6]**:
- 4 × 5 = **20 iterations**

### Important Note
Even though the `if` condition doesn't always print, we still execute the comparison every time. Time complexity counts all operations, not just outputs.

### Special Cases
- If n = m: O(n × m) = O(n²)
- This is a **Cartesian product** pattern

---

## Question 8: Triple Nested Loop

### Code
```python
A = [1,2,3,4]
B = [2,3,4,5]
for i in A:
    for j in B:
        for k in range(100000):
            print(f'{i},{j}')
```

### Time Complexity: **O(n × m × k)** or **O(n × m)** with large constant

### Explanation
- **Outermost loop**: n = 4 iterations
- **Middle loop**: m = 4 iterations (for each i)
- **Innermost loop**: k = 100000 iterations (for each i,j pair)

**Total operations**: 4 × 4 × 100000 = **1,600,000 prints**

### Two Interpretations

**If 100000 is a variable**:
- Time complexity: **O(n × m × k)**

**If 100000 is a constant**:
- Time complexity: O(n × m × 100000) = **O(n × m)**
- Constants are dropped in Big O

### Key Insight
Even with small lists (n=4, m=4), the innermost loop creates 1.6 million operations! The constant matters in practice.

---

## Question 9: List Reversal

### Code
```python
L = [1,2,3,4,5]

for i in range(0, len(L)//2):
    other = len(L) - i - 1
    temp = L[i]
    L[i] = L[other]
    L[other] = temp
    
print(L)
```

### Time Complexity: **O(n)**

### Explanation
This is an **in-place list reversal** algorithm that swaps elements from both ends.

**Loop iterations**: len(L)//2 = n/2

**For L = [1,2,3,4,5]**:
- i = 0: Swap L[0] and L[4] → [5,2,3,4,1]
- i = 1: Swap L[1] and L[3] → [5,4,3,2,1]
- **Result: [5,4,3,2,1]**

### Analysis
- Iterations: n/2
- Each iteration: O(1) operations
- Total: O(n/2) = **O(n)**

Even though we only loop halfway, the time grows linearly with n.

**Space Complexity**: O(1) - only uses temp variable

---

## Question 10: Recursive Factorial

### Code
```python
def factorial(n):
    if n == 1:
        return 1
    else:
        return n * factorial(n-1)
print(factorial(5))
```

### Time Complexity: **O(n)**

### Explanation

**Recursion trace for factorial(5)**:
```
factorial(5) = 5 × factorial(4)
             = 5 × (4 × factorial(3))
             = 5 × (4 × (3 × factorial(2)))
             = 5 × (4 × (3 × (2 × factorial(1))))
             = 5 × (4 × (3 × (2 × 1)))
             = 120
```

**Call stack**:
1. factorial(5) → calls factorial(4)
2. factorial(4) → calls factorial(3)
3. factorial(3) → calls factorial(2)
4. factorial(2) → calls factorial(1)
5. factorial(1) → returns 1 (base case)
6. Unwinding: 2×1, 3×2, 4×6, 5×24

### Analysis
- Number of recursive calls: n
- Work per call: O(1)
- **Time complexity**: O(n)
- **Space complexity**: O(n) (call stack depth)

### Comparison
- **Recursive**: O(n) time, O(n) space
- **Iterative**: O(n) time, O(1) space

---

## Question 11: Naive Fibonacci

### Code
```python
def fib(n):
    if n == 1 or n == 0:
        return 1
    else:
        return fib(n-1) + fib(n-2)
```

### Time Complexity: **O(2ⁿ)** - Exponential

### Explanation

This is a **naive recursive implementation** with massive redundancy.

**Recursion tree for fib(5)**:
```
                    fib(5)
                   /      \
              fib(4)      fib(3)
              /    \      /    \
          fib(3) fib(2) fib(2) fib(1)
          /   \   /  \   /  \
      fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
      /   \
   fib(1) fib(0)
```

### Key Problem
- Each call makes **TWO recursive calls**
- Creates a binary tree of depth n
- Total nodes ≈ 2⁰ + 2¹ + 2² + ... + 2ⁿ ≈ **2ⁿ⁺¹ - 1**

### Function Call Counts
| n   | Calls       |
|-----|-------------|
| 0   | 1           |
| 1   | 1           |
| 2   | 3           |
| 3   | 5           |
| 4   | 9           |
| 5   | 15          |
| 10  | 177         |
| 20  | 21,891      |
| 40  | 2+ billion! |

### The Redundancy Problem
`fib(3)` is calculated multiple times, `fib(2)` even more! This causes exponential blowup.

### Analysis
- **Time complexity**: O(2ⁿ) or more precisely O(φⁿ) where φ ≈ 1.618 (golden ratio)
- **Space complexity**: O(n) (maximum recursion depth)

### Better Alternatives

| Approach | Time | Space |
|----------|------|-------|
| Naive recursion | O(2ⁿ) | O(n) |
| Memoization (top-down DP) | O(n) | O(n) |
| Iterative (bottom-up) | O(n) | O(1) |
| Matrix exponentiation | O(log n) | O(1) |

This is a classic example of why **naive recursion can be extremely inefficient** for problems with overlapping subproblems!

---

## Quick Reference Table

| Pattern | Complexity | Example |
|---------|-----------|---------|
| Single loop | O(n) | Iterating through array |
| Two sequential loops | O(n) | Two separate iterations |
| Nested loops (same size) | O(n²) | Matrix operations |
| Triangular nested loop | O(n²) | Generating pairs |
| Different sized nested loops | O(n×m) | Cross product |
| Triple nested loop | O(n³) | 3D operations |
| Loop dividing by constant | O(log n) | Binary search, int→string |
| Loop × logarithmic loop | O(n log n) | Merge sort pattern |
| Linear recursion | O(n) | Factorial |
| Binary recursion (naive) | O(2ⁿ) | Naive Fibonacci |

---

## Key Takeaways

1. **Drop constants and lower-order terms** in Big O notation
2. **Nested loops multiply** their complexities
3. **Sequential operations add** their complexities
4. **Dividing by constant** → O(log n)
5. **Doubling recursive calls** → exponential growth
6. **Be careful with recursion** - overlapping subproblems can cause exponential blowup
7. **Space complexity matters too** - recursion uses stack space

---

## Contributing
Feel free to add more examples or improve explanations via pull requests!

## License
MIT License - Free to use for learning purposes.