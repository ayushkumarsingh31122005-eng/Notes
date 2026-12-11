# 🫧 Bubble Sort — Visual & Interactive DSA Notes

> **💡 Core Idea in One Sentence:**
>
> Repeatedly walk through the list, compare **side-by-side neighbors**, and swap them if they are out of order—letting the largest unsorted value *"bubble up"* to the end on every pass.

| ⚡ Best Time | ⏳ Average Time | 🐢 Worst Time | 💾 Extra Space | 🔒 Stability | 🔄 In-Place |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $\Omega(n)$ | $\Theta(n^2)$ | $\Theta(n^2)$ | $O(1)$ | ✅ Stable | ✅ Yes |

---

## 🎯 1. Intuition & Analogy

Imagine air bubbles trapped underwater in a tall glass:

* **Larger bubbles** rise faster toward the top surface.
* In **ascending Bubble Sort**, larger numbers act like big bubbles—each full pass pushes the next largest unsorted number straight to its final spot at the **right end** of the array.

### Why Learn It?

* **Builds Core Mechanics:** Teaches nested loops, neighbor swaps, boundary shrinking, and loop invariants.
* **Fast on Nearly Sorted Data:** With a `swapped` flag, it detects an already-sorted array in **1 pass** ($\Omega(n)$).
* **Zero Extra Memory:** Sorts completely in-place ($O(1)$ auxiliary space).

---

## ⚙️ 2. How It Works (Small & Simple Flow)

Here is a compact step flow of a single pass:

`Start Pass i` $\rightarrow$ `Compare arr[j] & arr[j+1]` $\rightarrow$ `If arr[j] > arr[j+1]: Swap & set swapped = true` $\rightarrow$ `Next j` $\rightarrow$ `End Pass: if !swapped, stop early`

### Key Rules to Remember

1. **Pass $i$ locks index $n - 1 - i$:** After Pass 1, the largest item sits at `n - 1`. After Pass 2, the top 2 sit at `n - 2` and `n - 1`.
2. **Shrink the inner loop:** Only scan up to `n - 1 - i` so you don't waste time re-checking already locked elements.
3. **Early Exit (`swapped` flag):** If a full pass finishes with **0 swaps**, the array is already sorted—`break` out immediately.

---

## 🎨 3. Visual Walkthrough: Pass 1 on `[5, 3, 8, 4, 2]`

```text
Initial :  [ 5,  3,  8,  4,  2 ]
             (5 > 3 -> swap)
Step 1  :  [ 3,  5,  8,  4,  2 ]
                 (5 <= 8 -> keep)
Step 2  :  [ 3,  5,  8,  4,  2 ]
                     (8 > 4 -> swap)
Step 3  :  [ 3,  5,  4,  8,  2 ]
                         (8 > 2 -> swap)
Step 4  :  [ 3,  5,  4,  2,  8 ]  <-- [8] is locked in place!
```

---

## 💻 4. Clean Java Implementation

```java
public class BubbleSort {

    public static void bubbleSort(int[] arr) {
        if (arr == null || arr.length <= 1) return;

        int n = arr.length;

        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;

            // Last 'i' elements are already locked in their final positions
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    swapped = true;
                }
            }

            // Stop early if no swaps happened during this pass
            if (!swapped) break;
        }
    }

    public static void main(String[] args) {
        int[] nums = {5, 3, 8, 4, 2};
        bubbleSort(nums);

        for (int num : nums) {
            System.out.print(num + " "); // Output: 2 3 4 5 8
        }
    }
}
```

> **🔍 Pro Tip (`>` vs `>=`):**
>
> Always use strict `arr[j] > arr[j + 1]`. Using `>=` swaps equal elements unnecessarily and breaks **stability**.

---

## 🧪 5. Step-by-Step Dry Run on `[5, 1, 4, 2]`

### Pass 1 (`i = 0`, inner loop `j < 3`)
* `j = 0`: Compare `5` and `1` $\rightarrow$ `5 > 1` $\rightarrow$ Swap $\rightarrow$ `[1, 5, 4, 2]`, `swapped = true`
* `j = 1`: Compare `5` and `4` $\rightarrow$ `5 > 4` $\rightarrow$ Swap $\rightarrow$ `[1, 4, 5, 2]`, `swapped = true`
* `j = 2`: Compare `5` and `2` $\rightarrow$ `5 > 2` $\rightarrow$ Swap $\rightarrow$ `[1, 4, 2, 5]`, `swapped = true`
* **End of Pass 1:** `5` is locked at index `3`.

### Pass 2 (`i = 1`, inner loop `j < 2`)
* `j = 0`: Compare `1` and `4` $\rightarrow$ `1 > 4` is false $\rightarrow$ No swap $\rightarrow$ `[1, 4, 2, 5]`
* `j = 1`: Compare `4` and `2` $\rightarrow$ `4 > 2` $\rightarrow$ Swap $\rightarrow$ `[1, 2, 4, 5]`, `swapped = true`
* **End of Pass 2:** `4` is locked at index `2`.

### Pass 3 (`i = 2`, inner loop `j < 1`)
* `j = 0`: Compare `1` and `2` $\rightarrow$ `1 > 2` is false $\rightarrow$ No swap $\rightarrow$ `[1, 2, 4, 5]`, `swapped = false`
* **End of Pass 3:** `swapped` is `false` $\rightarrow$ Early `break`! Final array: `[1, 2, 4, 5]`.

---

## 📊 6. Complexity Breakdown

* **Total Comparisons (Worst Case):**

$$
(n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} \implies O(n^2)
$$

| Scenario | Input Example | Passes Needed | Time Complexity |
| :--- | :--- | :--- | :--- |
| **Best Case** *(with `swapped` flag)* | `[1, 2, 3, 4, 5]` | $1$ pass | $\Omega(n)$ |
| **Average Case** | `[3, 1, 5, 2, 4]` | Up to $n - 1$ passes | $\Theta(n^2)$ |
| **Worst Case** *(reverse sorted)* | `[5, 4, 3, 2, 1]` | $n - 1$ passes | $\Theta(n^2)$ |

* **Auxiliary Space:** $O(1)$ — only uses `i`, `j`, `n`, `temp`, and `swapped`.

---

## ⚠️ 7. Common Traps & Edge Cases

| ❌ Common Mistake | ✅ How to Fix It |
| :--- | :--- |
| Writing `j < n - i` in inner loop | Use `j < n - 1 - i` to avoid `ArrayIndexOutOfBoundsException` on `arr[j + 1]`. |
| Declaring `swapped = false` outside outer loop | Reset `swapped = false` at the **start of every pass**. |
| Forgetting empty/single-element arrays | Guard with `if (arr == null || arr.length <= 1) return;`. |

---

## 🧠 8. Quick Practice Prompts

1. **Trace `[9, 4, 7, 2]`:** How many swaps happen in Pass 1?
2. **Descending Order:** Which comparison operator changes in `if (arr[j] > arr[j + 1])` to sort largest-to-smallest?
3. **Swap Counter:** How would you modify `bubbleSort` to return the total number of swaps made?