# Java `TreeSet` — Complete Architectural, Methods & Practical Guide

The `TreeSet` class in `java.util` (introduced in **Java 1.2**, enhanced with `NavigableSet` in **Java 1.6**) is a **self-balancing Red-Black Tree** implementation of the `NavigableSet` interface. Unlike `HashSet` (which is unordered) or `LinkedHashSet` (which preserves insertion order), `TreeSet` maintains all unique elements in **strictly sorted order**—either via their **natural ordering** (`Comparable`) or a custom **`Comparator`**—guaranteeing $O(\log n)$ time complexity for insertion, deletion, lookup, and range queries.

---

## 1. Class Hierarchy & Core Interfaces

`TreeSet` extends `AbstractSet` and sits at the top of Java's sorted set hierarchy by implementing `NavigableSet` (which extends `SortedSet` and `Set`).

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
    class SortedSet~E~ {
        <<interface>>
        +first() E
        +last() E
        +headSet(E) SortedSet~E~
        +tailSet(E) SortedSet~E~
        +subSet(E, E) SortedSet~E~
    }
    class NavigableSet~E~ {
        <<interface>>
        +lower(E) E
        +floor(E) E
        +ceiling(E) E
        +higher(E) E
        +pollFirst() E
        +pollLast() E
        +descendingSet() NavigableSet~E~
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
    class TreeSet~E~ {
        -transient NavigableMap~E, Object~ m
        -static final Object PRESENT
    }

    Iterable <|-- Collection
    Collection <|-- Set
    Set <|-- SortedSet
    SortedSet <|-- NavigableSet
    Collection <|.. AbstractCollection
    AbstractCollection <|-- AbstractSet
    Set <|.. AbstractSet
    AbstractSet <|-- TreeSet
    NavigableSet <|.. TreeSet
    Cloneable <|.. TreeSet
    Serializable <|.. TreeSet
```

### Core Characteristics & Rules of `TreeSet`:
1. **Strictly Sorted Order:** Elements are automatically sorted in ascending order (by default) on every insertion.
2. **No Duplicates Allowed:** Uniqueness is determined via **`compareTo()`** or **`compare()` returning `0`**, *not* `equals()`!
3. **Prohibits `null` Elements (Since Java 7):** Inserting `null` throws a `NullPointerException` because `null` cannot be compared against existing elements. *(Even if a custom `Comparator` handles `null`, `TreeSet` forbids `null` when using natural ordering, and standard `TreeMap` calls `compareTo` on the very first element).*
4. **Guaranteed $O(\log n)$ Operations:** Because the underlying tree is height-balanced, worst-case lookup, insertion, and deletion never degrade to $O(n)$.
5. **Not Thread-Safe:** Uses fail-fast iterators (`ConcurrentModificationException`). For concurrent sorted sets, use `java.util.concurrent.ConcurrentSkipListSet`.

---

## 2. Internal Architecture: `TreeMap` Adapter & Red-Black Tree

Just as `HashSet` is backed by a `HashMap`, **`TreeSet` is backed internally by a `TreeMap<E, Object>`** (`NavigableMap<E, Object> m`). Every element inserted into `TreeSet` is stored as a **Key** in the `TreeMap`, paired with a single shared static dummy object **`PRESENT = new Object()`**.

```java
// Actual internal fields inside java.util.TreeSet
private transient NavigableMap<E, Object> m;

// Dummy value associated with every Object in the backing Map
private static final Object PRESENT = new Object();

public TreeSet() {
    this(new TreeMap<>());
}

public boolean add(E e) {
    return m.put(e, PRESENT) == null;
}
```

### Red-Black Tree Structure & Balancing Rules

Under the hood, `TreeMap` stores elements in a **Red-Black Binary Search Tree** where each `Entry<E, Object>` node stores `key`, `value` (`PRESENT`), `left`, `right`, `parent`, and a boolean `color` (`RED` or `BLACK`).

```mermaid
flowchart TB
    subgraph RBT["Backing Red-Black Tree (Sorted In-Order: 10, 20, 30, 40, 50, 60, 70)"]
        direction TB
        N40(["[40] BLACK (Root)"])
        N20(["[20] RED"])
        N60(["[60] RED"])
        N10(["[10] BLACK"])
        N30(["[30] BLACK"])
        N50(["[50] BLACK"])
        N70(["[70] BLACK"])

        N40 --> N20
        N40 --> N60
        N20 --> N10
        N20 --> N30
        N60 --> N50
        N60 --> N70
    end

    style N40 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style N10 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style N30 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style N50 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style N70 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style N20 fill:#dc2626,color:#ffffff,stroke:#991b1b,stroke-width:2px
    style N60 fill:#dc2626,color:#ffffff,stroke:#991b1b,stroke-width:2px
```

#### The 5 Red-Black Tree Invariants (Why Height Stays $\le 2 \log_2(n + 1)$):
1. Every node is either **RED** or **BLACK**.
2. The **Root** is always **BLACK**.
3. Every leaf (`null` pointer) is considered **BLACK**.
4. **No Two Adjacent Reds:** If a node is RED, both of its children must be **BLACK**.
5. **Equal Black-Height:** Every path from a given node down to any of its descendant `null` leaves contains the **exact same number of BLACK nodes**.

Whenever an insertion (`add`) or deletion (`remove`) violates these rules, `TreeMap` restores balance in at most **2 to 3 tree rotations** (`rotateLeft` / `rotateRight`) and recolorings in $O(\log n)$ time.

---

## 3. All `TreeSet` Constructors Explained with Code

`TreeSet` provides **4 constructors**:

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.SortedSet;
import java.util.TreeSet;

public class TreeSetConstructorsDemo {
    public static void main(String[] args) {
        // 1. Default Constructor: Natural ordering (Elements MUST implement Comparable)
        TreeSet<Integer> naturalSet = new TreeSet<>();
        naturalSet.addAll(Arrays.asList(40, 10, 30, 20)); // Stored as [10, 20, 30, 40]

        // 2. Comparator Constructor: Custom sorting order (e.g., Descending order)
        TreeSet<Integer> descendingSet = new TreeSet<>(Comparator.reverseOrder());
        descendingSet.addAll(Arrays.asList(40, 10, 30, 20)); // Stored as [40, 30, 20, 10]

        // 3. Collection Constructor: Copies elements & sorts in O(n log n) time
        List<String> rawNames = Arrays.asList("Zara", "Aman", "Karan", "Aman");
        TreeSet<String> sortedNames = new TreeSet<>(rawNames); // [Aman, Karan, Zara]

        // 4. SortedSet Constructor: Copies elements & preserves existing Comparator in O(n) linear time!
        SortedSet<Integer> copiedSet = new TreeSet<>(descendingSet); // [40, 30, 20, 10]
    }
}
```

---

## 4. Complete Catalog of All `TreeSet` Methods & Operations (With Code Examples)

`TreeSet` exposes methods across **6 functional categories**, with `NavigableSet` proximity and range-view operations being its superpower.

### Category 1: Basic Insertion, Lookup & Removal (`Set` Operations)

* **`boolean add(E e)`** — $O(\log n)$: Inserts `e` in its sorted position if no element compares equal (`compareTo == 0`).
* **`boolean addAll(Collection<? extends E> c)`** — $O(m \log(n + m))$: Inserts all unique elements from `c` in sorted order.
* **`boolean contains(Object o)`** — $O(\log n)$: Binary tree search checking if an element with `compareTo == 0` exists.
* **`boolean remove(Object o)`** — $O(\log n)$: Removes the matching element and rebalances the Red-Black tree.
* **`int size()` / `boolean isEmpty()` / `void clear()`**: Standard size, emptiness check, and clearing operations.

```java
TreeSet<Integer> scores = new TreeSet<>();

scores.add(50);
scores.add(20);
scores.add(80);
scores.add(20); // Duplicate ignored (returns false)
System.out.println("Sorted Set: " + scores); // [20, 50, 80]

System.out.println("Contains 50? " + scores.contains(50)); // true  O(log n)
scores.remove(50);                                         // Removes 50 & rebalances O(log n)
System.out.println("After remove: " + scores);             // [20, 80]
```

### Category 2: Extremes & Endpoint Polling (`SortedSet` & `NavigableSet`)

* **`E first()`** — $O(\log n)$: Returns the lowest (first) element; throws `NoSuchElementException` if empty.
* **`E last()`** — $O(\log n)$: Returns the highest (last) element; throws `NoSuchElementException` if empty.
* **`E pollFirst()`** — $O(\log n)$: Retrieves **and removes** the lowest element; returns `null` if empty.
* **`E pollLast()`** — $O(\log n)$: Retrieves **and removes** the highest element; returns `null` if empty.

```java
TreeSet<Integer> nums = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));

System.out.println("Lowest (first):  " + nums.first());     // 10 (still in set)
System.out.println("Highest (last):  " + nums.last());      // 50 (still in set)

System.out.println("Pop Lowest:      " + nums.pollFirst()); // 10 (removed!)
System.out.println("Pop Highest:     " + nums.pollLast());  // 50 (removed!)
System.out.println("Remaining:       " + nums);             // [20, 30, 40]
```

### Category 3: Proximity / Neighbor Search Methods (`NavigableSet` Superpower)

Given a target value `e` (which does **not** even need to exist in the `TreeSet`), these four methods locate nearest neighbors in $O(\log n)$ time:

```mermaid
flowchart LR
    subgraph Scale["Sorted TreeSet: [ 10, 20, 30, 40, 50 ] — Query Target e = 30"]
        direction LR
        E10["10"] --- E20["20\nlower(30) = 20\n(< 30)"] --- E30["30 (Target)\nfloor(30) = 30 (<= 30)\nceiling(30) = 30 (>= 30)"] --- E40["40\nhigher(30) = 40\n(> 30)"] --- E50["50"]
    end
```

* **`E lower(E e)`** — $O(\log n)$: Greatest element **strictly less** than `e` ($< e$), or `null` if none.
* **`E floor(E e)`** — $O(\log n)$: Greatest element **less than or equal** to `e` ($\le e$), or `null` if none.
* **`E ceiling(E e)`** — $O(\log n)$: Least element **greater than or equal** to `e` ($\ge e$), or `null` if none.
* **`E higher(E e)`** — $O(\log n)$: Least element **strictly greater** than `e` ($> e$), or `null` if none.

```java
TreeSet<Integer> set = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));

// Case 1: Target EXISTS in the set (e = 30)
System.out.println("lower(30):   " + set.lower(30));   // 20 (strictly < 30)
System.out.println("floor(30):   " + set.floor(30));   // 30 (<= 30)
System.out.println("ceiling(30): " + set.ceiling(30)); // 30 (>= 30)
System.out.println("higher(30):  " + set.higher(30));  // 40 (strictly > 30)

// Case 2: Target DOES NOT EXIST in the set (e = 25)
System.out.println("floor(25):   " + set.floor(25));   // 20
System.out.println("ceiling(25): " + set.ceiling(25)); // 30

// Case 3: Out of bounds
System.out.println("lower(10):   " + set.lower(10));   // null
System.out.println("higher(50):  " + set.higher(50));  // null
```

### Category 4: Range Views (`subSet`, `headSet`, `tailSet`)

Range methods return a **live backed view** of a portion of the `TreeSet` in $O(\log n)$ time (without copying elements!). Any structural change made to the sub-view automatically modifies the original `TreeSet` (and vice versa), as long as inserted elements stay within the range bounds (otherwise `IllegalArgumentException` is thrown).

* **`NavigableSet<E> headSet(E toElement, boolean inclusive)`**: Elements $< \text{toElement}$ (or $\le$ if `inclusive == true`).
* **`NavigableSet<E> tailSet(E fromElement, boolean inclusive)`**: Elements $> \text{fromElement}$ (or $\ge$ if `inclusive == true`).
* **`NavigableSet<E> subSet(E fromElement, boolean fromInclusive, E toElement, boolean toInclusive)`**: Elements between `fromElement` and `toElement`.

```java
TreeSet<Integer> data = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50, 60));

// 1. headSet: Elements less than 30 (exclusive by default)
System.out.println("headSet(30, false): " + data.headSet(30, false)); // [10, 20]
System.out.println("headSet(30, true):  " + data.headSet(30, true));  // [10, 20, 30]

// 2. tailSet: Elements greater than or equal to 40 (inclusive by default)
System.out.println("tailSet(40, true):  " + data.tailSet(40, true));  // [40, 50, 60]
System.out.println("tailSet(40, false): " + data.tailSet(40, false)); // [50, 60]

// 3. subSet: Elements in range [20, 50)
NavigableSet<Integer> rangeView = data.subSet(20, true, 50, false);
System.out.println("subSet [20, 50):    " + rangeView);              // [20, 30, 40]

// Live View Mutation: Removing 30 from rangeView also removes it from 'data'!
rangeView.remove(30);
System.out.println("Original after subSet edit: " + data);            // [10, 20, 40, 50, 60]
```

### Category 5: Ascending & Descending Traversal (`iterator`, `descendingIterator`, `descendingSet`)

* **`Iterator<E> iterator()`**: Traverses elements in ascending order (in-order tree traversal) in $O(n)$ total time.
* **`Iterator<E> descendingIterator()`**: Traverses elements in reverse (descending) order in $O(n)$ total time.
* **`NavigableSet<E> descendingSet()`**: Returns a **live reverse-order view** of the entire set in $O(1)$ time!

```java
TreeSet<String> ranks = new TreeSet<>(Arrays.asList("Bronze", "Silver", "Gold", "Platinum"));
// Ascending natural order: [Bronze, Gold, Platinum, Silver]

// 1. Reverse View in O(1)
NavigableSet<String> reversedView = ranks.descendingSet();
System.out.println("Descending View: " + reversedView); // [Silver, Platinum, Gold, Bronze]

// 2. Reverse Iterator
System.out.print("Reverse Loop: ");
Iterator<String> descIt = ranks.descendingIterator();
while (descIt.hasNext()) {
    System.out.print(descIt.next() + " "); // Silver Platinum Gold Bronze
}
```

### Category 6: Custom Object Sorting (`Comparable` vs. `Comparator`)

When storing custom objects in a `TreeSet`, you **must** define how two objects are compared; otherwise, `TreeSet.add()` throws a **`ClassCastException`**.

```java
import java.util.Comparator;
import java.util.TreeSet;

record Player(String name, int rating) {}

public class CustomTreeSetDemo {
    public static void main(String[] args) {
        // Sort by rating DESCENDING, then break ties by name ASCENDING
        Comparator<Player> leaderboardOrder = Comparator
                .comparingInt(Player::rating).reversed()
                .thenComparing(Player::name);

        TreeSet<Player> leaderboard = new TreeSet<>(leaderboardOrder);
        leaderboard.add(new Player("Aarav", 2100));
        leaderboard.add(new Player("Diya", 2450));
        leaderboard.add(new Player("Kabir", 2100)); // Kept because name breaks rating tie!
        leaderboard.add(new Player("Diya", 2450));  // Rejected because compare() == 0!

        leaderboard.forEach(p -> System.out.println(p.name() + " -> " + p.rating()));
        // Output:
        // Diya -> 2450
        // Aarav -> 2100
        // Kabir -> 2100
    }
}
```

---

## 5. Time & Space Complexity Summary Matrix

| Operation | Method Signature | Time Complexity | Explanation |
| :--- | :--- | :---: | :--- |
| **Insert Element** | `add(E e)` | $O(\log n)$ | Binary search to leaf + at most 2 Red-Black rotations. |
| **Remove Element** | `remove(Object o)` | $O(\log n)$ | Tree search + successor swap + at most 3 rotations. |
| **Search / Membership** | `contains(Object o)` | $O(\log n)$ | Traverses tree height $h \le 2\log_2(n+1)$. |
| **First / Last Element** | `first()`, `last()` | $O(\log n)$ | Walks down leftmost or rightmost branch from root. |
| **Poll First / Last** | `pollFirst()`, `pollLast()` | $O(\log n)$ | Finds extreme node, unlinks it, and rebalances tree. |
| **Neighbor Queries** | `lower`, `floor`, `ceiling`, `higher` | $O(\log n)$ | Single root-to-leaf path traversal. |
| **Range View Creation** | `subSet`, `headSet`, `tailSet` | $O(1)$ | Creates a bounded wrapper object around the backing `TreeMap`. |
| **Iteration (All Elements)** | `iterator()`, `descendingIterator()` | $O(n)$ | Amortized $O(1)$ per step across $n$ tree nodes. |
| **Space Complexity** | — | $O(n)$ | $O(n)$ `TreeMap.Entry` nodes (~40 bytes overhead per element). |

---

## 6. `TreeSet` vs. `HashSet` vs. `LinkedHashSet` vs. `PriorityQueue`

| Feature | `TreeSet` | `HashSet` | `LinkedHashSet` | `PriorityQueue` |
| :--- | :--- | :--- | :--- | :--- |
| **Data Structure** | Red-Black Balanced BST | Hash Table (`HashMap`) | Hash Table + Doubly-Linked List | Binary Heap (`Object[]`) |
| **Ordering** | **Total Sorted Order** | Unordered | Insertion Order | **Partial** (Min/Max at head only) |
| **Duplicates?** | **No** | **No** | **No** | **Yes** |
| **`add` / `remove` / `contains`** | $O(\log n)$ | $O(1)$ average | $O(1)$ average | `offer`/`poll`: $O(\log n)$, `contains`: $O(n)$ |
| **Proximity / Range Queries** | **Yes** (`floor`, `ceiling`, `subSet`) | **No** | **No** | **No** |
| **`null` Allowed?** | **No** (`NullPointerException`) | **Yes** (1 `null`) | **Yes** (1 `null`) | **No** (`NullPointerException`) |
| **Memory Footprint** | High (~40B/node) | Low | Medium | **Lowest** (flat array) |

---

## 7. Critical Pitfalls & Production Best Practices

1. **The `compareTo()` vs. `equals()` Consistency Trap:**
   `TreeSet` obeys the `Set` interface contract using **`compareTo() == 0` (or `Comparator.compare() == 0`)**, completely ignoring `.equals()`.
   * *Example Trap:* If you create `new TreeSet<>(Comparator.comparingInt(Player::rating))` and add two *different* players who both have a rating of `2100`, the second player is **silently rejected as a duplicate** because `compare(p1, p2) == 0`! Always include a unique tie-breaker field (like `id` or `name`) in your `Comparator`.
2. **Never Mutate Fields Used for Sorting While an Object Is in a `TreeSet`:**
   Just like mutating keys in a `HashSet`, changing a field that affects `compareTo()` after adding an element corrupts the Binary Search Tree invariant—making the element impossible to find or remove. Always store **immutable objects** (`record` or `final` fields).
3. **Do Not Use `TreeSet` If You Only Need Sorted Output Once:**
   Inserting $N$ items into a `TreeSet` takes $O(N \log N)$ with high pointer/object allocation overhead (~40 bytes per node). If you don't need dynamic sorted insertions, deletions, or `floor`/`ceiling` queries, it is much faster and lighter on memory to collect into an `ArrayList` and call `Collections.sort(list)`.
4. **Classic DSA Problems Where `TreeSet` Shines:**
   * **Sliding Window Median / Closest Element:** Maintain a dynamic window of size $K$ and query `floor()` / `ceiling()` in $O(\log K)$ time.
   * **Calendar / Meeting Room Booking (Interval Overlap Check):** Store interval start times and check `floor(start)` and `ceiling(start)` in $O(\log n)$ to detect overlapping bookings instantaneously.
   * **Dynamic Leaderboard / Rank Tracking:** Maintain live sorted scores with $O(\log n)$ updates and range queries.