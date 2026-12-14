# 🌳 `TreeSet` and `Comparable` in Java — Complete Study Notes

> **Java Collections Framework Guide** • *Red-Black Tree Internals, Navigational Queries, Polymorphism & Custom `Comparable` Ordering*

---

## 1. Introduction & Intuition

**`TreeSet<E>`** (`java.util.TreeSet`) is a sorted set implementation in the Java Collections Framework that stores **unique elements in sorted order** and guarantees **$O(\log n)$** time complexity for basic operations (`add`, `remove`, and `contains`).

### Real-World Intuition
Think of `TreeSet` as a **self-sorting directory**:
* Whenever you insert a new item, it automatically finds its exact sorted position.
* If an equal item already exists, the duplicate is **ignored**.
* Because the internal tree stays balanced, searching, inserting, or finding nearest neighbors (`ceiling` / `floor`) narrows down the search space step-by-step in **$O(\log n)$** time.

### Why `TreeSet` Is Needed
* **`HashSet`** gives $O(1)$ average lookup and insertion, **but does not keep elements sorted** and cannot answer range or nearest-value queries.
* **`TreeSet`** keeps elements automatically sorted, prevents duplicates, and provides navigational queries (`ceiling`, `floor`, `first`, `last`, `headSet`, `tailSet`, `subSet`).

---

## 2. Class Hierarchy & Polymorphic References

`TreeSet<E>` extends `AbstractSet<E>` and implements `NavigableSet<E>`, which extends `SortedSet<E>`, `Set<E>`, and `Collection<E>`.

```mermaid
classDiagram
    Iterable <|-- Collection
    Collection <|-- Set
    Set <|-- SortedSet
    SortedSet <|-- NavigableSet
    Set <|.. AbstractSet
    AbstractSet <|-- TreeSet
```

### Reference Type Visibility
When you assign a `TreeSet` object to a supertype interface variable, the runtime object is still a `TreeSet`, **but** the compiler only lets you call methods declared on that interface:

| Reference Variable Type | Accessible Methods | Can Call `ceiling(55)` / `floor(55)`? |
| :--- | :--- | :--- |
| `Collection<Integer>` | `add`, `addAll`, `remove`, `contains`, `size`, `isEmpty`, `iterator` | ❌ No *(compile error)* |
| `Set<Integer>` | Same core methods as `Collection` with `Set` uniqueness contract | ❌ No *(compile error)* |
| `SortedSet<Integer>` | `Set` methods + `first()`, `last()`, `headSet()`, `tailSet()`, `subSet()`, `comparator()` | ❌ No *(compile error)* |
| `NavigableSet<Integer>` / `TreeSet<Integer>` | `SortedSet` methods + `ceiling()`, `floor()`, `higher()`, `lower()`, `descendingSet()`, `pollFirst()`, `pollLast()` | ✅ **Yes** |

---
![alt text](img/HasingTreeset.png)
## 3. `TreeSet` Constructors

| Constructor | Description |
| :--- | :--- |
| `new TreeSet<>()` | Creates an empty `TreeSet` sorted using elements' **natural ordering** (`Comparable`). |
| `new TreeSet<>(Comparator<? super E> comparator)` | Creates an empty `TreeSet` sorted according to a custom `Comparator`. |
| `new TreeSet<>(Collection<? extends E> c)` | Creates a `TreeSet` containing unique elements from `c` in natural sorted order. |
| `new TreeSet<>(SortedSet<E> s)` | Creates a `TreeSet` with the same elements and ordering as `s`. |

---

## 4. Internal Working & Key Clarifications

### How `TreeSet` Works Under the Hood
* **Red-Black Tree Backing (`TreeMap`):** Internally, `TreeSet<E>` wraps a `TreeMap<E, Object>` (a self-balancing **Red-Black Tree**), storing each element `e` as a key mapped to a shared dummy constant `PRESENT = new Object()`.
* **Guaranteed $O(\log n)$:** Red-Black tree rotations and recoloring keep tree height proportional to $\log_2 n$, preventing worst-case $O(n)$ skew.
* **Fail-Fast Iterators (`modCount`):** Modifying a `TreeSet` structurally during iteration outside `iterator.remove()` throws `ConcurrentModificationException`.

> **📌 Important Corrections & Clarifications:**
> 1. **Exact Tree Structure:** Java's `TreeSet` / `TreeMap` specifically uses a **Red-Black Tree** (not an unbalanced binary search tree or splay tree) to guarantee $O(\log n)$ operations.
> 2. **Exact Method Name (`ceiling` vs. `ceil`):** The method name in Java's `NavigableSet` / `TreeSet` API is **`ceiling(E e)`** (not `ceil`).
> 3. **Uniqueness via `compareTo` / `Comparator`:** Unlike `HashSet` (which uses `hashCode()` and `equals()`), `TreeSet` checks ordering and duplicates using **`compareTo(...) == 0`** (or `comparator.compare(...) == 0`).
> 4. **No `null` Elements:** Inserting `null` into a natural-order `TreeSet` throws **`NullPointerException`** because `null` cannot be compared.

---

## 5. Navigational Methods Reference

Assuming `ts` holds **`[10, 20, 25, 30, 40, 50, 70]`**:

| Method | Definition | Example | Result |
| :--- | :--- | :--- | :--- |
| **`ceiling(e)`** | Smallest element $\ge e$ *(or `null` if none)* | `ts.ceiling(40)` / `ts.ceiling(55)` | `40` / **`70`** |
| **`floor(e)`** | Greatest element $\le e$ *(or `null` if none)* | `ts.floor(55)` | **`50`** |
| **`higher(e)`** | Smallest element **strictly** $> e$ | `ts.higher(40)` | **`50`** |
| **`lower(e)`** | Greatest element **strictly** $< e$ | `ts.lower(40)` | **`30`** |
| **`first()`** | Lowest (first) element in the set | `ts.first()` | **`10`** |
| **`last()`** | Highest (last) element in the set | `ts.last()` | **`70`** |
| **`headSet(to)`** | View of elements strictly $< \text{to}$ | `ts.headSet(30)` | `[10, 20, 25]` |
| **`descendingSet()`** | Reverse-order view of the set | `ts.descendingSet()` | `[70, 50, 40, 30, 25, 20, 10]` |

---

## 6. The `Comparable<T>` Interface

Built-in types like `Integer`, `Double`, `Character`, and `String` already implement `Comparable`. When you create **your own class** and want to store its objects in a `TreeSet`, implement **`java.lang.Comparable<T>`**:

```java
public interface Comparable<T> {
    int compareTo(T other);
}
```

### Return Value Rules for `this.compareTo(other)`
* **Negative (`< 0`):** `this` comes **before** `other` *(goes left in ascending tree)*.
* **Zero (`== 0`):** `this` and `other` have equal ordering $\rightarrow$ **treated as a duplicate and rejected by `TreeSet`**.
* **Positive (`> 0`):** `this` comes **after** `other` *(goes right in ascending tree)*.

> **⚠️ Best Practice:** Always compare primitive numbers with `Integer.compare(this.id, other.id)` or `Double.compare(...)` instead of subtraction (`this.id - other.id`) to prevent integer overflow bugs.

---

## 7. Complete Java Implementation

```java
import java.util.Collection;
import java.util.List;
import java.util.NavigableSet;
import java.util.Set;
import java.util.SortedSet;
import java.util.TreeSet;

class Product implements Comparable<Product> {
    private final int sku;
    private final String name;

    Product(int sku, String name) {
        this.sku = sku;
        this.name = name;
    }

    @Override
    public int compareTo(Product other) {
        return Integer.compare(this.sku, other.sku);
    }

    @Override
    public String toString() {
        return sku + " (" + name + ")";
    }
}

public class TreeSetComparableNotesDemo {
    public static void main(String[] args) {
        // 1. Initialize with unsorted elements and duplicate 10
        NavigableSet<Integer> ts = new TreeSet<>(List.of(20, 30, 50, 70, 10, 40, 10));
        System.out.println("Initial sorted set: " + ts);

        // 2. Insert 25 -> placed automatically between 20 and 30
        ts.add(25);
        System.out.println("After adding 25:    " + ts);

        // 3. Navigational queries
        System.out.println("ceiling(40):        " + ts.ceiling(40));
        System.out.println("ceiling(55):        " + ts.ceiling(55));
        System.out.println("floor(55):          " + ts.floor(55));
        System.out.println("first / last:       " + ts.first() + " / " + ts.last());
        System.out.println("descendingSet:      " + ts.descendingSet());

        // 4. Polymorphic interface references
        Collection<Integer> asCollection = ts;
        SortedSet<Integer> asSortedSet = ts;
        System.out.println("Collection size:    " + asCollection.size());
        System.out.println("SortedSet head(30): " + asSortedSet.headSet(30));

        // 5. Custom Comparable objects in TreeSet
        Set<Product> catalog = new TreeSet<>();
        catalog.add(new Product(305, "Mechanical Keyboard"));
        catalog.add(new Product(101, "USB-C Hub"));
        catalog.add(new Product(204, "Wireless Mouse"));
        catalog.add(new Product(101, "Duplicate SKU")); // compareTo == 0 -> ignored
        System.out.println("Sorted catalog:     " + catalog);
    }
}
```

### Expected Output
```text
Initial sorted set: [10, 20, 30, 40, 50, 70]
After adding 25:    [10, 20, 25, 30, 40, 50, 70]
ceiling(40):        40
ceiling(55):        70
floor(55):          50
first / last:       10 / 70
descendingSet:      [70, 50, 40, 30, 25, 20, 10]
Collection size:    7
SortedSet head(30): [10, 20, 25]
Sorted catalog:     [101 (USB-C Hub), 204 (Wireless Mouse), 305 (Mechanical Keyboard)]
```

---

## 8. Step-by-Step Dry Run

| Step | Code Statement | Evaluation Details | Resulting Set State |
| :--- | :--- | :--- | :--- |
| **1** | `new TreeSet<>(List.of(20, 30, 50, 70, 10, 40, 10))` | Inserts unique integers in ascending Red-Black tree order; duplicate `10` is skipped | `[10, 20, 30, 40, 50, 70]` |
| **2** | `ts.add(25)` | Traverses `25 < 30` $\rightarrow$ `25 > 20`, inserts `25`, and rebalances | `[10, 20, 25, 30, 40, 50, 70]` |
| **3** | `ts.ceiling(40)` | Exact match `40` exists ($\ge 40$) | Returns `40` |
| **4** | `ts.ceiling(55)` | `55` is not present; nearest element $> 55$ is `70` | Returns `70` |
| **5** | `ts.floor(55)` | `55` is not present; nearest element $< 55$ is `50` | Returns `50` |
| **6** | `catalog.add(new Product(101, ...))` | `compareTo` with existing `101` returns `0` $\rightarrow$ rejected | `add()` returns `false` |

---

## 9. Common Pitfalls & Quick Practice

### ⚠️ Common Pitfalls
* **Adding objects that do not implement `Comparable` (without a `Comparator`):** Throws `ClassCastException` at runtime.
* **Adding `null` to a `TreeSet`:** Throws `NullPointerException`.
* **Calling `ceiling()` or `floor()` through a `Collection` or `SortedSet` reference:** Fails at compile time because those methods live on `NavigableSet` / `TreeSet`.

### 🎯 Quick Practice Questions
1. **What is the difference between `HashSet` and `TreeSet` in terms of ordering and time complexity?**
   * *Answer:* `HashSet` is unordered with $O(1)$ average operations; `TreeSet` maintains sorted order using a Red-Black tree with $O(\log n)$ guaranteed operations.
2. **Given `TreeSet` `[10, 20, 25, 30, 40, 50, 70]`, what do `ceiling(55)` and `floor(55)` return?**
   * *Answer:* `ceiling(55)` returns `70`, and `floor(55)` returns `50`.
3. **Why does `TreeSet` reject a second object when `compareTo()` returns `0`?**
   * *Answer:* `TreeSet` uses `compareTo() == 0` (or `Comparator.compare() == 0`) to test equivalence in the tree, enforcing the `Set` contract of no duplicate elements.