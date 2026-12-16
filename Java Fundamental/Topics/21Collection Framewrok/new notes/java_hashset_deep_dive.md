# Java `HashSet` — Complete Architectural & Practical Guide

The `HashSet` class in `java.util` (introduced in **Java 1.2**) is the most widely used implementation of the `Set` interface in the Java Collections Framework. It stores a collection of **unique elements** with **$O(1)$ average-time** complexity for `add`, `remove`, and `contains` operations, backed internally by a **`HashMap`** instance.

---

## 1. Class Hierarchy & Core Interfaces

`HashSet` extends `AbstractSet` and implements `Set`, `Cloneable`, and `Serializable`. Unlike `List` implementations (`ArrayList`, `LinkedList`), `HashSet` does **not** support index-based access (`get(int index)`).

```mermaid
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
    class AbstractCollection~E~ {
        <<abstract>>
    }
    class AbstractSet~E~ {
        <<abstract>>
    }
    class Cloneable {
        <<marker interface>>
    }
    class Serializable {
        <<marker interface>>
    }
    class HashSet~E~ {
        -transient HashMap~E, Object~ map
        -static final Object PRESENT
    }
    class LinkedHashSet~E~ {
        <<subclass>>
    }

    Iterable <|-- Collection
    Collection <|-- Set
    Collection <|.. AbstractCollection
    AbstractCollection <|-- AbstractSet
    Set <|.. AbstractSet
    AbstractSet <|-- HashSet
    HashSet <|-- LinkedHashSet
    Cloneable <|.. HashSet
    Serializable <|.. HashSet
```

### Key Characteristics of `HashSet`:
1. **No Duplicates Allowed:** Attempting to add an element that already exists (where `e1.equals(e2)` and `e1.hashCode() == e2.hashCode()`) leaves the set unchanged and returns `false`.
2. **Unordered Collection:** Does **not** maintain insertion order or sorted order. Elements are distributed across hash buckets based on their hash codes, and iteration order may even change after a rehash.
3. **Permits One `null` Element:** Since `HashMap` permits one `null` key (mapped to bucket `0`), `HashSet` allows a single `null` value.
4. **Not Thread-Safe:** Uses fail-fast iterators (`ConcurrentModificationException`). For concurrent sets, use `ConcurrentHashMap.newKeySet()` or `Collections.synchronizedSet(new HashSet<>())`.

---

## 2. Internal Architecture: How `HashSet` Wraps `HashMap` (Adapter Pattern)

One of the cleanest design patterns in the JDK is how `HashSet` avoids duplicating hashing logic. Inside `java.util.HashSet`, there is **no custom hash table array**—instead, `HashSet` wraps a `HashMap<E, Object>`:

* Every element added to the `HashSet` becomes a **Key** in the backing `HashMap`.
* Every key maps to a single shared static dummy object named **`PRESENT`** (`new Object()`), saving memory because no extra value objects are ever allocated!

```java
// Actual internal fields inside java.util.HashSet
private transient HashMap<E, Object> map;

// Dummy value associated with every Object in the backing Map
private static final Object PRESENT = new Object();

public HashSet() {
    map = new HashMap<>();
}

public boolean add(E e) {
    return map.put(e, PRESENT) == null;
}

public boolean remove(Object o) {
    return map.remove(o) == PRESENT;
}

public boolean contains(Object o) {
    return map.containsKey(o);
}
```

### Visualizing `HashSet` Memory & `PRESENT` Mapping

```mermaid
flowchart LR
    subgraph UserView["User's Logical HashSet<String>"]
        direction TB
        E1["'Java'"]
        E2["'Python'"]
        E3["'Rust'"]
    end

    subgraph InternalMap["Internal Backing HashMap<String, Object>"]
        direction TB
        K1["Key: 'Java'   | Value: ref"]
        K2["Key: 'Python' | Value: ref"]
        K3["Key: 'Rust'   | Value: ref"]
    end

    DUMMY(("Static Singleton\nPRESENT = new Object()\n(Single Heap Allocation)"))

    E1 ==> K1
    E2 ==> K2
    E3 ==> K3

    K1 --> DUMMY
    K2 --> DUMMY
    K3 --> DUMMY
```

### How `add(E e)` Detects Duplicates Under the Hood
Notice the return condition in `add(E e)`:
```java
return map.put(e, PRESENT) == null;
```
1. **If `e` is NOT in the set:** `map.put(e, PRESENT)` inserts the new entry and returns **`null`**. Thus `null == null` evaluates to **`true`**.
2. **If `e` IS already in the set:** `map.put(e, PRESENT)` overwrites the old `PRESENT` value with `PRESENT` and returns the **previous value (`PRESENT`)**. Since `PRESENT != null`, `add(e)` evaluates to **`false`**!

---

## 3. Constructors & Capacity Tuning

`HashSet` exposes **5 constructors**, directly mirroring `HashMap`'s capacity and load factor parameters:

1. **`new HashSet<>()`**: Default initial capacity **`16`**, default load factor **`0.75f`** (triggers resize when 12 elements are added).
2. **`new HashSet<>(int initialCapacity)`**: Custom initial capacity (rounded up to the next power of 2), default load factor `0.75f`.
3. **`new HashSet<>(int initialCapacity, float loadFactor)`**: Custom capacity and custom load factor.
4. **`new HashSet<>(Collection<? extends E> c)`**: Creates a set containing all unique elements from `c` (automatically strips duplicates in $O(n)$ time).
5. **`HashSet.newHashSet(int numElements)`** *(Java 19+)*: Factory method that pre-sizes the backing `HashMap` properly (`(int) Math.ceil(numElements / 0.75)`) so adding `numElements` never triggers a resize.

---

## 4. Time & Space Complexity Analysis

Because every `HashSet` method delegates directly to `HashMap`, its performance profile matches `HashMap` (including Java 8+ Red-Black treeification when a bucket reaches 8 colliding elements):

| Operation | Method Signature | Average Case | Worst Case (Java 8+) | Explanation |
| :--- | :--- | :---: | :---: | :--- |
| **Add Element** | `add(E e)` | $O(1)$ | $O(\log n)$ | Computes `hashCode()`, locates bucket, checks `equals()`. ($O(n)$ only during rehash). |
| **Remove Element** | `remove(Object o)` | $O(1)$ | $O(\log n)$ | Hashes `o`, locates bucket, unlinks `Node` or `TreeNode`. |
| **Check Membership** | `contains(Object o)` | $O(1)$ | $O(\log n)$ | Hashes `o` and inspects only its target bucket. |
| **Size / Empty Check** | `size()`, `isEmpty()` | $O(1)$ | $O(1)$ | Reads `map.size()` directly. |
| **Iteration** | `iterator()` / `for-each` | $O(N + n)$ | $O(N + n)$ | Must scan all $N$ buckets (capacity) plus $n$ elements (`size`). |
| **Clear Set** | `clear()` | $O(N)$ | $O(N)$ | Nulls out every slot in the backing `Node[]` table. |
| **Space Complexity** | — | $O(n)$ | $O(n)$ | Stores $n$ `HashMap.Node` objects + `Node[]` bucket array. |

> **Important Iteration Complexity Nuance:** Iterating over a `HashSet` takes **$O(\text{capacity} + \text{size})$**, **not** just $O(\text{size})$. If you create `new HashSet<>(100_000)` and add only `5` elements, iterating over it still scans all `131,072` empty buckets!

---

## 5. Mathematical Set Operations in Java

`HashSet` supports classic set theory operations using `Collection` bulk methods:

```mermaid
flowchart LR
    subgraph Union["1. Union (A ∪ B)"]
        U["setA.addAll(setB)\nAll unique items from both"]
    end

    subgraph Intersection["2. Intersection (A ∩ B)"]
        I["setA.retainAll(setB)\nOnly items present in BOTH"]
    end

    subgraph Difference["3. Difference (A - B)"]
        D["setA.removeAll(setB)\nItems in A but NOT in B"]
    end
```

### Complete Java Code Example (CRUD + Set Theory Operations)

```java
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class HashSetMastery {
    public static void main(String[] args) {
        // ============================================================
        // 1. DEDUPLICATING A LIST IN O(N) TIME
        // ============================================================
        List<String> rawTags = Arrays.asList("java", "spring", "java", "docker", "spring");
        Set<String> uniqueTags = new HashSet<>(rawTags);
        System.out.println("Unique Tags: " + uniqueTags); // [spring, java, docker]

        // ============================================================
        // 2. CORE CRUD & MEMBERSHIP OPERATIONS
        // ============================================================
        boolean addedFirst = uniqueTags.add("kubernetes"); // true
        boolean addedDup   = uniqueTags.add("java");       // false (already exists)
        System.out.println("Added 'kubernetes'? " + addedFirst + " | Added duplicate 'java'? " + addedDup);

        System.out.println("Contains 'docker'? " + uniqueTags.contains("docker")); // true O(1)
        uniqueTags.remove("spring"); // O(1)
        uniqueTags.add(null);        // Allowed once!

        // ============================================================
        // 3. MATHEMATICAL SET OPERATIONS (UNION, INTERSECTION, DIFFERENCE)
        // ============================================================
        Set<Integer> setA = new HashSet<>(Arrays.asList(1, 2, 3, 4));
        Set<Integer> setB = new HashSet<>(Arrays.asList(3, 4, 5, 6));

        // A. Union (A ∪ B) -> [1, 2, 3, 4, 5, 6]
        Set<Integer> union = new HashSet<>(setA);
        union.addAll(setB);
        System.out.println("\nUnion (A ∪ B):        " + union);

        // B. Intersection (A ∩ B) -> [3, 4]
        Set<Integer> intersection = new HashSet<>(setA);
        intersection.retainAll(setB);
        System.out.println("Intersection (A ∩ B): " + intersection);

        // C. Difference (A - B) -> [1, 2]
        Set<Integer> difference = new HashSet<>(setA);
        difference.removeAll(setB);
        System.out.println("Difference (A - B):   " + difference);
    }
}
```

---

## 6. `HashSet` vs. `LinkedHashSet` vs. `TreeSet`

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` |
| :--- | :--- | :--- | :--- |
| **Backing Data Structure** | `HashMap` (Hash Table) | `LinkedHashMap` (Hash Table + Doubly-Linked List) | `TreeMap` (Red-Black Balanced BST) |
| **Ordering Guarantee** | **None** (arbitrary hash order) | **Insertion Order** preserved | **Sorted Order** (`Comparable` / `Comparator`) |
| **`add` / `remove` / `contains`** | **$O(1)$** average | **$O(1)$** average | **$O(\log n)$** guaranteed |
| **`null` Elements Allowed?** | **Yes** (1 `null`) | **Yes** (1 `null`) | **No** (`NullPointerException` — cannot compare `null`) |
| **Memory Overhead** | **Lowest** | Medium (extra `before`/`after` pointers per entry) | High (extra `left`/`right`/`parent`/`color` per entry) |
| **Best Use Case** | Fast $O(1)$ uniqueness & lookup | Deduplication while preserving original order | Range queries (`subSet`, `floor`, `ceiling`) & sorted sets |

---

## 7. Critical Pitfalls & Best Practices

1. **Always Override Both `equals()` and `hashCode()` for Custom Objects:**
   If you store custom objects (e.g., `new Student(1, "Aarav")`) in a `HashSet` without overriding `hashCode()` and `equals()`, `HashSet` falls back to `Object`'s memory-address identity—allowing logically identical objects to be inserted as duplicates!
2. **Never Mutate Elements Stored Inside a `HashSet`:**
   Just like `HashMap` keys, mutating a field used in `hashCode()` after adding an object to a `HashSet` strands the object in the wrong bucket. Subsequent `.contains(obj)` and `.remove(obj)` calls will return `false`!
3. **Avoid Modifying a `HashSet` Inside a `for-each` Loop:**
   Calling `set.remove(x)` while iterating throws `ConcurrentModificationException`. Use `set.removeIf(predicate)` or `Iterator.remove()` instead.
4. **Creating Immutable Sets (Java 9+):**
   For fixed, read-only constant sets, prefer **`Set.of("A", "B", "C")`**—it uses compact open-addressed internal storage with zero `HashMap` wrapper overhead and guarantees thread-safe immutability.