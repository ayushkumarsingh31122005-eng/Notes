# Integer Overflow & Underflow in Java — Complete Study Notes

> Re-authored in my own instructor voice from your lecture transcript.

## 1. Definition and Intuition

Every integral data type in Java (`byte`, `short`, `int`, `long`) has a **fixed number of bits**. That means it has a hard floor (`MIN_VALUE`) and a hard ceiling (`MAX_VALUE`).

* **Overflow** happens when a calculation goes **above `MAX_VALUE`**.
* **Underflow** happens when a calculation goes **below `MIN_VALUE`**.

Think of a car's old mechanical odometer or a **12-hour clock**:

* On a clock, one hour after `12` isn't `13`—it wraps straight back to `1`.
* In a signed Java integer, adding `1` to `MAX_VALUE` wraps straight around to `MIN_VALUE`. Subtracting `1` from `MIN_VALUE` wraps straight back to `MAX_VALUE`.

This behavior is **cyclic** (like a circle), not a wall that stops the number.

## 2. How to Inspect Bounds Using Wrapper Classes

Instead of memorizing exact ranges, Java provides **wrapper classes** (`Byte`, `Short`, `Integer`, `Long`) with built-in constants: `MIN_VALUE` and `MAX_VALUE`.

| Primitive Type | Wrapper Class | `MIN_VALUE` | `MAX_VALUE` |
| :--- | :--- | :--- | :--- |
| `byte` | `Byte` | `-128` | `127` |
| `short` | `Short` | `-32,768` | `32,767` |
| `int` | `Integer` | `-2,147,483,648` | `2,147,483,647` |
| `long` | `Long` | `-9,223,372,036,854,775,808` | `9,223,372,036,854,775,807` |

```java
public class WrapperBoundsDemo {
    public static void main(String[] args) {
        System.out.println("byte  : " + Byte.MIN_VALUE    + " to " + Byte.MAX_VALUE);
        System.out.println("short : " + Short.MIN_VALUE   + " to " + Short.MAX_VALUE);
        System.out.println("int   : " + Integer.MIN_VALUE + " to " + Integer.MAX_VALUE);
        System.out.println("long  : " + Long.MIN_VALUE    + " to " + Long.MAX_VALUE);
    }
}
```

## 3. Why Overflow Happens Internally (Bit-Level View)

Remember two's complement from the previous lectures. In a signed `byte` (8 bits), the **leftmost bit (MSB)** is the sign bit.

Let's trace what happens to `byte x = 127; x++;`:

```text
  127   :  0 1 1 1  1 1 1 1   (MSB = 0 -> positive)
+   1   :  0 0 0 0  0 0 0 1
-----------------------------
Result  :  1 0 0 0  0 0 0 0   (MSB = 1 -> negative!)
```

1. Adding `1` to `0111 1111` causes a ripple of carries all the way into the sign bit.
2. The result is `1000 0000`.
3. In two's complement, `1000 0000` is **not** `128`—it is **`-128`** (`Byte.MIN_VALUE`).
4. Do `x++` one more time: `1000 0000 + 1 = 1000 0001`, which is **`-127`**.

### The Cyclic Number Circle (`byte`)

![alt text](img/gemini-mermaid3.png)

## 4. A Crucial Java Compiler Detail (Correction to Spoken Notes)

In the lecture, the compiler flagged `byte z = x * y;` as an error (`incompatible types: possible lossy conversion from int to byte`). Here is the exact reason why—it's slightly different from what the spoken explanation suggested:

> **Java's Binary Numeric Promotion Rule:** The compiler didn't multiply `15 * 10 = 150` and notice it was bigger than `127`. In Java, **any arithmetic (`+`, `-`, `*`, `/`) on `byte` or `short` automatically promotes both operands to `int` first.** So `x * y` and `x + y` always produce an `int`—even if the result were `2 * 3 = 6`. Assigning that `int` back into a `byte` variable fails to compile without an explicit cast `(byte)`.

By contrast, `x++` compiles **without** error because compound assignment/increment operators (`++`, `--`, `+=`) include an **implicit cast** back to `byte`, which is why runtime overflow happens silently!

## 5. Java Demonstration: Compile Error vs. Silent Overflow

```java
public class OverflowDemo {
    public static void main(String[] args) {
        // 1. Direct out-of-range literal -> COMPILE ERROR
        // byte bad = 128; // Error: incompatible types: possible lossy conversion from int to byte

        // 2. Increment overflow (silent at runtime!)
        byte x = 127;
        x++;
        System.out.println("127 + 1 (byte) = " + x);   // -128
        x++;
        System.out.println("-128 + 1 (byte) = " + x);  // -127

        // 3. Decrement underflow (silent at runtime!)
        byte y = -128;
        y--;
        System.out.println("-128 - 1 (byte) = " + y);  // 127

        // 4. Arithmetic on byte promotes to int
        byte a = 15, b = 10;
        // byte z = a * b;            // COMPILE ERROR (result type is int)
        int correct = a * b;          // 150 (safe)
        byte forced = (byte) (a * b); // -106 (silent wraparound!)
        System.out.println("int: " + correct + ", cast to byte: " + forced);
    }
}
```

## 6. Step-by-Step Dry Run (Overflow & Underflow)

| Step | Statement | 8-Bit Pattern | Decimal Output | Why? |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `byte x = 127;` | `0111 1111` | `127` | Max positive `byte` |
| 2 | `x++;` | `1000 0000` | `-128` | Carry flips sign bit to `1` (overflow) |
| 3 | `x++;` | `1000 0001` | `-127` | Normal +1 on two's complement |
| 4 | `byte y = -128;` | `1000 0000` | `-128` | Min negative `byte` |
| 5 | `y--;` | `0111 1111` | `127` | Borrow flips sign bit to `0` (underflow) |

## 7. Common Mistakes and Interview Insights

1. **Silent overflow in `int`:** In DSA problems, `int` overflow never throws an exception—it silently flips your positive answer negative.
2. **Binary search midpoint bug:**
   * Bad: `int mid = (low + high) / 2;` (can overflow if `low + high > Integer.MAX_VALUE`).
   * Good: `int mid = low + (high - low) / 2;`
3. **Multiplying two large `int` values:**
   * Bad: `long prod = a * b;` (multiplies as `int` first, overflows, *then* stores in `long`).
   * Good: `long prod = (long) a * b;`
4. **Java 8+ safe math:** In production code where you *want* an exception on overflow, use `Math.addExact(a, b)` or `Math.multiplyExact(a, b)`—they throw `ArithmeticException` instead of wrapping silently.

## 8. Quick Revision Takeaways

* **Overflow** wraps `MAX_VALUE + 1` $\rightarrow$ `MIN_VALUE`; **underflow** wraps `MIN_VALUE - 1` $\rightarrow$ `MAX_VALUE`.
* Use `Byte`, `Short`, `Integer`, and `Long` wrapper constants (`MIN_VALUE`, `MAX_VALUE`) instead of guessing bounds.
* `++` / `--` on `byte` compile with an implicit cast and can overflow silently at runtime.
* Arithmetic (`+`, `*`) on `byte` or `short` always promotes to `int` in Java.
* Whenever sums, counts, or products in DSA can cross $2.14 \times 10^9$, cast to `long` *before* doing the operation.