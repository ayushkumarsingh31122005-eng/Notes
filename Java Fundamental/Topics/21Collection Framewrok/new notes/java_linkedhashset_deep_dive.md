# Java `LinkedHashSet` — Complete Architectural, Methods & Practical Guide

The `LinkedHashSet` class in `java.util` (introduced in **Java 1.4**, and upgraded to implement `SequencedSet` in **Java 21**) is a **Hash Table + Doubly-Linked List** implementation of the `Set` interface. It combines the $O(1)$ **average-time** lookup and duplicate-rejection of `HashSet` with the **predictable insertion-order iteration** of a `LinkedList`.

## 1. Class Hierarchy & Core Interfaces

`LinkedHashSet` is a direct subclass of `HashSet`. Starting in **Java 21**, it also implements `SequencedSet<E>` (which extends `SequencedCollection<E>` and `Set<E>`), adding first/last element access and reversed-view operations.

```
classDiagram
    class Iterable~E~ {
        <<interface>>
    }
    class Collection~E~ {
        <<interface>>
    }
    class Set~E~ {
        <<interface>>
    }
    class SequencedCollection~E~ {
        <<interface - Java 21+>>
        +reversed() SequencedCollection~E~
        +addFirst(E) void
        +addLast(E) void
        +getFirst() E
        +getLast() E
        +removeFirst() E
        +removeLast() E
    }
    class SequencedSet~E~ {
        <<interface - Java 21+>>
        +reversed() SequencedSet~E~
    }
    class AbstractSet~E~ {
        <<abstract>>
    }
    class HashSet~E~ {
        ~HashSet(int, float, boolean dummy)
    }
    class LinkedHashSet~E~ {
        <<concrete>>
    }

    Iterable <|-- Collection
    Collection <|-- Set
    Set <|-- SequencedSet
    Collection <|-- SequencedCollection
    SequencedCollection <|-- SequencedSet
    Set <|.. AbstractSet
    AbstractSet <|-- HashSet
    HashSet <|-- LinkedHashSet
    SequencedSet <|.. LinkedHashSet
```

### Core Characteristics of `LinkedHashSet`:

1. **Strict Insertion Order:** Elements always iterate in the exact order they were first inserted. Re-inserting an already-present duplicate element (`set.add(existing)`) does **not** move it to the end or alter its position.
2. **No Duplicates Allowed:** Enforces uniqueness via `hashCode()` and `equals()`.
3. **Permits One `null` Element:** Allows a single `null` value, preserving its insertion position just like any other element.
4. **Guaranteed $O(1)$ Average Performance:** `add`, `remove`, and `contains` execute in $O(1)$ average time—and unlike `HashSet`, iteration time depends only on actual `size` ($O(n)$), **not** total bucket `capacity` ($O(N + n)$)!
5. **Not Thread-Safe:** Uses fail-fast iterators (`ConcurrentModificationException`). For thread safety, wrap with `Collections.synchronizedSet(new LinkedHashSet<>())`.

## 2. Internal Architecture: How `LinkedHashSet` Wraps `LinkedHashMap`

Under the hood, `LinkedHashSet` contains almost zero custom logic—it delegates everything to its superclass `HashSet` using a package-private constructor that instantiates a **`LinkedHashMap<E, Object>`** instead of a `HashMap<E, Object>`!

```java
// Actual constructor inside java.util.HashSet (invoked by LinkedHashSet)
HashSet(int initialCapacity, float loadFactor, boolean dummy) {
    map = new LinkedHashMap<>(initialCapacity, loadFactor);
}
```

* Every element added to `LinkedHashSet` is stored as a **Key** inside `LinkedHashMap.Entry<E, Object>`, paired with the shared dummy singleton **`PRESENT = new Object()`**.
* Each `Entry` node participates in **two** structures simultaneously:
  1. **The Hash Bucket Chain (`next` pointer):** Resolves hash collisions in $O(1)$ average time.
  2. **The Global Doubly-Linked List (`before` and `after` pointers):** Links all entries from `head` (first inserted) to `tail` (last inserted).

```
flowchart TB
    subgraph BucketArray["Backing LinkedHashMap Bucket Table (O(1) Lookup)"]
        direction LR
        B0["Bucket [0]"]
        B1["Bucket [1]"]
        B2["Bucket [2]"]
    end

    subgraph DoublyLinked["Global Doubly-Linked List (Maintains Exact Insertion Order)"]
        direction LR
        HEAD(("head")) --> E1["Entry: 'Java'\nval: PRESENT"]
        E1 <-->|"before / after"| E2["Entry: 'Python'\nval: PRESENT"]
        E2 <-->|"before / after"| E3["Entry: 'Rust'\nval: PRESENT"]
        E3 <-- TAIL(("tail"))
    end

    B2 -->|hash('Java')| E1
    B0 -->|hash('Python')| E2
    B1 -->|hash('Rust')| E3
```

## 3. All `LinkedHashSet` Constructors & Factory Methods

`LinkedHashSet` provides **4 constructors** and **1 static factory method** (Java 19+):

```java
import java.util.Arrays;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public class LinkedHashSetConstructorsDemo {
    public static void main(String[] args) {
        // 1. Default Constructor: Initial capacity = 16, Load Factor = 0.75f
        Set<String> set1 = new LinkedHashSet<>();

        // 2. Initial Capacity Constructor: Rounded up to next power of 2 (20 -> 32)
        Set<String> set2 = new LinkedHashSet<>(20);

        // 3. Initial Capacity + Custom Load Factor Constructor
        Set<String> set3 = new LinkedHashSet<>(32, 0.80f);

        // 4. Collection Constructor: Deduplicates while preserving FIRST-SEEN order!
        List<String> rawLogs = Arrays.asList("Login", "Search", "Login", "Checkout", "Search");
        Set<String> uniqueFlow = new LinkedHashSet<>(rawLogs);
        System.out.println("Deduplicated flow: " + uniqueFlow); // [Login, Search, Checkout]

        // 5. Java 19+ Factory Method: Pre-sizes backing map to avoid resizing for 100 items
        Set<String> preSized = LinkedHashSet.newLinkedHashSet(100);
    }
}
```

## 4. Complete Catalog of Methods & Operations (With Java Code Examples)

### Category 1: Core Insertion, Lookup & Removal (`Set` Operations)

* `boolean add(E e)` — $O(1)$ avg: Appends `e` to the `tail` of the linked list if absent (`true`); does nothing and preserves original position if duplicate (`false`).
* `boolean contains(Object o)` — $O(1)$ avg: Checks membership via hash lookup.
* `boolean remove(Object o)` — $O(1)$ avg: Unlinks `o` from both its hash bucket and the doubly-linked list (`before`/`after`).
* `boolean removeIf(Predicate<? super E> filter)` — $O(n)$: Removes all elements matching a predicate in a single pass.

```java
LinkedHashSet<String> tags = new LinkedHashSet<>();

tags.add("java");
tags.add("spring");
tags.add("docker");
tags.add("java"); // Duplicate ignored — "java" stays at position 0!
System.out.println("Tags: " + tags); // [java, spring, docker]

tags.remove("spring"); // Unlinks "spring" in O(1)
tags.add("spring");    // Re-adding places "spring" at the END (tail)!
System.out.println("After remove & re-add: " + tags); // [java, docker, spring]
```

### Category 2: Set-Algebra Operations (`addAll`, `retainAll`, `removeAll`)

* `addAll(Collection<? extends E> c)` — **Union ($A \cup B$):** Appends new elements in `c`'s iteration order.
* `retainAll(Collection<?> c)` — **Intersection ($A \cap B$):** Keeps only elements present in `c`, preserving `this` set's insertion order.
* `removeAll(Collection<?> c)` — **Difference ($A - B$):** Removes all elements present in `c`.

```java
Set<Integer> a = new LinkedHashSet<>(Arrays.asList(10, 20, 30, 40));
Set<Integer> b = new LinkedHashSet<>(Arrays.asList(30, 40, 50, 60));

// Intersection (keeps 30, 40 in A's original order)
Set<Integer> intersection = new LinkedHashSet<>(a);
intersection.retainAll(b);
System.out.println("Intersection: " + intersection); // [30, 40]

// Union (10, 20, 30, 40, 50, 60)
Set<Integer> union = new LinkedHashSet<>(a);
union.addAll(b);
System.out.println("Union:        " + union);        // [10, 20, 30, 40, 50, 60]
```

### Category 3: Java 21+ `SequencedSet` Operations (Endpoints & Reverse View)

Starting in **Java 21**, `LinkedHashSet` supports direct $O(1)$ access and manipulation at both ends without needing external iterators:

* `E getFirst()` / `E getLast()`: Retrieves first or last element ($O(1)$).
* `E removeFirst()` / `E removeLast()`: Removes and returns first or last element ($O(1)$).
* `void addFirst(E e)` / `void addLast(E e)`: Inserts `e` at front/back—**if `e` already exists, it moves `e` to the front/back** ($O(1)$)!
* `SequencedSet<E> reversed()`: Returns a **live reverse-ordered view** in $O(1)$ time.

```java
LinkedHashSet<String> steps = new LinkedHashSet<>(Arrays.asList("Step1", "Step2", "Step3"));

System.out.println("First: " + steps.getFirst()); // Step1
System.out.println("Last:  " + steps.getLast());  // Step3

// Promote existing "Step3" to the very front in O(1)!
steps.addFirst("Step3");
System.out.println("After addFirst('Step3'): " + steps); // [Step3, Step1, Step2]

// Live reversed view in O(1)
System.out.println("Reversed view: " + steps.reversed()); // [Step2, Step1, Step3]
```

## 5. Time & Space Complexity Comparison (`HashSet` vs. `LinkedHashSet` vs. `TreeSet`)

| Feature / Operation | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| **Underlying Structure** | `HashMap` (Hash Table) | `LinkedHashMap` (Hash Table + Doubly-Linked List) | `TreeMap` (Red-Black Tree) |
| **Iteration Order** | Unordered / Arbitrary | **Insertion Order** | **Sorted Order** (`Comparable` / `Comparator`) |
| **`add` / `remove` / `contains`** | $O(1)$ average | $O(1)$ average | $O(\log n)$ guaranteed |
| **Full Iteration (`iterator()`)** | $O(N + n)$ *(scans empty buckets too)* | **$O(n)$** *(walks linked entries directly!)* | $O(n)$ |
| **Memory Overhead per Element** | **Lowest** (`Node`: ~32 bytes) | Medium (`Entry`: ~40 bytes — adds `before`/`after`) | Highest (`Entry`: ~40 bytes + no array packing) |
| **`null` Elements Allowed?** | Yes (1 `null`) | Yes (1 `null`) | **No** (`NullPointerException`) |

## 6. Real-World Use Cases & Best Practices

1. **Order-Preserving Deduplication:**
   Whenever you need to remove duplicates from a list, database result, or user input **without losing the original order**, pass it directly to `new ArrayList<>(new LinkedHashSet<>(inputList))`.
2. **Faster Iteration Over Sparse Sets:**
   Because `LinkedHashSet` iterates over its linked list of $n$ active elements rather than scanning all $N$ hash table buckets, iterating over a large, sparsely populated `LinkedHashSet` is actually **faster** than iterating over a `HashSet` of the same capacity.
3. **Always Implement `equals()` and `hashCode()` Properly:**
   Just like `HashSet`, custom objects stored in a `LinkedHashSet` must override both `equals()` and `hashCode()` and remain **immutable** while inside the set.