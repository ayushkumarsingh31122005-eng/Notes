# Java `ArrayDeque` — Complete Architectural & Practical Guide

The `ArrayDeque` class (short for **Array Double-Ended Queue**) in `java.util` is a **resizable, circular-array** implementation of the `Deque` interface, introduced in **Java 6**. It allows constant-time $O(1)$ amortized insertion and removal from **both ends** (head and tail) without the node-allocation overhead of `LinkedList` or the legacy synchronization lock overhead of `Stack`.

## 1. Class Hierarchy & Core Interfaces

`ArrayDeque` extends `AbstractCollection` and implements `Deque` (which itself extends `Queue`), making it capable of acting as a **FIFO Queue**, a **LIFO Stack**, and a **Double-Ended Queue**.

```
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
    class Deque~E~ {
        <<interface>>
    }
    class AbstractCollection~E~ {
        <<abstract>>
    }
    class Cloneable {
        <<marker interface>>
    }
    class Serializable {
        <<marker interface>>
    }
    class ArrayDeque~E~ {
        -transient Object[] elements
        -transient int head
        -transient int tail
    }

    Iterable <|-- Collection
    Collection <|-- Queue
    Queue <|-- Deque
    Collection <|.. AbstractCollection
    AbstractCollection <|-- ArrayDeque
    Deque <|.. ArrayDeque
    Cloneable <|.. ArrayDeque
    Serializable <|.. ArrayDeque

```

### Key Architectural Traits:

1. **Does NOT implement `List`:** Unlike `ArrayList` or `LinkedList`, `ArrayDeque` has **no** positional index methods like `get(int index)` or `add(int index, E e)`.

2. **Prohibits `null` elements:** Attempting to insert `null` throws a `NullPointerException`. Because `null` is forbidden, methods like `poll()` and `peek()` can unambiguously return `null` to signal that the deque is empty.

3. **Not Thread-Safe:** Uses fail-fast iterators (`ConcurrentModificationException` if structurally modified outside the iterator during traversal).

## 2. Internal Architecture & Circular Buffer Mechanics

Unlike a standard array where index `0` is always the front, `ArrayDeque` treats its backing `Object[] elements` array as a **logical ring (circular buffer)** using two integer pointers:

* **`head`**: Index of the element at the front of the deque (the next element to be removed by `removeFirst()` / `pop()`).

* **`tail`**: Index at which the **next** element will be added at the back (via `addLast()` / `offer()`).

```
// Internal fields inside java.util.ArrayDeque
transient Object[] elements; // Backing circular array (length is always a Power of 2)
transient int head;          // Index of the front element
transient int tail;          // Index of the next available slot at the back

```

### Visualizing the Physical Array vs. Logical Circular Ring

Suppose an `ArrayDeque` of capacity `8` has had elements added and removed so that `head = 6` and `tail = 2`:

```
flowchart TB
    subgraph Physical["Physical Memory Layout: Object[] elements (Capacity = 8)"]
        direction LR
        I0["[0]: 'C'"]
        I1["[1]: 'D'"]
        I2["[2]: null\n(tail)"]
        I3["[3]: null"]
        I4["[4]: null"]
        I5["[5]: null"]
        I6["[6]: 'A'\n(head)"]
        I7["[7]: 'B'"]
    end

    subgraph Logical["Logical Circular Ring (Wrap-Around Order: A → B → C → D)"]
        direction LR
        H(("head = 6")) --> N6["[6] 'A'"]
        N6 --> N7["[7] 'B'"]
        N7 -.->|Wraps around to index 0| N0["[0] 'C'"]
        N0 --> N1["[1] 'D'"]
        N1 --> T(("tail = 2\n(Next free slot)"))
    end

    Physical ==> Logical

```

> **Why Wrap-Around Matters:** When elements are removed from the front (`head` moves forward), we do **not** shift remaining elements left (which would cost $O(n)$). Instead, `head` simply advances, and `tail` wraps around to index `0` when it hits the end of the array—achieving true $O(1)$ operations at both ends!

## 3. Power-of-Two Capacity & Bitwise Modulo Arithmetic

A signature engineering optimization in `ArrayDeque` is that its backing array capacity is **always a power of 2** (e.g., $8, 16, 32, 64, 128\dots$).

* **Default constructor (`new ArrayDeque<>()`):** Allocates an array of capacity **`16`** (or grows lazily to `16` in modern JDKs).

* **Custom capacity (`new ArrayDeque<>(numElements)`):** Rounds `numElements` up to the next strict power of 2 (e.g., passing `10` allocates capacity `16`; passing `16` allocates `32`).

### Why Power of 2? (Fast Bitwise Wrap-Around)

Normally, wrapping an index around a circular array of length $N$ requires the expensive division/modulo operator (`%`):

$$
\text{nextIndex} = (\text{index} + 1) \bmod N
$$

Because $N$ is guaranteed to be $2^k$, $N - 1$ is a bitmask of all `1`s (e.g., for $N = 16$, $N - 1 = 15 = \text{00001111}_2$). `ArrayDeque` replaces modulo with a single-cycle **Bitwise AND (`&`)**:

| Movement | Bitwise Formula | Example (Capacity $N = 8$, Mask $N - 1 = 7 = \text{111}_2$) | 
| ----- | ----- | ----- | 
| **Advance Forward (`+1`)** | `(index + 1) & (elements.length - 1)` | If `tail = 7`: `(7 + 1) & 7` $\rightarrow$ `8 & 7` = **`0`** (Wraps to start!) | 
| **Move Backward (`-1`)** | `(index - 1) & (elements.length - 1)` | If `head = 0`: `(0 - 1) & 7` $\rightarrow$ `-1 & 7` = **`7`** (Wraps to end!) | 

*(Note: In Java, `-1` in two's complement is `11111111...1111`, so `-1 & 7` cleanly evaluates to `7`—fixing standard `%` behavior where `-1 % 8` would yield `-1`!)*

## 4. Step-by-Step Operations & Dynamic Doubling (`doubleCapacity()`)

### A. Adding to Front vs. Adding to Back

* **`addFirst(e)`:** Decrements `head` first (`head = (head - 1) & mask`), then places `elements[head] = e`.

* **`addLast(e)`:** Places `elements[tail] = e` first, then increments `tail` (`tail = (tail + 1) & mask`).

```
flowchart LR
    subgraph AddFirst["addFirst('X')"]
        direction TB
        AF1["1. Decrement head:\nhead = (head - 1) & (len - 1)"] --> AF2["2. Store element:\nelements[head] = 'X'"]
    end

    subgraph AddLast["addLast('Y')"]
        direction TB
        AL1["1. Store element:\nelements[tail] = 'Y'"] --> AL2["2. Increment tail:\ntail = (tail + 1) & (len - 1)"]
    end

```

### B. Dynamic Resizing: Doubling Capacity (`2x` Growth)

The backing array is considered **full** the exact moment `head == tail` after an insertion. When this happens, `doubleCapacity()` allocates a new array of size **`2 * oldCapacity`** and unwraps the circular segments into a clean linear layout starting at index `0`:

```
flowchart TB
    subgraph Full["Step 1: Full Circular Array (Capacity = 8, head == tail == 3)"]
        direction LR
        F0["[0]: D"] --- F1["[1]: E"] --- F2["[2]: F"] --- F3["[3]: A\n(head & tail)"] --- F4["[4]: B"] --- F5["[5]: C"] --- F6["[6]: G"] --- F7["[7]: H"]
    end

    subgraph Copy["Step 2: Two System.arraycopy() Calls Unwrap the Ring"]
        direction LR
        C1["Copy right half [3..7] (A,B,C,G,H)\nto new array indices [0..4]"]
        C2["Copy left half [0..2] (D,E,F)\nto new array indices [5..7]"]
    end

    subgraph Resized["Step 3: Doubled Array (Capacity = 16, head = 0, tail = 8)"]
        direction LR
        R0["[0]: A\n(head)"] --- R1["[1]: B"] --- R2["[2]: C"] --- R3["[3]: G"] --- R4["[4]: H"] --- R5["[5]: D"] --- R6["[6]: E"] --- R7["[7]: F"] --- R8["[8..15]: null\n(tail = 8)"]
    end

    Full ==> Copy ==> Resized

```

## 5. Time & Space Complexity Analysis

| Operation | Method Signature | Average / Amortized | Worst Case | Explanation | 
| ----- | ----- | ----- | ----- | ----- | 
| **Insert at Head** | `addFirst(e)`, `offerFirst(e)`, `push(e)` | $O(1)$ | $O(n)$ | $O(1)$ bitwise decrement; $O(n)$ only when `doubleCapacity()` triggers. | 
| **Insert at Tail** | `addLast(e)`, `offerLast(e)`, `add(e)`, `offer(e)` | $O(1)$ | $O(n)$ | $O(1)$ bitwise increment; $O(n)$ only when `doubleCapacity()` triggers. | 
| **Remove at Head** | `removeFirst()`, `pollFirst()`, `pop()`, `poll()` | $O(1)$ | $O(1)$ | Sets `elements[head] = null` and advances `head`. Never shrinks array. | 
| **Remove at Tail** | `removeLast()`, `pollLast()` | $O(1)$ | $O(1)$ | Decrements `tail` and sets `elements[tail] = null`. | 
| **Inspect Head / Tail** | `getFirst()`, `peekFirst()`, `getLast()`, `peekLast()` | $O(1)$ | $O(1)$ | Direct array lookup at `head` or `(tail - 1) & mask`. | 
| **Remove Specific Object** | `remove(o)`, `removeFirstOccurrence(o)`, `removeLastOccurrence(o)` | $O(n)$ | $O(n)$ | Linear scan + shifts elements in the shorter circular half via `System.arraycopy`. | 
| **Search / Membership** | `contains(Object o)` | $O(n)$ | $O(n)$ | Linear scan from `head` to `tail`. | 
| **Space Complexity** | — | $O(n)$ | $O(n)$ | Contiguous `Object[]` references (no per-element wrapper node overhead). | 

## 6. Complete Catalog of `ArrayDeque` Methods

`ArrayDeque` provides dual sets of methods for every end-operation: one that **throws an exception** on failure/empty state, and one that **returns a special value (`null` or `false`)**.

### Summary Matrix: Head & Tail Deque Operations

| Operation | Head (First) — Throws Exception | Head (First) — Returns `null`/`false` | Tail (Last) — Throws Exception | Tail (Last) — Returns `null`/`false` | 
| ----- | ----- | ----- | ----- | ----- | 
| **Insert** | `addFirst(e)` | `offerFirst(e)` | `addLast(e)` / `add(e)` | `offerLast(e)` / `offer(e)` | 
| **Remove** | `removeFirst()` / `remove()` | `pollFirst()` / `poll()` | `removeLast()` | `pollLast()` | 
| **Examine** | `getFirst()` / `element()` | `peekFirst()` / `peek()` | `getLast()` | `peekLast()` | 

### Stack (LIFO), Search, Bulk & Iteration Methods

* **Stack Equivalents (Operate on `head`):**

  * `push(E e)` $\equiv$ `addFirst(e)`

  * `pop()` $\equiv$ `removeFirst()` *(throws `NoSuchElementException` if empty)*

  * `peek()` $\equiv$ `peekFirst()` *(returns `null` if empty)*

* **Search & Mid-Deque Removal:**

  * `contains(Object o)`: Checks if `o` exists in the deque ($O(n)$).

  * `remove(Object o)` / `removeFirstOccurrence(Object o)`: Removes first matching element starting from `head` ($O(n)$).

  * `removeLastOccurrence(Object o)`: Removes last matching element scanning backward from `tail` ($O(n)$).

  * `removeIf(Predicate<? super E> filter)`: Bulk single-pass conditional removal ($O(n)$).

* **Inspection & Conversion:**

  * `size()`, `isEmpty()`, `clear()`, `toArray()`, `toArray(T[] a)`, `clone()`.

* **Iterators:**

  * `iterator()`: Traverses from `head` to `tail`.

  * `descendingIterator()`: Traverses in reverse from `tail` to `head`.

## 7. Multi-Role Usage Patterns & Code Examples in Java

```
flowchart LR
    subgraph DequeMode["1. Double-Ended Queue (Deque)"]
        direction LR
        DF_IN["addFirst / offerFirst"] --> D_BOX["[ Head ... Tail ]"]
        D_BOX --> DF_OUT["removeFirst / pollFirst"]
        DL_IN["addLast / offerLast"] --> D_BOX
        D_BOX --> DL_OUT["removeLast / pollLast"]
    end

    subgraph QueueMode["2. FIFO Queue (BFS / Task Scheduling)"]
        direction LR
        Q_IN["offer(e) (Tail)"] --> Q_BOX["[ Head ... Tail ]"] --> Q_OUT["poll() (Head)"]
    end

    subgraph StackMode["3. LIFO Stack (DFS / Undo-Redo)"]
        direction LR
        S_IN["push(e) (Head)"] <--> S_BOX["[ Head ... Tail ]"]
        S_BOX --> S_OUT["pop() (Head)"]
    end

```

### Comprehensive Java Implementation Example

```
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Iterator;

public class ArrayDequeMastery {
    public static void main(String[] args) {
        // ============================================================
        // 1. DOUBLE-ENDED QUEUE (DEQUE) OPERATIONS
        // ============================================================
        Deque<String> deque = new ArrayDeque<>(); // Initial capacity = 16

        deque.addLast("Middle");        // [Middle]
        deque.addFirst("Front");        // [Front, Middle]
        deque.offerLast("Back");        // [Front, Middle, Back]
        deque.offerFirst("SuperFront"); // [SuperFront, Front, Middle, Back]

        System.out.println("Full Deque: " + deque);
        System.out.println("Peek First: " + deque.peekFirst()); // SuperFront
        System.out.println("Peek Last:  " + deque.peekLast());  // Back

        deque.pollFirst(); // Removes "SuperFront" -> [Front, Middle, Back]
        deque.pollLast();  // Removes "Back"       -> [Front, Middle]

        // ============================================================
        // 2. LIFO STACK MODE (Preferred over legacy java.util.Stack!)
        // ============================================================
        Deque<String> stack = new ArrayDeque<>();
        stack.push("Page 1: Home");
        stack.push("Page 2: Docs");
        stack.push("Page 3: API");

        System.out.println("\nTop of Stack (peek): " + stack.peek()); // Page 3: API
        System.out.println("Popped from Stack:   " + stack.pop());  // Page 3: API
        System.out.println("Remaining Stack:     " + stack);        // [Page 2: Docs, Page 1: Home]

        // ============================================================
        // 3. FIFO QUEUE MODE (Preferred over LinkedList for BFS!)
        // ============================================================
        Deque<Integer> bfsQueue = new ArrayDeque<>();
        bfsQueue.offer(101);
        bfsQueue.offer(102);
        bfsQueue.offer(103);

        System.out.print("\nBFS Processing Order: ");
        while (!bfsQueue.isEmpty()) {
            System.out.print(bfsQueue.poll() + " "); // 101 102 103
        }

        // ============================================================
        // 4. REVERSE ITERATION & OCCURRENCE REMOVAL
        // ============================================================
        Deque<String> logs = new ArrayDeque<>();
        logs.add("WARN");
        logs.add("INFO");
        logs.add("WARN");
        logs.add("ERROR");

        logs.removeLastOccurrence("WARN"); // Removes the second "WARN" -> [WARN, INFO, ERROR]

        System.out.print("\nReverse Traversal: ");
        Iterator<String> reverseIt = logs.descendingIterator();
        while (reverseIt.hasNext()) {
            System.out.print(reverseIt.next() + " "); // ERROR INFO WARN
        }
    }
}

```

## 8. `ArrayDeque` vs. `LinkedList` vs. `Stack`

| Feature | `ArrayDeque` | `LinkedList` | `java.util.Stack` (Legacy) | 
| ----- | ----- | ----- | ----- | 
| **Underlying Structure** | Circular `Object[]` array | Doubly-linked `Node` objects | Synchronized `Vector` (`Object[]`) | 
| **Thread Safety** | Not thread-safe (Fast) | Not thread-safe | Thread-safe (`synchronized` locks on every method — slow) | 
| **Memory Overhead** | **Minimal** (no node wrappers) | **High** (\~24 bytes per `Node`) | Low, but locked | 
| **CPU Cache Locality** | **Excellent** (contiguous memory) | **Poor** (scattered heap nodes) | Good | 
| **Allows `null` Elements?** | **No** (`NullPointerException`) | **Yes** | **Yes** | 
| **Indexed Access `get(i)`?** | **No** | **Yes** ($O(n)$) | **Yes** ($O(1)$) | 
| **Official Java Recommendation** | **Default choice for Stacks & Queues** | Only when mid-list `ListIterator` edits or `null`s are needed | **Deprecated in spirit** — never use in new code | 

## 9. Important Rules, Edge Cases & Best Practices

1. **Always Prefer `ArrayDeque` for Stacks and Queues:**
   The official Java documentation explicitly states: *"This class is likely to be faster than `Stack` when used as a stack, and faster than `LinkedList` when used as a queue."*

2. **Never Insert `null`:**
   Because `poll()` and `peek()` return `null` when the deque is empty, `ArrayDeque` strictly forbids `null` elements. If your queue must hold `null`s, use `LinkedList`.

3. **Capacity Never Shrinks Automatically:**
   Calling `poll()` or `clear()` sets array slots to `null` (preventing memory leaks) and resets `head = tail = 0`, **but** the allocated `Object[]` retains its peak capacity for the lifetime of the `ArrayDeque` instance.

4. **Watch Out for `equals()` and `hashCode()`:**
   `ArrayDeque` inherits `Object.equals()` and `Object.hashCode()` (reference equality), **not** content-based equality like `ArrayList` or `LinkedList`! Two `ArrayDeque` instances with identical elements will return `false` for `deque1.equals(deque2)`.

5. **Pre-size When Possible:**
   If you know you will push \~1,000 items (e.g., during graph BFS/DFS), initialize with `new ArrayDeque<>(1000)` (which allocates a 1024-slot power-of-two array immediately) to avoid intermediate `doubleCapacity()` array copies.