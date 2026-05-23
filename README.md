# Odd Fibonacci Sum Calculator

This project calculates the **sum of all odd Fibonacci numbers** that are less than or equal to a given positive number.

---

# 📌 Problem Statement

The Fibonacci sequence starts like this:

```text id="fib_readme_1"
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

Each number is the sum of the previous two numbers.

Your task is to:

* Generate Fibonacci numbers
* Pick only the **odd ones**
* Add them together
* Stop when the value exceeds the given limit

---

# 🚀 Solution

```javascript id="fib_readme_2"
function sumFibs(num) {
  let prev = 0;
  let curr = 1;
  let sum = 0;

  while (curr <= num) {
    if (curr % 2 !== 0) {
      sum += curr;
    }

    let next = prev + curr;
    prev = curr;
    curr = next;
  }

  return sum;
}
```

---

# 🔍 How It Works

## 1. Initialize Fibonacci values

```javascript id="fib_readme_3"
let prev = 0;
let curr = 1;
let sum = 0;
```

* `prev` → previous Fibonacci number
* `curr` → current Fibonacci number
* `sum` → stores result of odd numbers

---

## 2. Loop through Fibonacci sequence

```javascript id="fib_readme_4"
while (curr <= num)
```

We keep generating numbers until we go beyond the input value.

---

## 3. Check for odd numbers

```javascript id="fib_readme_5"
if (curr % 2 !== 0)
```

* If a number is odd → add it to `sum`
* If even → ignore it

---

## 4. Generate next Fibonacci number

```javascript id="fib_readme_6"
let next = prev + curr;
prev = curr;
curr = next;
```

This builds the sequence step-by-step:

```text id="fib_readme_7"
0 → 1 → 1 → 2 → 3 → 5 → 8 → 13 → ...
```

---

# 📊 Example

## Input:

```javascript id="fib_readme_8"
sumFibs(10)
```

## Fibonacci numbers ≤ 10:

```text id="fib_readme_9"
1, 1, 2, 3, 5, 8
```

## Odd numbers:

```text id="fib_readme_10"
1 + 1 + 3 + 5 = 10
```

## Output:

```text id="fib_readme_11"
10
```

---

# 🧠 Key Concepts Used

* JavaScript functions
* While loops
* Fibonacci sequence generation
* Conditional statements (`if`)
* Modulus operator (`%`)
* Variable swapping

---

# ⚡ Complexity

* **Time Complexity:** O(n)
* **Space Complexity:** O(1)

---

# 📌 Summary

This function efficiently:

* Generates Fibonacci numbers
* Filters odd values
* Sums them until the limit is reached

---

# 🧾 License

Free to use for learning and practice.
