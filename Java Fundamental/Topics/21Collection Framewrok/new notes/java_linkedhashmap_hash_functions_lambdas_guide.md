# Java `LinkedHashMap`, Hash Functions & Lambdas — Complete Deep Dive

This guide covers three interconnected pillars of modern Java development:

1. **`LinkedHashMap`:** Combining $O(1)$ hash-table lookups with predictable doubly-linked iteration order, constructors, load factor mechanics, and building an $O(1)$ **LRU Cache**.
2. **Hash Functions (`h(x) = x % 10` & Java Internals):** Step-by-step mathematical hash functions, collision resolution, bit-spreading, and cryptographic vs. non-cryptographic hashes.
3. **Java Lambdas (`->`):** Functional programming syntax, `invokedynamic` internals, variable capture, and collection operations (`forEach`, `computeIfAbsent`, `merge`).

---

## Part 1: `LinkedHashMap<K, V>` — Hash Table + Doubly-Linked List

`LinkedHashMap` (introduced in **Java 1.4**) is a direct subclass of `HashMap` that maintains a **doubly-linked list running through all of its entries**. While `HashMap` offers $O(1)$ operations with chaotic iteration order, `LinkedHashMap` preserves a **deterministic iteration order** with the exact same $O(1)$ average-time performance.

### 1.1 Internal Architecture (`LinkedHashMap.Entry`)

`LinkedHashMap` inherits the `Node<K, V>[] table` bucket array from `HashMap`, but upgrades each node to `LinkedHashMap.Entry<K, V>` by adding two extra pointers—**`before`** and **`after`**—and tracking `head` (eldest) and `tail` (youngest) pointers across the entire map.

```java
// Internal Entry class inside java.util.LinkedHashMap
static class Entry<K, V> extends HashMap.Node<K, V> {
    Entry<K, V> before, after; // Doubly-linked list pointers for global iteration order

    Entry(int hash, K key, V value, Node<K, V> next) {
        super(hash, key, value, next); // 'next' still handles bucket collisions!
    }
}
```

```mermaid
flowchart TB
    subgraph BucketTable["HashMap Bucket Array (O(1) Direct Lookup)"]
        direction LR
        B0["Bucket [0]"]
        B1["Bucket [1]"]
        B2["Bucket [2]"]
    end

    subgraph LinkedEntries["Entries Connected by BOTH Bucket 'next' & Global 'before/after'"]
        direction LR
        E1["Entry 1: ('A', 10)\nInserted 1st (HEAD)"]
        E2["Entry 2: ('B', 20)\nInserted 2nd"]
        E3["Entry 3: ('C', 30)\nInserted 3rd (TAIL)"]

        E1 <-->|"before / after\n(Global Iteration Order)"| E2
        E2 <-->|"before / after\n(Global Iteration Order)"| E3
    end

    B2 -->|hash('A')| E1
    B0 -->|hash('B')| E2
    B1 -->|hash('C')| E3
```

---

### 1.2 All 5 Constructors of `LinkedHashMap`

`LinkedHashMap` provides **5 constructors** to control initial bucket capacity, load factor, and ordering mode (`insertion-order` vs. `access-order`):

| Constructor Signature | Default Values & Behavior | Best Use Case |
| :--- | :--- | :--- |
| `new LinkedHashMap<>()` | `initialCapacity = 16`, `loadFactor = 0.75f`, `accessOrder = false` | General-purpose ordered dictionary |
| `new LinkedHashMap<>(int initialCapacity)` | Custom capacity (rounded up to power of 2), `loadFactor = 0.75f`, `accessOrder = false` | When approximate entry count is known |
| `new LinkedHashMap<>(int initialCapacity, float loadFactor)` | Custom capacity & custom load factor, `accessOrder = false` | Memory vs. collision tuning |
| `new LinkedHashMap<>(int initialCapacity, float loadFactor, boolean accessOrder)` | `accessOrder = true` enables **LRU Access-Order**; `false` keeps **Insertion-Order** | Building an $O(1)$ **LRU Cache** |
| `new LinkedHashMap<>(Map<? extends K, ? extends V> m)` | Copies all mappings from `m` in `m`'s iteration order (`loadFactor = 0.75f`, `accessOrder = false`) | Cloning or preserving order of another `Map` |

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapConstructorsDemo {
    public static void main(String[] args) {
        // 1. Default Constructor (cap = 16, loadFactor = 0.75f, insertion-order)
        Map<String, Integer> map1 = new LinkedHashMap<>();

        // 2. Initial Capacity Constructor (rounded to power of 2: 20 -> 32)
        Map<String, Integer> map2 = new LinkedHashMap<>(20);

        // 3. Initial Capacity + Custom Load Factor Constructor
        Map<String, Integer> map3 = new LinkedHashMap<>(32, 0.80f);

        // 4. Access-Order Constructor (accessOrder = true -> LRU Mode!)
        Map<String, Integer> lruOrderMap = new LinkedHashMap<>(16, 0.75f, true);

        // 5. Copy Constructor (preserves source map's iteration order)
        Map<String, Integer> copiedMap = new LinkedHashMap<>(Map.of("One", 1, "Two", 2));
    }
}
```

---

### 1.3 Load Factor ($\alpha$) & Rehashing Mechanics in `LinkedHashMap`

Because `LinkedHashMap` extends `HashMap`, it uses the exact same **Load Factor ($\alpha$)** and **Rehashing (`resize()`)** rules:

$$\alpha = \frac{n}{N} = \frac{\text{Number of Stored Entries (size)}}{\text{Total Number of Buckets (capacity)}}$$

* **Default Load Factor:** **`0.75f`** (75% full).
* **Resize Threshold:** $\text{threshold} = \text{capacity} \times \text{loadFactor}$ (e.g., $16 \times 0.75 = 12$).
* **What happens when `size > threshold`?**
  1. The backing `table` array **doubles in capacity** ($16 \rightarrow 32 \rightarrow 64$).
  2. Entries are redistributed across the new buckets in $O(n)$ time using `(e.hash & oldCap) == 0`.
  3. **Crucial Advantage over `HashMap`:** Even though bucket indices change during `resize()`, the doubly-linked list pointers (`before` and `after`) remain **100% intact**—so iteration order never scrambles after a rehash!

#### Choosing the Right Load Factor:
* **Low Load Factor (e.g., `0.50f`):** Fewer bucket collisions and faster lookups, but doubles memory footprint earlier.
* **Default Load Factor (`0.75f`):** Optimal balance between time ($O(1)$) and space overhead.
* **High Load Factor (e.g., `0.90f`):** Saves RAM, but increases bucket chain lengths and collision frequency.

---

### 1.4 Two Ordering Modes & Building a Complete $O(1)$ LRU Cache

`LinkedHashMap` supports two ordering modes via `accessOrder`:

1. **Insertion-Order (`accessOrder = false` — Default):** Entries stay in the exact order they were first inserted. Updating an existing key (`put(existingKey, newVal)`) does **not** move it.
2. **Access-Order (`accessOrder = true` — LRU Mode):** Every `get()`, `getOrDefault()`, `put()`, `compute()`, or `merge()` on an existing key invokes `afterNodeAccess()`, moving that entry to the **`tail` (Most Recently Used — MRU)** in $O(1)$ time, leaving the **`head`** as the **Least Recently Used (LRU)** entry.

```mermaid
flowchart LR
    subgraph Step1["1. Initial State: put(1), put(2), put(3) (Capacity = 3)"]
        direction LR
        H1(("head (LRU)")) --> N1["[1: 'A']"] <--> N2["[2: 'B']"] <--> N3["[3: 'C']"] <-- T1(("tail (MRU)"))
    end

    subgraph Step2["2. After get(1) — Key 1 Moves to Tail (MRU)"]
        direction LR
        H2(("head (LRU)")) --> N2_2["[2: 'B']"] <--> N3_2["[3: 'C']"] <--> N1_2["[1: 'A']"] <-- T2(("tail (MRU)"))
    end

    subgraph Step3["3. After put(4, 'D') — Size 4 > 3 -> Evicts head [2: 'B']!"]
        direction LR
        H3(("head (LRU)")) --> N3_3["[3: 'C']"] <--> N1_3["[1: 'A']"] <--> N4_3["[4: 'D']"] <-- T3(("tail (MRU)"))
    end

    Step1 ==>|"get(1)"| Step2 ==>|"put(4, 'D') + removeEldestEntry()"| Step3
```

#### Production $O(1)$ LRU Cache Implementation (`removeEldestEntry`)

`LinkedHashMap` invokes `protected boolean removeEldestEntry(Map.Entry<K, V> eldest)` automatically after every insertion. Returning `size() > maxCapacity` evicts the `head` (LRU) entry in $O(1)$ time:

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxCapacity;

    public LRUCache(int maxCapacity) {
        // Pre-size capacity using (maxCapacity / 0.75f) + 1 to prevent rehashing!
        // accessOrder = true enables automatic LRU reordering on get() and put()
        super((int) (maxCapacity / 0.75f) + 1, 0.75f, true);
        this.maxCapacity = maxCapacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        // Triggered automatically after every put() / putAll()
        return size() > maxCapacity;
    }

    public static void main(String[] args) {
        LRUCache<Integer, String> cache = new LRUCache<>(3);
        cache.put(1, "Profile_1"); // Order: [1]
        cache.put(2, "Profile_2"); // Order: [1, 2]
        cache.put(3, "Profile_3"); // Order: [1, 2, 3]

        // Accessing key 1 promotes it to Most Recently Used (tail)
        System.out.println("Fetched: " + cache.get(1)); // Order: [2, 3, 1]

        // Inserting key 4 exceeds maxCapacity (3) -> automatically evicts key 2 (head)!
        cache.put(4, "Profile_4"); // Order: [3, 1, 4]

        System.out.println("Contains evicted key 2? " + cache.containsKey(2)); // false
        System.out.println("Current LRU -> MRU Cache: " + cache);
        // Output: {3=Profile_3, 1=Profile_1, 4=Profile_4}
    }
}
```

---

## Part 2: Hash Functions — `h(x) = x % 10` & Java Internals

A **Hash Function** $h: U \rightarrow \{0, 1, \dots, M-1\}$ is a deterministic mathematical function that maps an input key $x$ into a fixed-range bucket index in a Hash Table of size $M$.

### 2.1 Step-by-Step Trace of the Classic Modulo Hash Function: $h(x) = x \bmod 10$

Suppose we have a Hash Table of size **$M = 10$** (indices `0` through `9`) using **Separate Chaining** and the division hash function:

$$h(x) = x \bmod 10$$

Let us insert the keys **`24, 19, 37, 44, 50, 14`**:

| Input Key ($x$) | Hash Calculation ($h(x) = x \bmod 10$) | Target Bucket Index | Collision? | Bucket State After Insertion |
| :--- | :--- | :---: | :---: | :--- |
| **`24`** | $24 \bmod 10$ | **`4`** | No | `table[4] -> [24]` |
| **`19`** | $19 \bmod 10$ | **`9`** | No | `table[9] -> [19]` |
| **`37`** | $37 \bmod 10$ | **`7`** | No | `table[7] -> [37]` |
| **`44`** | $44 \bmod 10$ | **`4`** | **Yes!** (`24` is at `[4]`) | `table[4] -> [24] -> [44]` |
| **`50`** | $50 \bmod 10$ | **`0`** | No | `table[0] -> [50]` |
| **`14`** | $14 \bmod 10$ | **`4`** | **Yes!** (`24, 44` at `[4]`) | `table[4] -> [24] -> [44] -> [14]` |

```mermaid
flowchart LR
    subgraph Keys["Incoming Keys"]
        direction TB
        K1["x = 50 ──► 50 % 10 = 0"]
        K2["x = 24 ──► 24 % 10 = 4"]
        K3["x = 44 ──► 44 % 10 = 4 (Collision!)"]
        K4["x = 14 ──► 14 % 10 = 4 (Collision!)"]
        K5["x = 37 ──► 37 % 10 = 7"]
        K6["x = 19 ──► 19 % 10 = 9"]
    end

    subgraph HashTable["Hash Table Array (Size M = 10)"]
        direction TB
        B0["[0]"]
        B1["[1]: null"]
        B2["[2]: null"]
        B3["[3]: null"]
        B4["[4]"]
        B5["[5..6]: null"]
        B7["[7]"]
        B8["[8]: null"]
        B9["[9]"]
    end

    subgraph Chain4["Bucket [4] Linked Chain"]
        direction LR
        C1["24"] --> C2["44"] --> C3["14"] --> CN["null"]
    end

    B0 --> N50["50"]
    B4 --> C1
    B7 --> N37["37"]
    B9 --> N19["19"]
```

> **Why Prime Table Sizes Matter for $h(x) = x \bmod M$:** Notice how `24`, `44`, and `14` all collided at index `4` because they share the same last digit in base 10! In general, if $M$ shares a common factor with patterns in your keys (like multiples of $10$), clustering occurs. Choosing $M$ as a **prime number** (e.g., $h(x) = x \bmod 11$) or using **bit-spreading + power-of-2 masking** distributes keys much more uniformly.

---

### 2.2 Four Pillars of an Ideal Hash Function

1. **Determinism:** Identical inputs *must* always produce identical outputs ($x_1 = x_2 \implies h(x_1) = h(x_2)$).
2. **Uniformity (Avalanche Effect):** Changing a single bit in the input should flip roughly **50% of the output bits**, spreading keys evenly across all buckets to minimize collisions.
3. **Efficiency:** Must execute in $O(1)$ for fixed-size primitives or $O(|k|)$ linear time for strings/arrays.
4. **Pre-image / Collision Resistance *(Security-critical contexts)*:** It should be computationally infeasible for an attacker to craft thousands of distinct keys that collide in the same bucket (**Hash-Flooding DoS**).

---

### 2.3 Other Classic Hash Formulas & Java's `HashMap` Perturbation

#### A. Multiplication Method (Fibonacci Hashing)
$$h(k) = \lfloor m \cdot ((k \cdot A) \bmod 1) \rfloor, \quad A = \frac{\sqrt{5} - 1}{2} \approx 0.6180339887$$
*(Used internally by Java's `ThreadLocalMap` via the magic constant `0x61c88647` to scatter sequential thread-local IDs with zero collisions!)*

#### B. Polynomial Rolling Hash (Used in Java's `String.hashCode()`)
$$h(s) = \sum_{i=0}^{n-1} s[i] \cdot 31^{n - 1 - i} = s[0]\cdot 31^{n-1} + s[1]\cdot 31^{n-2} + \dots + s[n-1]$$
* **Why base $p = 31$?** $31$ is an odd prime, and the JVM JIT compiler optimizes `31 * h` into `(h << 5) - h` (one bit-shift and one subtraction).

#### C. Java's `HashMap` Bit-Spreading + Power-of-2 Index Formula
```java
static final int hash(Object key) {
    int h;
    // Spreads upper 16 bits into lower 16 bits using XOR + unsigned right shift
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
// Bucket index for power-of-2 capacity N:
// int index = (N - 1) & hash(key);
```

---

### 2.4 Categories of Hash Functions in Software Engineering

| Category | Examples | Output Size | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **In-Memory Data Structure Hashes** | $h(x) = x \bmod m$, Java `Objects.hash()`, MurmurHash3, xxHash | 32-bit / 64-bit | `HashMap`, `LinkedHashMap`, Bloom Filters, Distributed Partitioning |
| **Checksums (Error Detection)** | CRC32, Adler-32 | 32-bit | Network packets, ZIP/PNG file integrity verification |
| **Cryptographic Hash Functions** | SHA-256, SHA-3, BLAKE3 | 256-bit / 512-bit | Digital signatures, Git commit IDs, TLS certificates |
| **Password Hashing (Slow / Salted)** | Argon2id, bcrypt, PBKDF2 | Configurable | Secure credential storage (intentionally slow + salted to defeat GPU brute-force) |

---

## Part 3: Java Lambdas (`->`) — Functional Programming & Collection Integration

Introduced in **Java 8**, a **Lambda Expression** is an anonymous function (a block of code with parameters and a return value) that can be passed as an argument to methods or stored in variables typed as a **Functional Interface**.

### 3.1 Anatomy of a Lambda Expression

```java
// Full explicit syntax:
(Integer a, Integer b) -> { return Integer.compare(a, b); }

// Type-inferred & concise expression body (Idiomatic Java):
(a, b) -> Integer.compare(a, b)

// Single parameter (parentheses optional):
name -> System.out.println(name)

// Zero parameters:
() -> System.out.println("Task executed!")
```

```mermaid
flowchart LR
    PARAMS["Parameter List\n(a, b)"] --> ARROW["Arrow Token\n->"]
    ARROW --> BODY["Expression or Block Body\nInteger.compare(a, b)"]
    BODY --> FI["Target Type: Functional Interface\n(e.g., Comparator<Integer>)"]
```

---

### 3.2 Built-in Functional Interfaces (`java.util.function`)

A **Functional Interface** (`@FunctionalInterface`) is any interface with **exactly one abstract method** (SAM — Single Abstract Method).

| Built-in Interface | Abstract Method | Signature | Common Usage in Collections |
| :--- | :--- | :--- | :--- |
| **`Predicate<T>`** | `boolean test(T t)` | `T -> boolean` | `list.removeIf(s -> s.isEmpty())`, `stream.filter(...)` |
| **`Function<T, R>`** | `R apply(T t)` | `T -> R` | `map.computeIfAbsent(k, key -> new ArrayList<>())`, `stream.map(...)` |
| **`BiFunction<T, U, R>`** | `R apply(T t, U u)` | `(T, U) -> R` | `map.merge(k, 1, (oldV, newV) -> oldV + newV)` |
| **`Consumer<T>`** | `void accept(T t)` | `T -> void` | `list.forEach(item -> System.out.println(item))` |
| **`BiConsumer<T, U>`** | `void accept(T t, U u)` | `(T, U) -> void` | `map.forEach((k, v) -> System.out.println(k + "=" + v))` |
| **`Supplier<T>`** | `T get()` | `() -> T` | `Optional.orElseGet(() -> createDefault())` |
| **`UnaryOperator<T>`** | `T apply(T t)` | `T -> T` | `list.replaceAll(s -> s.toUpperCase())` |
| **`Comparator<T>`** | `int compare(T o1, T o2)` | `(T, T) -> int` | `new TreeSet<>((a, b) -> b.compareTo(a))` |

---

### 3.3 `invokedynamic` Internals, Variable Capture & Method References (`::`)

1. **`invokedynamic` Optimization:** Unlike anonymous inner classes (`new Runnable() { ... }`), which generate extra `.class` files and allocate a new object on every execution, lambdas use the JVM **`invokedynamic`** instruction and `LambdaMetafactory`. Stateless lambdas are instantiated once as a **cached singleton**.
2. **Effectively Final Variable Capture:** Lambdas can capture local variables from an enclosing method **only if they are `final` or *effectively final*** (never reassigned after initialization), preventing stale-copy and concurrency bugs across stack frames.
3. **Method References (`::`):**
   * **Static:** `Integer::parseInt` $\equiv$ `s -> Integer.parseInt(s)`
   * **Bound Instance:** `System.out::println` $\equiv$ `x -> System.out.println(x)`
   * **Unbound Instance:** `String::toLowerCase` $\equiv$ `s -> s.toLowerCase()`
   * **Constructor:** `ArrayList::new` $\equiv$ `() -> new ArrayList<>()`

---

### 3.4 Putting It All Together: `LinkedHashMap` (LRU) + Custom Hash + Lambdas

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class UnifiedMasteryExample {

    // Custom key using h(x) = id % 10 style modulo hash distribution
    record BucketKey(int id, String label) {
        @Override
        public int hashCode() {
            return id % 10; // Intentionally maps keys ending in same digit to same bucket!
        }
    }

    // Generic O(1) LRU Cache backed by LinkedHashMap
    static class LRUCache<K, V> extends LinkedHashMap<K, V> {
        private final int maxSize;

        LRUCache(int maxSize) {
            super((int) (maxSize / 0.75f) + 1, 0.75f, true); // accessOrder = true
            this.maxSize = maxSize;
        }

        @Override
        protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
            return size() > maxSize;
        }
    }

    public static void main(String[] args) {
        LRUCache<BucketKey, List<String>> lruCache = new LRUCache<>(2);

        BucketKey k1 = new BucketKey(24, "Alpha"); // 24 % 10 = 4
        BucketKey k2 = new BucketKey(44, "Beta");  // 44 % 10 = 4 (Collides in bucket 4, distinct equals!)
        BucketKey k3 = new BucketKey(19, "Gamma"); // 19 % 10 = 9

        // 1. Using Lambda (Function<K, V>) with computeIfAbsent
        lruCache.computeIfAbsent(k1, k -> new ArrayList<>()).add("Event_1");
        lruCache.computeIfAbsent(k2, k -> new ArrayList<>()).add("Event_2");

        // 2. Access k1 -> k1 becomes Most Recently Used; k2 becomes Least Recently Used
        lruCache.get(k1);

        // 3. Insert k3 -> capacity (2) exceeded -> evicts k2 (LRU)!
        lruCache.computeIfAbsent(k3, k -> new ArrayList<>()).add("Event_3");

        // 4. Using Lambda (BiConsumer<K, V>) with forEach
        System.out.println("=== Surviving LRU Cache Entries (LRU -> MRU) ===");
        lruCache.forEach((key, events) ->
            System.out.println("Key " + key.id() + " (" + key.label() + ") -> " + events)
        );
    }
}
```