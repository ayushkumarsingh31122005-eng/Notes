# Hashing Technique in Java — Conceptual Foundations & Implementation Notes

## 1. Introduction

**Hashing** is a technique that maps a key (or value) to a specific index inside an array—called a **hash table**—using a **hash function**. Instead of scanning elements one by one from the beginning, hashing computes the target index directly so insertion, lookup, and deletion can run in near-constant time, or $O(1)$ on average.

### Basic Intuition
Imagine a library with 10 numbered shelves (`0` to `9`). Instead of walking down every shelf looking for a book, a rule tells you which shelf to check immediately. If two books map to the same shelf (a **collision**), you need a clear rule for where the second book goes and how to find it later.

### Why Hashing Is Needed
* Arrays give $O(1)$ access when you already know the index, but searching by value or key takes $O(n)$.
* Sorted arrays or trees improve search, but insertions and deletions shift elements or rebalance nodes ($O(\log n)$ or $O(n)$).
* Hashing combines direct index calculation with collision handling to give fast average-case lookups ($O(1)$), insertions ($O(1)$), and deletions ($O(1)$).

---

## 2. Prerequisites

Before diving into hashing internals in Java, make sure you are comfortable with:
* **Arrays and array indexing:** Accessing elements directly via `0`-based indices (`arr[index]`).
* **Modulo arithmetic (`%`):** Remainder after division, such as $15 \bmod 10 = 5$.
* **Object references and `null`:** How a reference variable points to an object on the heap or `null` when nothing is referenced.
* **Basic linked structures:** Nodes holding data and a reference (`next`) to the next node.
* **Java `Object.hashCode()` and `equals(Object)`:** Every Java object inherits `hashCode()` and `equals()` from `java.lang.Object`.

---
![alt text](img/Hashing.png)


## 3. Core Concepts

### Hash Table and Buckets
* **Hash Table:** The underlying array structure (in Java's `HashMap`, an array of bucket nodes/trees) that stores entries.
* **Bucket:** One slot/index in the hash table. Depending on the Java collection:
  * Set implementations (`HashSet`, `LinkedHashSet`) store elements (backed internally by map keys).
  * Map implementations (`HashMap`, `LinkedHashMap`, `Hashtable`, `Properties`) store **key–value** pairs.
* **Capacity (Table Size):** The number of buckets in the hash table. In Java's `HashMap`, the default initial capacity is **`16`**.

### Hash Function and Index Mapping
A **hash function** takes an input key and produces an integer hash value, which is then mapped to a valid bucket index within `0` to `capacity - 1`. In a simplified example with capacity `10`:
$$\text{index} = \text{key} \bmod 10$$

### Hash Collision
A **collision** happens when two distinct keys map to the **same** bucket index (for example, $15 \bmod 10 = 5$ and $35 \bmod 10 = 5$). Because a single array slot cannot simply overwrite the first entry without losing data, we need a collision-resolution strategy.

### Collision Resolution: Open Addressing vs. Separate Chaining

1. **Open Addressing:**
   * All entries live directly inside the table array itself.
   * On a collision at index `idx`, the algorithm **probes** (checks) another slot—such as `idx + 1` in linear probing—until it finds an empty slot.
   * When searching, you start at $\text{hash}(\text{key}) \bmod \text{size}$ and keep checking subsequent slots until you find the key **or hit an empty slot**. Because empty slots stop unsuccessful searches, the table must keep free slots available.

2. **Separate Chaining:**
   * Each bucket in the table holds a reference to a chain (such as a linked list) of entries that share that bucket index.
   * When `15` and `35` both hash to index `5`, both nodes sit in the chain at bucket `5`.
   * When searching for `35` or `45`, you jump directly to bucket `5` and walk only the chain attached to bucket `5` until you find the key or reach the end (`null`).

> **Important Clarifications on Java Internals:**
> 1. **How Java's `HashMap` / `HashSet` actually works:** Java's `HashMap` (and `HashSet`, `LinkedHashMap`, `LinkedHashSet`) uses **separate chaining** (upgrading long chains to **red-black trees** when a bucket exceeds a threshold and capacity is large enough), **not** open addressing. **Load factor** still matters in chaining because long chains slow down bucket traversal ($O(k)$), so resizing keeps average chain length small.
> 2. **Resizing and rehashing:** In Java's `HashMap`, **resizing (doubling capacity from `16` to `32`, `64`, etc.) happens when `size > capacity * loadFactor`**, and entries are redistributed/re-indexed across the new bucket array. Also, `Hashtable` is a legacy synchronized class (and `Properties` extends `Hashtable`), whereas modern single-threaded code prefers `HashMap` or concurrent maps like `ConcurrentHashMap`.

### Load Factor and Resizing
* **Load Factor ($\alpha$):** Ratio measuring how full the table is before resizing. In Java's `HashMap`, the default load factor is **`0.75`** ($75\%$).
* When the number of stored entries exceeds $\text{capacity} \times \text{loadFactor}$ (for example, $16 \times 0.75 = 12$ entries in a capacity-16 `HashMap`), the table resizes (doubles capacity to `32`) to keep average bucket lookup fast.

---

## 4. Internal Working

### Java Hashing Classes at a Glance

| Class | Stores | Key Ordering | Thread-Safe by Default? | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `HashMap` | Key–Value pairs | No order guarantees | No | Standard hash map; allows one `null` key and multiple `null` values |
| `HashSet` | Unique elements | No order guarantees | No | Backed internally by a `HashMap` |
| `LinkedHashMap` | Key–Value pairs | Insertion order (or access order) | No | Maintains a doubly-linked list across entries |
| `LinkedHashSet` | Unique elements | Insertion order | No | Backed internally by a `LinkedHashMap` |
| `Hashtable` | Key–Value pairs | No order guarantees | Yes (legacy `synchronized`) | Disallows `null` keys and `null` values; largely superseded |
| `Properties` | String key–value pairs | No order guarantees | Yes (extends `Hashtable`) | Designed for configuration files (`.properties`) |

### How Index Selection Works in Java's `HashMap`
Instead of raw `% capacity`, Java's `HashMap` mixes high bits of `key.hashCode()` (`h ^ (h >>> 16)`) to reduce collisions when table capacity is a power of two, then computes:

$$\text{index} = (n - 1) \ \& \ \text{hash}$$

where $n$ is the current array length (a power of two, starting at `16`). Because $n$ is a power of two, $(n - 1) \ \& \ \text{hash}$ is equivalent to $\text{hash} \bmod n$ using a fast bitwise AND.

### Fail-Fast Iteration (`modCount`)
Iterators over `HashMap` or `HashSet` are **fail-fast**: the collection tracks structural modifications with an internal `modCount` counter. If you add or remove entries outside the iterator's own `remove()` method while iterating, the iterator detects the mismatch and throws `ConcurrentModificationException`.

---

## 5. Java Implementation

The example below demonstrates how keys use `hashCode()` and `equals()` in a `HashMap` and `HashSet`, along with safe removal via `Iterator.remove()`.

```java
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.Map;
import java.util.Set;

class StudentId {
    private final int rollNumber;

    StudentId(int rollNumber) {
        this.rollNumber = rollNumber;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(rollNumber);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof StudentId other)) return false;
        return this.rollNumber == other.rollNumber;
    }

    @Override
    public String toString() {
        return "StudentId(" + rollNumber + ")";
    }
}

public class HashingDemo {
    public static void main(String[] args) {
        Map<StudentId, String> gradeBook = new HashMap<>();

        // Keys 15 and 35 share the same last digit when mapped mod 10
        gradeBook.put(new StudentId(15), "A");
        gradeBook.put(new StudentId(28), "B");
        gradeBook.put(new StudentId(42), "A+");
        gradeBook.put(new StudentId(35), "B+");

        System.out.println("Grade for 35: " + gradeBook.get(new StudentId(35)));
        System.out.println("Grade for 45 (absent): " + gradeBook.get(new StudentId(45)));

        Set<Integer> uniqueScores = new HashSet<>();
        uniqueScores.add(15);
        uniqueScores.add(15); // Duplicate ignored in Set
        uniqueScores.add(35);
        System.out.println("Unique scores: " + uniqueScores);

        // Safe removal during iteration using Iterator.remove()
        Iterator<Integer> it = uniqueScores.iterator();
        while (it.hasNext()) {
            Integer score = it.next();
            if (score == 15) {
                it.remove();
            }
        }
        System.out.println("After iterator removal: " + uniqueScores);
    }
}
```

### Expected Output
```text
Grade for 35: B+
Grade for 45 (absent): null
Unique scores: [35, 15]
After iterator removal: [35]
```

### How It Executes
1. `gradeBook.put(...)` computes the key's hash, locates the target bucket, checks `equals()` against existing keys in that bucket, and either updates the value or appends a new entry.
2. `gradeBook.get(new StudentId(45))` locates the bucket and returns `null` because no entry in that bucket satisfies `equals()`.
3. `uniqueScores.add(15)` the second time sees `15` already present (`equals()` returns `true`), so the `Set` rejects the duplicate.
4. `it.remove()` removes `15` cleanly while keeping the iterator's modification state synchronized.

---

## 6. Step-by-Step Dry Run

Let's trace a `mod 10` example (`capacity = 10`) for inserting `15`, `28`, `42`, `35` and searching for `35` and `45` under **Separate Chaining** (as used in Java buckets).

| Step | Operation | Formula ($\text{key} \bmod 10$) | Bucket Target | Action / State Change |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `insert(15)` | $15 \bmod 10 = 5$ | Bucket `5` | Bucket `5` is empty; node `[15 -> null]` is placed at bucket `5`. |
| 2 | `insert(28)` | $28 \bmod 10 = 8$ | Bucket `8` | Bucket `8` is empty; node `[28 -> null]` is placed at bucket `8`. |
| 3 | `insert(42)` | $42 \bmod 10 = 2$ | Bucket `2` | Bucket `2` is empty; node `[42 -> null]` is placed at bucket `2`. |
| 4 | `insert(35)` | $35 \bmod 10 = 5$ | Bucket `5` | Collision at bucket `5`; new node `[35]` links into bucket `5`'s chain (`[35 -> 15 -> null]`). |
| 5 | `search(35)` | $35 \bmod 10 = 5$ | Bucket `5` | Visit first node `35` -> match found (`true`). |
| 6 | `search(45)` | $45 \bmod 10 = 5$ | Bucket `5` | Check `35` (no), check `15` (no), reach `null` -> not found (`false` / `null`). |

---
![alt text](img/Hashing2.png)
## 7. Practical Applications

* **Backend & Spring Boot caching/lookups:** Fast in-memory lookups by ID, session token, or request key when order does not matter.
* **Database & API indexing/deduplication:** Checking whether an incoming event ID, email, or SKU has already been processed using a `HashSet` or `HashMap`.
* **Configuration loading:** Reading key–value settings via `Properties` or `Map<String, String>` structures.

---

## 8. Common Mistakes & Edge Cases

* **Overriding `equals()` without overriding `hashCode()`:** If two objects are equal (`a.equals(b) == true`) but have different `hashCode()` values, a `HashMap` or `HashSet` may put them in different buckets and fail to find `b` when looking up via `a`.
* **Mutating key fields after insertion:** Changing a field used in `hashCode()`/`equals()` after putting an object into a `HashMap` or `HashSet` can make the entry unreachable. Prefer immutable keys such as `String` or `Integer`.
* **Modifying a map/set directly inside a for-each loop:** Calling `map.put()` or `set.remove()` during iteration triggers `ConcurrentModificationException`; use `Iterator.remove()` or `removeIf()` where appropriate.
* **Assuming `HashMap` or `HashSet` preserves insertion order:** Use `LinkedHashMap` or `LinkedHashSet` when insertion order matters.

---

## 9. Interview Perspective

* **Why do `hashCode()` and `equals()` have a contract in Java?** Equal objects (`a.equals(b)`) **must** return the same `hashCode()`, so lookup lands in the same bucket and verifies equality; unequal objects *may* share a hash code (collision), though good hash functions minimize collisions.
* **What is the default initial capacity and load factor of `HashMap`?** Default initial capacity is `16`, and default load factor is `0.75`.
* **How does Java 8+ improve collision handling in `HashMap`?** When entries in a single bucket exceed the treeify threshold (`TREEIFY_THRESHOLD = 8`) and the table array length is at least `MIN_TREEIFY_CAPACITY` (`64`), the linked list in that bucket converts into a red-black tree, improving worst-case bucket lookup from $O(n)$ to $O(\log n)$.
* **Why is `HashMap` preferred over `Hashtable` in single-threaded code?** `Hashtable` synchronizes every method call, adding locking overhead, and forbids `null` keys or values.

---

## 10. Thorough Study Roadmap (4-Pass Mastery)

1. **Pass 1 — Mental Model & Hierarchy:** Map out keys vs. key–value pairs, buckets, hash functions, and how `HashSet` / `HashMap` / `LinkedHashSet` / `LinkedHashMap` / `Hashtable` / `Properties` relate.
2. **Pass 2 — Internals & Time/Space Complexity:** Trace `(n - 1) & hash`, load factor `0.75`, resizing (`16 -> 32`), treeification in Java 8+, and why average lookup is $O(1)$ while heavy collisions degrade to $O(n)$ or $O(\log n)$.
3. **Pass 3 — Code & Step-by-Step Dry Runs:** Hand-draw `mod 10` tables with keys of your choice, dry-run collisions and missing-key searches, and run small Java `HashMap`/`HashSet` programs with `Iterator.remove()`.
4. **Pass 4 — Failure Modes, Edge Cases & Real-World Trade-offs:** Practice spotting broken `equals()`/`hashCode()` pairs, mutable keys, and `ConcurrentModificationException`, and choose the right collection for ordering and concurrency needs.

---

## 11. Practice Questions (With Hints & Solutions)

### Conceptual Question 1
Why can a search for a missing key stop at an empty slot in **open addressing**, whereas in **separate chaining** it stops only when reaching the end (`null`) of the bucket's chain?

* **Hint:** Compare where collided elements are stored—in neighboring table slots or inside a chain attached to one bucket.
* **Solution:** In open addressing, collided keys probe into subsequent slots, so an unbroken run of occupied slots leads to them; hitting an empty slot means no probe chain reached there. In separate chaining, all keys with that hash index stay in that bucket's chain, so you only check nodes inside that chain until you hit `null`.

### Code Prediction Question 2
What does this snippet print, and why?
```java
Set<String> tags = new HashSet<>();
tags.add("java");
tags.add("hashing");
tags.add("java");
System.out.println(tags.size());
```

* **Hint:** Remember that a `Set` does not allow duplicate elements based on `equals()` and `hashCode()`.
* **Solution:** It prints `2`. The second `"java"` collides with the first `"java"` and `equals()` returns `true`, so `"java"` is not added a second time.

### Debugging Question 3
A developer writes a `ProductKey` class with a custom `equals(Object o)` comparing `skuCode`, **without** overriding `hashCode()`. Looking up an existing `ProductKey` in a `HashMap<ProductKey, Integer>` sometimes returns `null`. What is wrong and how do you fix it?

* **Hint:** Think about what `Object.hashCode()` returns for two separate `new ProductKey(...)` instances.
* **Solution:** `Object.hashCode()` is typically identity/reference-based, so two distinct `ProductKey` instances with the same `skuCode` can have different hash codes and map to different buckets. Override `hashCode()` using `Objects.hash(skuCode)` so equal `ProductKey` objects always produce the same hash code.

### Practical Mini-Project Exercise
Build a `WordFrequencyCounter` class in Java using `HashMap<String, Integer>` that counts word occurrences from a sentence (lowercasing words and ignoring punctuation), prints the count for a queried word (returning `0` if absent via `getOrDefault`), and safely removes words whose count is `1` while iterating over the entry set.

* **Hint:** Look up `Map.getOrDefault(key, 0)` and `Iterator.remove()` on `entrySet().iterator()`.
* **Solution:**
```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Map;

public class WordFrequencyCounter {
    private final Map<String, Integer> counts = new HashMap<>();

    public void addSentence(String sentence) {
        String[] words = sentence.toLowerCase().replaceAll("[^a-z0-9\\s]", "").trim().split("\\s+");
        for (String word : words) {
            if (!word.isEmpty()) {
                counts.put(word, counts.getOrDefault(word, 0) + 1);
            }
        }
    }

    public int getCount(String word) {
        return counts.getOrDefault(word.toLowerCase(), 0);
    }

    public void removeSingleOccurrences() {
        Iterator<Map.Entry<String, Integer>> it = counts.entrySet().iterator();
        while (it.hasNext()) {
            if (it.next().getValue() == 1) {
                it.remove();
            }
        }
    }

    public static void main(String[] args) {
        WordFrequencyCounter counter = new WordFrequencyCounter();
        counter.addSentence("Java hashing uses buckets, and hashing makes lookup fast.");
        System.out.println("hashing count: " + counter.getCount("hashing"));
        System.out.println("missing count: " + counter.getCount("python"));
        counter.removeSingleOccurrences();
        System.out.println("Remaining entries: " + counter.counts);
    }
}
```