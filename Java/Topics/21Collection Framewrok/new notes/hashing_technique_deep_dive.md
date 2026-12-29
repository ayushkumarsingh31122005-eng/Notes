# Hashing Technique — Complete Theoretical, Architectural & Java Guide

**Hashing** is a foundational computer science technique that maps data of arbitrary size (keys) onto fixed-size integer values (hash codes / bucket indices) to achieve **$O(1)$ average-time** insertion, deletion, and lookup. In Java, hashing powers the most heavily used collections in the standard library: `HashMap`, `HashSet`, `LinkedHashMap`, and `ConcurrentHashMap`.

---

## 1. Core Hashing Pipeline (From Key to Memory Bucket)

Hashing transforms a human-readable key (like `"Java"`) into a direct physical memory index in an underlying array (called a **Hash Table** or **Bucket Array**) in three distinct stages:

1. **Key ($K$):** The input object or value to store/retrieve.
2. **Hash Function $h(K)$:** Computes a deterministic 32-bit integer (`hashCode()`).
3. **Bit-Spreading & Index Compression:** Mixes high bits into low bits and maps the hash integer into a valid array index $[0, N-1]$.

```mermaid
flowchart LR
    K["Key: 'Java'"] -->|1. Object.hashCode()| HC["Raw 32-bit Hash\n2301506"]
    HC -->|2. Bit Spreading\nh ^ (h >>> 16)| SH["Spread Hash\n2301539"]
    SH -->|3. Index Compression\n(N - 1) & hash\n(N = 16)| IDX["Bucket Index\n3"]
    IDX --> BUCKET["Hash Table Array\ntable[0 ... 15]"]
```

### Why Two-Step Hashing in Java? (`h ^ (h >>> 16)`)
In Java's `HashMap`, the bucket table size $N$ is always a **Power of 2** ($16, 32, 64, \dots$). Calculating the bucket index uses fast bitwise AND:
$$\text{index} = (N - 1) \ \& \ \text{hash}$$
If $N = 16$, $(N - 1) = 15 = \text{00000000\_00000000\_00000000\_00001111}_2$. Without bit-spreading, only the **lowest 4 bits** of `hashCode()` would determine the bucket, ignoring the upper 28 bits and causing severe collisions (e.g., for `Float` or `Point` objects whose lower bits are identical). XORing the upper 16 bits into the lower 16 bits (`h ^ (h >>> 16)`) ensures upper-bit entropy directly influences bucket selection.

---

## 2. Properties of a Good Hash Function & Classic Formulas

An ideal hash function satisfies four properties:
1. **Deterministic:** Equal keys *must* always produce the exact same hash code.
2. **Uniform Distribution (Avalanche Effect):** Even a 1-bit change in input should completely alter the output hash so keys distribute evenly across all $N$ buckets.
3. **Fast Computation:** Evaluates in $O(1)$ or $O(|K|)$ time (proportional to key length).
4. **Consistency with Equality (`equals` & `hashCode` Contract):**
   * If `a.equals(b) == true`, then `a.hashCode() == b.hashCode()` **MUST** be true.
   * If `a.hashCode() == b.hashCode()`, `a.equals(b)` is **NOT** required to be true (this is a **Hash Collision**).

### Common Hash Function Design Techniques

| Technique | Mathematical Formula | Example / Usage |
| :--- | :--- | :--- |
| **Division Method** | $h(k) = k \bmod m$ | Choose $m$ as a prime number not close to a power of 2. |
| **Multiplication Method** | $h(k) = \lfloor m \cdot (k \cdot A \bmod 1) \rfloor$ | Knuth's constant $A \approx \frac{\sqrt{5}-1}{2} \approx 0.6180339887$. |
| **Polynomial Rolling Hash** | $h(s) = \sum_{i=0}^{L-1} s[i] \cdot p^{L-1-i} \bmod M$ | Used in Java's `String.hashCode()` ($p = 31$) and Rabin-Karp string matching. |
| **Mid-Square Method** | Square $k$, extract middle $r$ digits/bits | Useful when keys share leading or trailing digits. |
| **Cryptographic Hashes** | SHA-256, BLAKE3, SipHash | Defends against Hash-Flooding DoS attacks where attackers craft colliding keys. |

> **Why Java's `String.hashCode()` uses $31$:** $31$ is an odd prime, and the JVM compiler automatically optimizes multiplication `31 * i` into a single-cycle bit-shift and subtraction: `(i << 5) - i`.

---

## 3. Hash Collisions & Collision Resolution Strategies

By the **Pigeonhole Principle**, since the space of possible keys is infinite while the hash table size $N$ is finite (and `hashCode()` has $2^{32}$ outputs), **collisions** ($h(K_1) = h(K_2)$ where $K_1 \neq K_2$) are mathematically unavoidable.

```mermaid
flowchart TB
    ROOT["Collision Resolution Techniques"]
    ROOT --> SC["1. Separate Chaining\n(Closed Addressing / Open Hashing)"]
    ROOT --> OA["2. Open Addressing\n(Closed Hashing — All keys inside array)"]
    
    SC --> SC1["Linked List Buckets"]
    SC --> SC2["Balanced BST / Red-Black Tree\n(Java 8+ Treeify Optimization)"]
    
    OA --> OA1["Linear Probing\n(h(k) + i) % N"]
    OA --> OA2["Quadratic Probing\n(h(k) + c1*i + c2*i²) % N"]
    OA --> OA3["Double Hashing\n(h1(k) + i * h2(k)) % N"]
```

---

### Strategy A: Separate Chaining (Used in Java `HashMap`)

Each slot `table[i]` holds a reference to an external bucket structure (a linked list or balanced tree) containing all entries that hash to index `i`.

#### Java 8+ Hybrid Treeification Architecture
Prior to Java 8, a malicious attacker could send thousands of keys with the same hash code, turning a `HashMap` bucket into a long linked list and degrading lookups from $O(1)$ to **$O(n)$** (HashDoS vulnerability).
Since **Java 8**, when a single bucket's chain length reaches **`TREEIFY_THRESHOLD = 8`** (and total table capacity is at least **`MIN_TREEIFY_CAPACITY = 64`**), Java dynamically converts that bucket from a singly-linked `Node` list into a **Red-Black Tree (`TreeNode`)**, guaranteeing **$O(\log n)$** worst-case lookup! If deletions shrink the bucket below **`UNTREEIFY_THRESHOLD = 6`**, it converts back to a linked list.

```mermaid
flowchart LR
    subgraph Table["HashMap Node[] table (Capacity = 16)"]
        direction TB
        B0["[0]: null"]
        B1["[1]"]
        B2["[2]: null"]
        B3["[3]"]
        B4["[4..15]: null"]
    end

    subgraph Chain["Bucket [1]: Linked List (< 8 Nodes) — O(1) Avg"]
        direction LR
        N1["Node(K1, V1)"] --> N2["Node(K2, V2)"] --> N3["null"]
    end

    subgraph Tree["Bucket [3]: Red-Black Tree (>= 8 Nodes & Cap >= 64) — O(log n) Worst"]
        direction TB
        T_ROOT["TreeNode (Root)"] --> T_L["TreeNode (Left)"]
        T_ROOT --> T_R["TreeNode (Right)"]
    end

    B1 --> N1
    B3 --> T_ROOT
```

---

### Strategy B: Open Addressing (Used in `ThreadLocalMap`, Python `dict`, Robin Hood Hashing)

In **Open Addressing**, there are **no linked lists or external nodes**. Every entry lives directly inside the main array. When a collision occurs at index $h(k)$, the algorithm executes a **deterministic probe sequence** $h(k, 0), h(k, 1), h(k, 2), \dots$ until an empty slot is found.

```mermaid
flowchart LR
    subgraph Probing["Open Addressing Probe Sequences (Table Size N = 8, Initial Hash = 2)"]
        direction LR
        S0["[0]"] --- S1["[1]"] --- S2["[2] OCCUPIED\n(Start h(k)=2)"] --- S3["[3] OCCUPIED\n(Linear +1)"] --- S4["[4] FREE!\n(Linear lands here)"] --- S5["[5]"] --- S6["[6] FREE!\n(Quadratic +2²=4 lands here)"] --- S7["[7]"]
    end
```

1. **Linear Probing:** $h(k, i) = (h(k) + i) \bmod N$
   * *Pros:* Exceptional CPU cache locality (reads sequential memory).
   * *Cons:* Suffers from **Primary Clustering**—contiguous occupied blocks grow longer, increasing probe lengths.
2. **Quadratic Probing:** $h(k, i) = (h(k) + c_1 i + c_2 i^2) \bmod N$
   * *Pros:* Eliminates primary clustering by jumping across the array.
   * *Cons:* Suffers from **Secondary Clustering** (keys with the same initial hash follow the exact same quadratic path) and may not probe all slots unless $N$ is prime or a power of 2 with specific constants.
3. **Double Hashing:** $h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod N$
   * *Pros:* Best uniform distribution; eliminates both primary and secondary clustering because step size $h_2(k)$ depends on the key itself. *(Note: $h_2(k)$ must never evaluate to $0$ and must be coprime to $N$.)*
4. **Tombstone Deletion Problem:** In Open Addressing, you cannot simply set a deleted slot to `null`—doing so would break probe chains for keys inserted *after* it! Instead, deleted slots are marked with a special **`DELETED` (Tombstone)** sentinel that can be overwritten during future insertions, while still allowing searches to probe past it.

---

## 4. Load Factor ($\alpha$) & Dynamic Rehashing

The **Load Factor ($\alpha$)** measures how full the hash table is:
$$\alpha = \frac{n}{N} = \frac{\text{Number of Stored Entries (size)}}{\text{Total Number of Buckets (capacity)}}$$

* **Java `HashMap` Default Load Factor:** **`0.75f`** (75% full).
  * *Why `0.75`?* Based on Poisson distribution probability analysis in the JDK documentation, at $\alpha = 0.75$, the probability of a bucket having $8$ or more colliding entries under random hash codes is less than **one in ten million** ($0.00000006$), balancing space cost and time efficiency.
* **Threshold Formula:** $\text{threshold} = \text{capacity} \times \text{loadFactor}$ (e.g., $16 \times 0.75 = 12$).

### How Rehashing Works (`resize()`)
When `size > threshold` (e.g., inserting the 13th entry into a 16-bucket `HashMap`):
1. **Double Capacity:** Allocate a new `Node[]` array of size $2N$ ($16 \rightarrow 32$).
2. **Re-distribute Entries:** Every existing entry is placed into the new array.
3. **Java's Power-of-2 Bit Trick (Zero Re-hashing Needed!):**
   Because capacity doubles from $N$ ($2^k$) to $2N$ ($2^{k+1}$), only **one new bit** (the bit at position $k$, i.e., `hash & oldCap`) determines an entry's new index:
   * If `(e.hash & oldCap) == 0` $\rightarrow$ Entry stays at the **exact same index** `j`.
   * If `(e.hash & oldCap) != 0` $\rightarrow$ Entry moves to **`j + oldCap`**.

```mermaid
flowchart LR
    subgraph Old["Old Table (Capacity = 16, Mask = 01111)"]
        direction TB
        O3["Bucket [3]\nNode A (hash bit 16 = 0)\nNode B (hash bit 16 = 1)"]
    end

    subgraph New["New Table (Capacity = 32, Mask = 11111)"]
        direction TB
        N3["Bucket [3] (j)\nNode A stays at [3]"]
        N19["Bucket [19] (j + 16)\nNode B moves to [3 + 16]"]
    end

    Old ==>|resize() — O(n) Amortized| New
```

---

## 5. Advanced Hashing Variants (System Design & DSA)

1. **Consistent Hashing (Distributed Systems — Cassandra, DynamoDB, CDNs):**
   * Standard `(hash % N)` fails catastrophically when a cache server is added or removed ($N \rightarrow N \pm 1$), remapping almost 100% of keys.
   * **Consistent Hashing** maps both servers (with virtual nodes) and keys onto a $360^\circ$ hash ring ($[0, 2^{32}-1]$). A key is assigned to the first server clockwise. Adding/removing a node only remaps **$K / N$** keys on average!
2. **Bloom Filters (Probabilistic Hashing):**
   * Uses a bit array of $m$ bits and $k$ independent hash functions to test set membership in $O(k)$ time with tiny memory.
   * Guarantees **Zero False Negatives** ("Definitely NOT in set") and small configurable **False Positives** ("Possibly in set").
3. **Cuckoo Hashing:**
   * Uses two tables $T_1, T_2$ and two hash functions $h_1, h_2$. Every key lives at either $T_1[h_1(k)]$ or $T_2[h_2(k)]$, guaranteeing **$O(1)$ worst-case lookup** by evicting existing keys back and forth upon collision.

---

## 6. Time & Space Complexity Comparison

| Operation | Separate Chaining (`HashMap`) | Open Addressing (Linear Probing) | Worst Case (All Keys Collide) |
| :--- | :--- | :--- | :--- |
| **Search (`get` / `contains`)** | $O(1)$ *(Avg)* | $O(1)$ *(Avg, $\alpha < 0.7$)* | $O(\log n)$ in Java 8+ (`TreeNode`), $O(n)$ in classic list |
| **Insert (`put` / `add`)** | $O(1)$ *(Amortized)* | $O(1)$ *(Amortized)* | $O(\log n)$ in Java 8+ (`TreeNode`), $O(n)$ during `resize()` |
| **Delete (`remove`)** | $O(1)$ *(Avg)* | $O(1)$ *(Avg, uses Tombstones)* | $O(\log n)$ in Java 8+ (`TreeNode`) |
| **Space Complexity** | $O(n)$ *(+ `Node` wrapper overhead)* | $O(n)$ *(No `Node` pointers, better cache)* | $O(n)$ |

---

## 7. Java Implementation: Custom Key Contract & Hashing Patterns

### A. Implementing an Immutable Custom Key Properly (`equals` + `hashCode`)

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

// Rule 1: Make HashMap keys IMMUTABLE (final class, final fields)
public final class EmployeeKey {
    private final int orgId;
    private final String empCode;

    public EmployeeKey(int orgId, String empCode) {
        this.orgId = orgId;
        this.empCode = empCode;
    }

    // Rule 2: Always override BOTH equals() and hashCode() together
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof EmployeeKey that)) return false;
        return orgId == that.orgId && Objects.equals(empCode, that.empCode);
    }

    @Override
    public int hashCode() {
        // Uses 31 * result + fieldHash under the hood
        return Objects.hash(orgId, empCode);
    }

    public static void main(String[] args) {
        // Pre-size HashMap when expected count N is known: capacity = (N / 0.75) + 1
        Map<EmployeeKey, String> directory = new HashMap<>(16);

        EmployeeKey k1 = new EmployeeKey(101, "EMP-01");
        directory.put(k1, "Ananya Sharma");

        // New object instance with identical logical state finds the exact same bucket
        EmployeeKey lookupKey = new EmployeeKey(101, "EMP-01");
        System.out.println("Found: " + directory.get(lookupKey)); // Ananya Sharma
    }
}
```

### B. Building a Custom Hash Table from Scratch (Separate Chaining in Java)

```java
public class CustomHashMap<K, V> {
    private static class Entry<K, V> {
        final K key;
        V value;
        Entry<K, V> next;

        Entry(K key, V value, Entry<K, V> next) {
            this.key = key;
            this.value = value;
            this.next = next;
        }
    }

    private Entry<K, V>[] buckets;
    private int capacity = 16;
    private int size = 0;
    private static final float LOAD_FACTOR = 0.75f;

    @SuppressWarnings("unchecked")
    public CustomHashMap() {
        buckets = new Entry[capacity];
    }

    private int getBucketIndex(K key) {
        if (key == null) return 0; // Java HashMap maps null key to bucket 0
        int h = key.hashCode();
        int spreadHash = h ^ (h >>> 16);
        return (capacity - 1) & spreadHash;
    }

    public void put(K key, V value) {
        int index = getBucketIndex(key);
        Entry<K, V> current = buckets[index];

        // 1. Update existing key if found in chain
        while (current != null) {
            if ((key == null && current.key == null) || (key != null && key.equals(current.key))) {
                current.value = value;
                return;
            }
            current = current.next;
        }

        // 2. Insert new entry at head of bucket chain
        buckets[index] = new Entry<>(key, value, buckets[index]);
        size++;

        // 3. Rehash if load factor threshold exceeded
        if ((float) size / capacity >= LOAD_FACTOR) {
            resize();
        }
    }

    public V get(K key) {
        int index = getBucketIndex(key);
        Entry<K, V> current = buckets[index];
        while (current != null) {
            if ((key == null && current.key == null) || (key != null && key.equals(current.key))) {
                return current.value;
            }
            current = current.next;
        }
        return null;
    }

    @SuppressWarnings("unchecked")
    private void resize() {
        Entry<K, V>[] oldBuckets = buckets;
        capacity *= 2;
        buckets = new Entry[capacity];
        size = 0;
        for (Entry<K, V> head : oldBuckets) {
            while (head != null) {
                put(head.key, head.value);
                head = head.next;
            }
        }
    }
}
```

---

## 8. Critical Rules & Production Pitfalls

1. **Never Use Mutable Objects as Hash Keys:**
   If you insert an object into a `HashMap`/`HashSet` and then mutate a field used in `hashCode()`, its new hash will point to a *different* bucket—making the entry permanently unreachable ("memory leak") via `.get()` or `.remove()`! Always use immutable types (`String`, `Integer`, `UUID`, or Java `record`s) as keys.
2. **Pre-size Maps to Prevent Costly Rehashing:**
   If you plan to insert $100$ entries into a `HashMap`, initializing with `new HashMap<>(100)` will *still* trigger a resize at $100 \times 0.75 = 75$ entries (or $128 \times 0.75 = 96$). Use **`HashMap.newHashMap(expectedSize)`** (Java 19+) or `new HashMap<>((int) (expectedSize / 0.75f) + 1)` to avoid intermediate rehashes.
3. **Choosing the Right Java Hashing Collection:**
   * **`HashMap<K, V>` / `HashSet<E>`:** Fastest general-purpose $O(1)$ lookup; iteration order is arbitrary.
   * **`LinkedHashMap<K, V>` / `LinkedHashSet<E>`:** Maintains doubly-linked list across entries to preserve **insertion order** or **access order** (ideal for building an **$O(1)$ LRU Cache**).
   * **`ConcurrentHashMap<K, V>`:** Thread-safe without locking the entire map (uses CAS + per-bucket `synchronized` locks on the head node; forbids `null` keys/values).