# Java `PriorityQueue` — Complete Architectural & Practical Guide

The `PriorityQueue` class in `java.util` (introduced in **Java 1.5**) is an **unbounded priority heap** implementation of the `Queue` interface. Unlike standard FIFO queues (`LinkedList`, `ArrayDeque`) where elements leave in strict insertion order, a `PriorityQueue` orders elements according to their **natural ordering** (`Comparable`) or a custom **`Comparator`**, ensuring that the **highest-priority (smallest) element** is always at the head of the queue.

---

## 1. Class Hierarchy & Core Interfaces

`PriorityQueue` extends `AbstractQueue` and implements `Queue` and `Serializable`. Crucially, it does **not** implement `List`, `Deque`, or `SortedSet`.

```mermaid
classDiagram
    class Iterable~E~ {
        <<interface>>
    }
    class Collection~E~ {
        <<interface>>
    }
    class Queue~E~ {
        <<interface>>
    }
    class AbstractCollection~E~ {
        <<abstract>>
    }
    class AbstractQueue~E~ {
        <<abstract>>
    }
    class Serializable {
        <<marker interface>>
    }
    class PriorityQueue~E~ {
        -transient Object[] queue
        -int size
        -Comparator~? super E~ comparator
        -transient int modCount
    }

    Iterable <|-- Collection
    Collection <|-- Queue
    Collection <|.. AbstractCollection
    AbstractCollection <|-- AbstractQueue
    Queue <|.. AbstractQueue
    AbstractQueue <|-- PriorityQueue
    Serializable <|.. PriorityQueue
```

### Fundamental Rules & Constraints:
1. **Default Min-Heap:** By default, Java's `PriorityQueue` is a **Min-Heap**—the *minimum* element (according to `compareTo` or `compare`) sits at index `0` (the head).
2. **No `null` Elements:** Inserting `null` throws a `NullPointerException` because elements must be compared against one another.
3. **Must Be Comparable:** Elements must either implement `Comparable<E>` or be paired with a `Comparator<E>` passed to the constructor; otherwise, inserting the second element throws a `ClassCastException`.
4. **Partial Ordering (Not Globally Sorted):** Only the head (`queue[0]`) is guaranteed to be the smallest element. Iterating over a `PriorityQueue` with `iterator()` or printing it does **not** yield elements in sorted order—only repeated calls to `poll()` extract elements in sorted order.
5. **Not Thread-Safe:** Uses fail-fast iterators (`modCount`). For multi-threaded environments, use `java.util.concurrent.PriorityBlockingQueue`.

---

## 2. Internal Architecture: Binary Min-Heap in a Flat Array

Under the hood, `PriorityQueue` is backed by a **Balanced Binary Heap** stored compactly inside a standard resizable `Object[] queue` array—requiring **zero** `Node` wrapper objects or left/right child pointers.

```java
// Internal fields inside java.util.PriorityQueue
transient Object[] queue;                 // Balanced binary heap array
int size;                                 // Number of elements currently in the heap
private final Comparator<? super E> comparator; // Null if using natural ordering
transient int modCount;                   // Structural modification counter
```

### Tree-to-Array Index Mapping Formulas

Because a binary heap is a **Complete Binary Tree** (every level is completely filled except possibly the last, which fills from left to right), parent-child relationships are computed via simple integer arithmetic for any node at index $i$:

| Relationship | Formula | Bitwise Equivalent | Example ($i = 2$) |
| :--- | :--- | :--- | :--- |
| **Parent Index** | $\lfloor (i - 1) / 2 \rfloor$ | `(i - 1) >>> 1` | `(2 - 1) >>> 1` = **`0`** |
| **Left Child Index** | $2i + 1$ | `(i << 1) + 1` | `(2 << 1) + 1` = **`5`** |
| **Right Child Index** | $2i + 2$ | `(i << 1) + 2` | `(2 << 1) + 2` = **`6`** |

### Visualizing the Logical Tree vs. Physical `Object[]` Array

Consider the Min-Heap containing `[10, 15, 20, 30, 25, 40, 50]`:

```mermaid
flowchart TB
    subgraph Tree["Logical Complete Binary Min-Heap (Parent <= Children)"]
        direction TB
        N0["[0]: 10 (Head / Min)"]
        N1["[1]: 15"]
        N2["[2]: 20"]
        N3["[3]: 30"]
        N4["[4]: 25"]
        N5["[5]: 40"]
        N6["[6]: 50"]

        N0 --> N1
        N0 --> N2
        N1 --> N3
        N1 --> N4
        N2 --> N5
        N2 --> N6
    end

    subgraph Array["Physical Heap Memory: Object[] queue (Default Initial Capacity = 11)"]
        direction LR
        A0["[0]: 10"] --- A1["[1]: 15"] --- A2["[2]: 20"] --- A3["[3]: 30"] --- A4["[4]: 25"] --- A5["[5]: 40"] --- A6["[6]: 50"] --- A7["[7..10]: null"]
    end

    Tree ==>|Level-Order Mapping| Array
```

> **Heap Invariant:** For every node $i > 0$, $\text{queue}[\text{parent}(i)] \le \text{queue}[i]$. Notice that `[30]` (index 3) is greater than `[25]` (index 4)—siblings have **no** ordering relationship with each other!

---

## 3. Core Heap Algorithms: `siftUp` & `siftDown`

Maintaining the heap property during insertions and deletions relies on two logarithmic $O(\log n)$ operations:

### A. Insertion: `offer(E e)` / `add(E e)` $\rightarrow$ `siftUp()`

1. Place the new element at the next available leaf slot (`index = size`).
2. Compare it with its parent at `(k - 1) >>> 1`.
3. If the new element is **smaller** than its parent, swap them (bubble up).
4. Repeat until it reaches the root (`index == 0`) or its parent is smaller or equal.

```mermaid
flowchart LR
    subgraph Step1["1. Append '12' at Leaf [7]"]
        direction TB
        S1_0["[0]: 10"] --> S1_1["[1]: 15"]
        S1_1 --> S1_3["[3]: 30"]
        S1_3 -.->|New Leaf| S1_7["[7]: 12"]
    end

    subgraph Step2["2. Swap with Parent [3] (12 < 30)"]
        direction TB
        S2_0["[0]: 10"] --> S2_1["[1]: 15"]
        S2_1 --> S2_3["[3]: 12"]
        S2_3 --> S2_7["[7]: 30"]
    end

    subgraph Step3["3. Swap with Parent [1] (12 < 15), Stop (12 > 10)"]
        direction TB
        S3_0["[0]: 10"] --> S3_1["[1]: 12"]
        S3_1 --> S3_3["[3]: 15"]
        S3_3 --> S3_7["[7]: 30"]
    end

    Step1 ==>|siftUp| Step2 ==>|siftUp| Step3
```

### B. Extraction: `poll()` / `remove()` $\rightarrow$ `siftDown()`

1. Save `queue[0]` (the minimum element) to return later.
2. Move the **last leaf element** (`queue[--size]`) into the root slot `queue[0]`, and null out the old leaf slot.
3. Compare the moved element with its **smaller child** (`left` vs. `right`).
4. If the element is **larger** than its smaller child, swap them (sink down).
5. Repeat until it reaches a leaf or is smaller than both children.

```mermaid
flowchart LR
    subgraph P1["1. Remove Root [0] ('10'), Move Last Leaf ('50') to [0]"]
        direction TB
        A0["[0]: 50 (Sinking)"] --> A1["[1]: 15"]
        A0 --> A2["[2]: 20"]
        A1 --> A3["[3]: 30"]
        A1 --> A4["[4]: 25"]
    end

    subgraph P2["2. Swap [0] with Smaller Child [1] (15 < 20)"]
        direction TB
        B0["[0]: 15"] --> B1["[1]: 50 (Sinking)"]
        B0 --> B2["[2]: 20"]
        B1 --> B3["[3]: 30"]
        B1 --> B4["[4]: 25"]
    end

    subgraph P3["3. Swap [1] with Smaller Child [4] (25 < 30)"]
        direction TB
        C0["[0]: 15"] --> C1["[1]: 25"]
        C0 --> C2["[2]: 20"]
        C1 --> C3["[3]: 30"]
        C1 --> C4["[4]: 50 (Settled)"]
    end

    P1 ==>|siftDown| P2 ==>|siftDown| P3
```

---

## 4. Dynamic Resizing & $O(n)$ Bulk Heapification (`heapify`)

### Dynamic Growth Formula (`grow()`)
* **Default Initial Capacity:** **`11`** (unlike `ArrayList`'s `10` or `ArrayDeque`'s `16`).
* **Growth Policy:**
  * If `oldCapacity < 64`: **Doubles** (`newCapacity = oldCapacity + oldCapacity + 2`, i.e., `2x + 2`).
  * If `oldCapacity >= 64`: **Grows by 50%** (`newCapacity = oldCapacity + (oldCapacity >> 1)`, i.e., `1.5x`).

### Floyd's $O(n)$ Heapify Optimization
If you construct a `PriorityQueue` from an existing `Collection` (`new PriorityQueue<>(collection)`), Java does **not** insert elements one by one (which would take $O(n \log n)$). Instead, it copies all $n$ elements into `queue[]` and runs **Floyd's bottom-up `heapify()`** starting from the last non-leaf node `(size >>> 1) - 1` down to `0`, building a valid heap in strict **$O(n)$ linear time**!

---

## 5. Time & Space Complexity Analysis

| Operation | Method Signature | Time Complexity | Explanation |
| :--- | :--- | :--- | :--- |
| **Peek Minimum / Head** | `peek()`, `element()` | $O(1)$ | Direct read of `queue[0]`. |
| **Insert Element** | `offer(E e)`, `add(E e)` | $O(\log n)$ | Appends at leaf and runs `siftUp` along tree height $\log_2 n$. |
| **Remove Minimum / Head** | `poll()`, `remove()` | $O(\log n)$ | Replaces `queue[0]` with last leaf and runs `siftDown` ($\le \log_2 n$ swaps). |
| **Build from Collection** | `new PriorityQueue<>(c)` | $O(n)$ | Uses Floyd's bottom-up `heapify()` algorithm. |
| **Remove Arbitrary Object** | `remove(Object o)` | $O(n)$ | $O(n)$ linear scan to find `o` + $O(\log n)$ `siftDown`/`siftUp` to restore heap. |
| **Check Membership** | `contains(Object o)` | $O(n)$ | Unsorted array layout requires linear scan from `0` to `size - 1`. |
| **Space Complexity** | — | $O(n)$ | Contiguous `Object[]` references (no per-node pointer overhead). |

---

## 6. Constructors & Custom Ordering (`Comparable` vs. `Comparator`)

### All 7 Standard Constructors in `PriorityQueue`
1. `new PriorityQueue<>()`: Default capacity (`11`), natural ordering (`Comparable`).
2. `new PriorityQueue<>(int initialCapacity)`: Custom initial capacity, natural ordering.
3. `new PriorityQueue<>(Comparator<? super E> comparator)`: Default capacity (`11`), custom ordering.
4. `new PriorityQueue<>(int initialCapacity, Comparator<? super E> comparator)`: Custom capacity & custom ordering.
5. `new PriorityQueue<>(Collection<? extends E> c)`: Bulk builds heap in $O(n)$ time.
6. `new PriorityQueue<>(PriorityQueue<? extends E> c)`: Copies elements and comparator in $O(n)$ time (skips `heapify` since already valid).
7. `new PriorityQueue<>(SortedSet<? extends E> c)`: Copies elements and comparator in $O(n)$ time.

### Turning a Min-Heap into a Max-Heap or Custom Priority Queue

```java
// 1. Default Min-Heap (Smallest integer at head)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// 2. Max-Heap using built-in reverseOrder() (Largest integer at head)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// 3. Max-Heap using Lambda (Watch out for integer overflow: prefer Integer.compare!)
PriorityQueue<Integer> safeMaxHeap = new PriorityQueue<>((a, b) -> Integer.compare(b, a));

// 4. Multi-field Custom Object Ordering (Sort by priority ASC, then name ASC)
record Task(String name, int priority) {}
PriorityQueue<Task> taskQueue = new PriorityQueue<>(
    Comparator.comparingInt(Task::priority)
              .thenComparing(Task::name)
);
```

---

## 7. Complete Catalog of Methods & Java Code Examples

### Summary of Core Methods
* **Insertion:** `offer(E e)` / `add(E e)` (identical behavior since `PriorityQueue` is unbounded).
* **Inspection:** `peek()` (returns `null` if empty) vs. `element()` (throws `NoSuchElementException` if empty).
* **Extraction:** `poll()` (returns `null` if empty) vs. `remove()` (throws `NoSuchElementException` if empty).
* **Arbitrary Removal & Search:** `remove(Object o)`, `removeIf(Predicate)`, `contains(Object o)`, `size()`, `isEmpty()`, `clear()`, `toArray()`.

### Comprehensive Java Implementation Example

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class PriorityQueueMastery {

    record SupportTicket(String id, int severity, long createdAt) {}

    public static void main(String[] args) {
        // ============================================================
        // 1. MIN-HEAP & O(N) BULK HEAPIFY
        // ============================================================
        List<Integer> rawNumbers = Arrays.asList(42, 15, 8, 99, 23, 4);
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(rawNumbers); // O(n) heapify!

        System.out.println("Peek Min (O(1)): " + minHeap.peek()); // 4
        System.out.print("Draining Min-Heap in sorted order: ");
        while (!minHeap.isEmpty()) {
            System.out.print(minHeap.poll() + " "); // 4 8 15 23 42 99
        }
        System.out.println();

        // ============================================================
        // 2. MAX-HEAP (TOP-K ELEMENTS PATTERN)
        // ============================================================
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.offer(10);
        maxHeap.offer(50);
        maxHeap.offer(30);
        System.out.println("\nMax-Heap Head: " + maxHeap.poll()); // 50

        // ============================================================
        // 3. CUSTOM OBJECTS WITH MULTI-LEVEL COMPARATOR
        // ============================================================
        // Lower severity number = higher urgency; break ties by earliest timestamp
        Comparator<SupportTicket> ticketOrder = Comparator
                .comparingInt(SupportTicket::severity)
                .thenComparingLong(SupportTicket::createdAt);

        PriorityQueue<SupportTicket> triageQueue = new PriorityQueue<>(ticketOrder);
        triageQueue.offer(new SupportTicket("T-101", 2, 1005L));
        triageQueue.offer(new SupportTicket("T-102", 1, 1010L));
        triageQueue.offer(new SupportTicket("T-103", 1, 1002L)); // Wins tie-breaker!
        triageQueue.offer(new SupportTicket("T-104", 3, 1000L));

        System.out.println("\nProcessing Support Tickets by Priority:");
        while (!triageQueue.isEmpty()) {
            System.out.println(" -> " + triageQueue.poll());
        }
        // Output order: T-103 (sev 1, t=1002) -> T-102 (sev 1, t=1010) -> T-101 -> T-104
    }
}
```

---

## 8. `PriorityQueue` vs. `TreeSet` vs. `ArrayDeque`

| Feature | `PriorityQueue` | `TreeSet` | `ArrayDeque` |
| :--- | :--- | :--- | :--- |
| **Underlying Structure** | Binary Heap (`Object[]` array) | Red-Black Balanced BST | Circular `Object[]` array |
| **Ordering Guarantee** | **Partial** (only head is guaranteed min/max) | **Total** (all elements strictly sorted) | **FIFO / LIFO** (insertion order) |
| **Duplicate Elements** | **Allowed** | **Not Allowed** (Set semantics) | **Allowed** |
| **Insert (`offer` / `add`)** | $O(\log n)$ | $O(\log n)$ | $O(1)$ *(Amortized)* |
| **Access Min / Max** | $O(1)$ (`peek()`) | $O(\log n)$ (`first()` / `last()`) | $O(1)$ (ends only, unsorted) |
| **Remove Min / Max** | $O(\log n)$ (`poll()`) | $O(\log n)$ (`pollFirst()` / `pollLast()`) | $O(1)$ (ends only) |
| **Search (`contains`)** | $O(n)$ | $O(\log n)$ | $O(n)$ |
| **Memory Overhead** | **Low** (flat array) | **High** (\~40 bytes per TreeMap Entry node) | **Low** (flat array) |

---

## 9. Critical Pitfalls & DSA Best Practices

1. **Never Mutate an Element's Priority Field While It Is Inside the Queue:**
   `PriorityQueue` only runs `siftUp`/`siftDown` during `offer()` and `poll()`. If you modify a field used by `compareTo()`/`compare()` on an object already inside the queue, the heap invariant silently breaks! To update an element's priority, you must **`remove(obj)` $\rightarrow$ mutate field $\rightarrow$ `offer(obj)`**.
2. **Do Not Use `(a, b) -> b - a` for Max-Heap Comparators:**
   Subtracting integers can cause **signed 32-bit integer overflow** (e.g., `Integer.MAX_VALUE - (-1)` wraps to negative, corrupting the heap). Always use `Comparator.reverseOrder()` or `(a, b) -> Integer.compare(b, a)`.
3. **Never Rely on `toString()` or `for-each` Iteration for Sorted Order:**
   Iterating directly over `pq` prints the underlying level-order heap array, **not** sorted elements. Always drain via `while (!pq.isEmpty()) pq.poll()` if you need sorted output.
4. **Classic DSA Interview Patterns Powered by `PriorityQueue`:**
   * **Top-K Elements:** Maintain a Min-Heap of fixed size $K$ to find the $K$ largest items in $O(N \log K)$ time and $O(K)$ space.
   * **Merge $K$ Sorted Lists / Arrays:** Push the head of each list into a Min-Heap ($O(N \log K)$).
   * **Dijkstra's Shortest Path & Prim's MST:** Extract the unvisited vertex with the minimum tentative distance in $O(\log V)$ time.
   * **Two-Heaps Median Finder:** Pair a `maxHeap` (lower half) with a `minHeap` (upper half) to compute streaming medians in $O(\log n)$ per insertion and $O(1)$ lookup.