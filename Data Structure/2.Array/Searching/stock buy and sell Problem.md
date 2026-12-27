# Best Time to Buy and Sell Stock in Java (DSA)
### Brute Force & Optimized Approach

![alt text](<Screenshot 2026-12-09 012735.png>)
## 1. Understanding the Problem

You are given an array `prices[]`, where:

- `prices[i]` represents the stock price on day `i`.
- You can buy a stock on one day.
- You must sell it on a different future day.
- Your goal is to maximize profit.
- If no profit is possible, return `0`.

### Example

```java
int prices[] = {7, 1, 5, 3, 6, 4};
```

**Profit Formula:**

\[
Profit=SellingPrice-BuyingPrice
\]

Suppose:

- Buy at price `1`.
- Sell at price `6`.

\[
Profit=6-1=5
\]

<text color="success" weight="semibold">Maximum Profit = 5</text>

### Visual Explanation

```text
Stock Prices:

Day:       0   1   2   3   4   5
Price:     7   1   5   3   6   4
               ↑           ↑
              BUY         SELL

          1  ------------> 6

              Profit = 5
```

**Important:** You must buy first and sell later. You cannot sell before buying.

---

## 2. Approach 1: Brute Force

### Concept

Try every possible buying day and every possible selling day after it.

For every pair:

1. Select a buying day.
2. Select a future selling day.
3. Calculate profit.
4. Update maximum profit.

### Visual Explanation

```text
prices = [7, 1, 5, 3, 6, 4]
```

Consider all possible transactions:

| Buy Price | Sell Price | Profit |
|---:|---:|---:|
| 7 | 1 | Invalid |
| 7 | 5 | -2 |
| 7 | 3 | -4 |
| 7 | 6 | -1 |
| 7 | 4 | -3 |
| 1 | 5 | 4 |
| 1 | 3 | 2 |
| 1 | 6 | 5 |
| 1 | 4 | 3 |
| 5 | 3 | -2 |
| 5 | 6 | 1 |
| 5 | 4 | -1 |
| 3 | 6 | 3 |
| 3 | 4 | 1 |

The maximum profit is `5`.

### Java Implementation

```java
public class BuySellStock {

    public static int maxProfit(int prices[]) {

        int maxProfit = 0;

        for (int i = 0; i < prices.length; i++) {

            int buyPrice = prices[i];

            for (int j = i + 1; j < prices.length; j++) {

                int sellPrice = prices[j];

                int profit = sellPrice - buyPrice;

                maxProfit = Math.max(maxProfit, profit);
            }
        }

        return maxProfit;
    }

    public static void main(String[] args) {

        int prices[] = {7, 1, 5, 3, 6, 4};

        System.out.println(maxProfit(prices));
    }
}
```

**Output:**

```text
5
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Best Time | O(n²) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Auxiliary Space | O(1) |

**Problem:** We repeatedly check every possible buying and selling combination. We can optimize this using a single loop.

---

## 3. Approach 2: Optimized Approach (Single Traversal)

### Main Concept

Instead of checking every buying and selling combination, maintain two variables:

| Variable | Purpose |
|---|---|
| `buyPrice` | Minimum stock price encountered so far |
| `maxProfit` | Maximum profit encountered so far |

While traversing the array:

1. Check whether the current price is lower than the minimum buying price.
2. If yes, update the buying price.
3. Otherwise, calculate the possible profit.
4. Update maximum profit if the current profit is greater.

### Visual Explanation

Input:

```text
prices = [7, 1, 5, 3, 6, 4]
```

Initially:

```java
int buyPrice = Integer.MAX_VALUE;
int maxProfit = 0;
```

Now traverse the array.

**Step 1: Price = 7**

```text
Current Price = 7

Minimum Buying Price = 7
Maximum Profit = 0
```

**Step 2: Price = 1**

```text
Current Price = 1

1 < 7

Update Buying Price = 1
Maximum Profit = 0
```

**Step 3: Price = 5**

```text
Current Price = 5

Profit = 5 - 1 = 4

Maximum Profit = 4
```

**Step 4: Price = 3**

```text
Current Price = 3

Profit = 3 - 1 = 2

Maximum Profit = 4
```

**Step 5: Price = 6**

```text
Current Price = 6

Profit = 6 - 1 = 5

Maximum Profit = 5
```

**Step 6: Price = 4**

```text
Current Price = 4

Profit = 4 - 1 = 3

Maximum Profit = 5
```

### Complete Dry Run

| Day | Price | Minimum Buy Price | Current Profit | Maximum Profit |
|---:|---:|---:|---:|---:|
| 0 | 7 | 7 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 2 | 5 | 1 | 4 | 4 |
| 3 | 3 | 1 | 2 | 4 |
| 4 | 6 | 1 | 5 | 5 |
| 5 | 4 | 1 | 3 | 5 |

<text color="success" weight="semibold">Final Maximum Profit = 5</text>

### Java Implementation

```java
public class BuySellStock {

    public static int maxProfit(int prices[]) {

        int buyPrice = Integer.MAX_VALUE;

        int maxProfit = 0;

        for (int i = 0; i < prices.length; i++) {

            // Find minimum buying price
            if (prices[i] < buyPrice) {

                buyPrice = prices[i];

            } else {

                // Calculate current profit
                int profit = prices[i] - buyPrice;

                // Update maximum profit
                maxProfit = Math.max(maxProfit, profit);
            }
        }

        return maxProfit;
    }

    public static void main(String[] args) {

        int prices[] = {7, 1, 5, 3, 6, 4};

        System.out.println("Maximum Profit: " +
                           maxProfit(prices));
    }
}
```

**Output:**

```text
Maximum Profit: 5
```

---

## 4. Understanding the Most Important Logic

### A. Why initialize `buyPrice` with Integer.MAX_VALUE?

```java
int buyPrice = Integer.MAX_VALUE;
```

We want to find the smallest stock price.

By initializing it with the largest possible integer, the first array element will always be smaller and will update `buyPrice`.

### B. Why update buying price?

```java
if (prices[i] < buyPrice) {
    buyPrice = prices[i];
}
```

Because buying at a lower price creates the possibility of earning more profit later.

### C. Why calculate profit in the else block?

```java
int profit = prices[i] - buyPrice;
```

When the current price is not lower than the minimum buying price, we can calculate a valid non-negative profit.

The minimum buying price was encountered on an earlier day, so buying always happens before selling.

### D. Why use Math.max()?

```java
maxProfit = Math.max(maxProfit, profit);
```

It compares the current profit with the maximum profit found so far and keeps the larger one.

---

## 5. Important Edge Cases

### Case 1: Prices Always Decrease

```java
int prices[] = {7, 6, 4, 3, 1};
```

No profitable transaction is possible.

Output:

```text
0
```

### Case 2: Prices Always Increase

```java
int prices[] = {1, 2, 3, 4, 5};
```

Buy at `1`, sell at `5`.

Output:

```text
4
```

### Case 3: Only One Element

```java
int prices[] = {5};
```

There is no future day to sell.

Output:

```text
0
```

### Case 4: Empty Array

```java
int prices[] = {};
```

Output:

```text
0
```

The optimized implementation safely handles these cases because `maxProfit` starts at zero and the loop simply does not execute when the array is empty.

---

## 6. Brute Force vs Optimized Approach

| Feature | Brute Force | Optimized |
|---|---|---|
| Technique | Nested Loops | Single Traversal |
| Time Complexity | O(n²) | O(n) |
| Auxiliary Space | O(1) | O(1) |
| Main Idea | Check all transactions | Maintain minimum price |
| Efficiency | Slower | Faster |

### Performance Difference

For an array containing 10,000 elements:

- Brute Force may perform approximately 50 million buying-selling comparisons.
- Optimized approach performs only 10,000 iterations.

This is why optimizing from O(n²) to O(n) matters.

---

## 7. Famous Interview Traps

1. **Buying and selling on the same day:** Not allowed. The selling day must be in the future.
2. **Negative profit:** Never return negative profit. Return `0` if no profitable transaction exists.
3. **Minimum price:** Always maintain the minimum price encountered so far, not the minimum price of the entire array.
4. **Traversal order:** Calculate profit using the minimum price from previous days.
5. **Multiple transactions:** This problem allows only one buy and one sell. It is different from Stock II, where multiple transactions are allowed.
6. **Empty array:** Handle it safely without accessing `prices[0]`.

---

## 8. Quick Revision Summary

| Concept | Remember |
|---|---|
| Problem | Maximize stock profit |
| Buying Price | Minimum price encountered so far |
| Selling Price | Current day's price |
| Profit Formula | `sellingPrice - buyingPrice` |
| Brute Force | O(n²) |
| Optimized | O(n) |
| Auxiliary Space | O(1) |
| No Profit | Return 0 |

### Most Important Logic

```java
buyPrice = Math.min(buyPrice, prices[i]);

int profit = prices[i] - buyPrice;

maxProfit = Math.max(maxProfit, profit);
```

The above is a compact way to express the logic, but remember that the minimum price must represent a valid earlier buying day when calculating profit. In a complete implementation, the comparison and update order should preserve that condition.

**Final DSA Takeaway:** This problem teaches you to maintain the minimum value seen so far and use it to calculate the best result at every step. This pattern is useful in many array optimization problems.