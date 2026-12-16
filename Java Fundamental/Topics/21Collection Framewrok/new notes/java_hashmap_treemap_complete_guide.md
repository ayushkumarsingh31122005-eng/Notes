# Java `HashMap` & `TreeMap` — Complete Architectural, Methods & Practical Guide

In the Java Collections Framework, **`Map<K, V>`** represents a key-value associative dictionary where **every key is unique** and maps to at most one value. Notably, `Map` does **not** extend `Collection`—it forms its own top-level hierarchy, with **`HashMap`** and **`TreeMap`** serving as its two most important implementations.

---

## 1. Unified Class Hierarchy & Core Interfaces

```mermaid
classDiagram
    class Map~K, V~ {
        <<interface>>
        +put(K, V) V
        +get(Object) V
        +remove(Object) V
        +containsKey(Object) boolean
        +keySet() Set~K~
        +values() Collection~V~
        +entrySet() Set~Map.Entry~K,V~~
    }
    class SortedMap~K, V~ {
        <<interface>>
        +firstKey() K
        +lastKey() K
        +headMap(K) SortedMap~K, V~
        +tailMap(K) SortedMap~K, V~
        +subMap(K, K) SortedMap~K, V~
    }
    class NavigableMap~K, V~ {
        <<interface>>
        +lowerEntry(K) Map.Entry~K, V~
        +floorEntry(K) Map.Entry~K, V~
        +ceilingEntry(K) Map.Entry~K, V~
        +higherEntry(K) Map.Entry~K, V~
        +pollFirstEntry() Map.Entry~K, V~
        +pollLastEntry() Map.Entry~K, V~
        +descendingMap() NavigableMap~K, V~
    }
    class AbstractMap~K, V~ {
        <<abstract>>
    }
    class HashMap~K, V~ {
        -transient Node~K,V~[] table
        -transient int size
        -int threshold
        -final float loadFactor
    }
    class LinkedHashMap~K, V~ {
        <<subclass>>
    }
    class TreeMap~K, V~ {
        -Comparator~? super K~ comparator
        -transient Entry~K,V~ root
        -transient int size
    }

    Map <|-- SortedMap
    SortedMap <|-- NavigableMap
    Map <|.. AbstractMap
    AbstractMap <|-- HashMap
    HashMap <|-- LinkedHashMap
    AbstractMap <|-- TreeMap
    NavigableMap <|.. TreeMap
```

---

## 2. Deep Dive into `HashMap<K, V>`

`HashMap` (introduced in **Java 1.2**, majorly overhauled in **Java 8**) is a **Hash Table** implementation of `Map` providing **$O(1)$ average-time** `get`, `put`, and `remove` operations.

### A. Internal Architecture: Array + Linked List + Red-Black Tree

Under the hood, `HashMap` maintains a power-of-two array `Node<K, V>[] table` (default initial capacity **`16`**, default load factor **`0.75f`**).

```java
// Internal Node inside java.util.HashMap
static class Node<K, V> implements Map.Entry<K, V> {
    final int hash;    // Cached spread hash: (h = key.hashCode()) ^ (h >>> 16)
    final K key;       // Immutable reference to Key
    V value;           // Associated Value
    Node<K, V> next;   // Pointer to next colliding node in bucket
}
```

#### How `put(K key, V value)` Works Step-by-Step:
1. **Hash & Spread:** Compute `hash = (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16)`. (`null` keys always map to **bucket `0`**).
2. **Bucket Index:** Compute `index = (table.length - 1) & hash`.
3. **Empty Bucket:** If `table[index] == null`, insert a new `Node` directly at `table[index]`.
4. **Collision Resolution:**
   * If `table[index]` is occupied, check if the existing key matches (`e.hash == hash && (e.key == key || key.equals(e.key))`). If so, overwrite `e.value` and return the old value.
   * Otherwise, traverse the linked list (or Red-Black `TreeNode` if treeified) and append the new node.
5. **Java 8+ Treeification:** If a single bucket reaches **`TREEIFY_THRESHOLD = 8`** nodes *and* `table.length >= 64` (`MIN_TREEIFY_CAPACITY`), the bucket converts from a linked list ($O(n)$) into a balanced **Red-Black Tree** ($O(\log n)$) to prevent HashDoS attacks. (If `table.length < 64`, it resizes the table instead).
6. **Rehashing:** If `++size > threshold` (`capacity * 0.75`), `resize()` doubles the table capacity ($2N$) and redistributes nodes in $O(1)$ per node using `(e.hash & oldCap) == 0`.

```mermaid
flowchart LR
    subgraph Table["HashMap Node[] table (Capacity = 16, Load Factor = 0.75)"]
        direction TB
        B0["[0]: Node(null, 'Default')"]
        B1["[1]: null"]
        B2["[2]"]
        B3["[3]: null"]
        B4["[4]"]
        B5["[5..15]: null"]
    end

    subgraph ListBucket["Bucket [2]: Singly-Linked List (< 8 Nodes)"]
        direction LR
        N1["Node('Java', 1995)"] --> N2["Node('Go', 2009)"] --> N_NULL["null"]
    end

    subgraph TreeBucket["Bucket [4]: Red-Black Tree (>= 8 Nodes & Cap >= 64)"]
        direction TB
        TR["TreeNode (Root)"] --> TL["TreeNode (Left)"]
        TR --> T_R["TreeNode (Right)"]
    end

    B2 --> N1
    B4 --> TR
```

### B. `HashMap` Rules & Characteristics
* **Keys:** Unique; allows **one `null` key** (always placed at bucket `0`).
* **Values:** Duplicates allowed; allows **multiple `null` values**.
* **Ordering:** Completely **unordered** (iteration order depends on hash buckets and changes on resize).
* **Thread Safety:** **Not thread-safe** (fail-fast `modCount` iterators). Use `ConcurrentHashMap` in multi-threaded code.

---

## 3. Deep Dive into `TreeMap<K, V>`

`TreeMap` (introduced in **Java 1.2**, enhanced with `NavigableMap` in **Java 1.6**) is a **Red-Black Self-Balancing Binary Search Tree** implementation of `NavigableMap`. Every entry is stored in **strictly sorted key order** (`Comparable` natural ordering or custom `Comparator`), guaranteeing **$O(\log n)$** worst-case time for all core operations.

### A. Internal Architecture: Red-Black Tree of `Entry<K, V>` Nodes

Unlike `HashMap` (which uses an array of buckets and `hashCode()`/`equals()`), `TreeMap` has **no bucket array** and never calls `hashCode()`. Instead, it maintains a single `Entry<K, V> root` pointer and compares keys using `compareTo()` or `compare()`.

```java
// Internal Entry node inside java.util.TreeMap
static final class Entry<K, V> implements Map.Entry<K, V> {
    K key;
    V value;
    Entry<K, V> left;
    Entry<K, V> right;
    Entry<K, V> parent;
    boolean color = BLACK;
}
```

```mermaid
flowchart TB
    subgraph RBT["TreeMap Red-Black Tree (Keys Sorted In-Order: 10 → 20 → 30 → 40 → 50)"]
        direction TB
        E30(["Key: 30 | Val: 'C'\n(BLACK Root)"])
        E20(["Key: 20 | Val: 'B'\n(BLACK)"])
        E40(["Key: 40 | Val: 'D'\n(BLACK)"])
        E10(["Key: 10 | Val: 'A'\n(RED)"])
        E50(["Key: 50 | Val: 'E'\n(RED)"])

        E30 --> E20
        E30 --> E40
        E20 --> E10
        E40 --> E50
    end

    style E30 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style E20 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style E40 fill:#1e293b,color:#ffffff,stroke:#0f172a,stroke-width:2px
    style E10 fill:#dc2626,color:#ffffff,stroke:#991b1b,stroke-width:2px
    style E50 fill:#dc2626,color:#ffffff,stroke:#991b1b,stroke-width:2px
```

### B. `TreeMap` Rules & Characteristics
* **Keys:** Unique (determined solely by `compareTo() == 0` or `compare() == 0`). **Prohibits `null` keys** (`NullPointerException`), though a custom `Comparator.nullsFirst(...)` can handle `null`s if explicitly configured.
* **Values:** Duplicates allowed; permits **multiple `null` values**.
* **Ordering:** Strictly **sorted by key** (ascending by default).
* **Thread Safety:** **Not thread-safe**. Use `ConcurrentSkipListMap` for concurrent sorted maps.

---

## 4. Complete Catalog of All `Map` Operations & Methods (With Java Code)

Both `HashMap` and `TreeMap` share the full `Map` API (plus Java 8+ functional default methods), while `TreeMap` adds `SortedMap` and `NavigableMap` methods.

### Category 1: Insertion & Conditional Put Operations (`put`, `putAll`, `putIfAbsent`)
* `V put(K key, V value)`: Inserts `(key, value)` or overwrites existing value; returns **previous value** (or `null` if key was new).
* `void putAll(Map<? extends K, ? extends V> m)`: Copies all mappings from `m` into this map.
* `V putIfAbsent(K key, V value)`: Inserts **only if** `key` is absent or mapped to `null`; returns current/previous value.

```java
Map<String, Integer> scores = new HashMap<>();

System.out.println(scores.put("Alice", 90));        // null (new key)
System.out.println(scores.put("Alice", 95));        // 90 (returns overwritten value!)
System.out.println(scores.putIfAbsent("Alice", 50)); // 95 (not overwritten!)
System.out.println(scores.putIfAbsent("Bob", 88));   // null (inserted!)

scores.putAll(Map.of("Charlie", 82, "Diana", 91));
```

### Category 2: Retrieval & Inspection Operations (`get`, `getOrDefault`, `containsKey`, `containsValue`, `size`, `isEmpty`)
* `V get(Object key)`: Returns mapped value, or `null` if absent.
* `V getOrDefault(Object key, V defaultValue)`: Returns mapped value, or `defaultValue` if key is absent.
* `boolean containsKey(Object key)`: $O(1)$ avg in `HashMap`; $O(\log n)$ in `TreeMap`.
* `boolean containsValue(Object value)`: **$O(n)$** linear scan in **both** `HashMap` and `TreeMap` (maps index keys, not values!).
* `int size()` / `boolean isEmpty()`: Returns entry count / checks if empty ($O(1)$).

```java
int aliceScore = scores.get("Alice");                    // 95
int eveScore   = scores.getOrDefault("Eve", 0);          // 0 (avoids NullPointerException!)
boolean hasBob = scores.containsKey("Bob");              // true
boolean has100 = scores.containsValue(100);              // false — O(n) scan!
```

### Category 3: Removal & Replacement Operations (`remove`, `replace`, `replaceAll`, `clear`)
* `V remove(Object key)`: Removes entry for `key`; returns previous value (or `null`).
* `boolean remove(Object key, Object value)`: Removes entry **only if** `key` is currently mapped to `value`.
* `V replace(K key, V value)`: Replaces value **only if** `key` is already present.
* `boolean replace(K key, V oldValue, V newValue)`: Atomic-style compare-and-swap value replacement.
* `void replaceAll(BiFunction<? super K, ? super V, ? extends V> fn)`: Updates every value in-place.
* `void clear()`: Removes all entries ($O(N)$ in `HashMap`, $O(1)$ root unlink in `TreeMap`).

```java
scores.remove("Charlie");                    // Removes Charlie -> returns 82
boolean removed = scores.remove("Bob", 50);  // false (Bob's score is 88, not 50)
scores.replace("Bob", 88, 92);               // true -> updates Bob to 92
scores.replaceAll((name, score) -> score + 5); // Adds 5 bonus points to everyone!
```

### Category 4: Java 8+ Atomic Compute & Merge Operations (`compute`, `computeIfAbsent`, `computeIfPresent`, `merge`)
These methods eliminate verbose `if (map.containsKey(...))` boilerplate—essential for frequency counting, grouping, and memoization:

* `V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFn)`: If key is absent (or `null`), computes value from `key`, inserts it, and returns it.
* `V computeIfPresent(K key, BiFunction<? super K, ? super V, ? extends V> remappingFn)`: If key is present and non-null, recomputes new value (removes key if function returns `null`).
* `V compute(K key, BiFunction<? super K, ? super V, ? extends V> remappingFn)`: Always runs function with `(key, currentVal)` (`currentVal` is `null` if absent).
* `V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFn)`: If absent, sets `value`; if present, combines `oldValue` and `value` using `remappingFn`.

```java
// 1. Word Frequency Counter using merge() (Cleanest idiomatic Java!)
Map<String, Integer> freq = new HashMap<>();
for (String word : new String[]{"java", "spring", "java", "kafka", "java"}) {
    freq.merge(word, 1, Integer::sum); // {spring=1, java=3, kafka=1}
}

// 2. Adjacency List / Grouping using computeIfAbsent()
Map<String, List<String>> deptEmployees = new HashMap<>();
deptEmployees.computeIfAbsent("Engineering", k -> new ArrayList<>()).add("Rohan");
deptEmployees.computeIfAbsent("Engineering", k -> new ArrayList<>()).add("Ananya");

// 3. Conditional Update using computeIfPresent()
freq.computeIfPresent("java", (k, count) -> count * 10); // java -> 30
```

### Category 5: Collection Views & Iteration (`keySet`, `values`, `entrySet`, `forEach`)
Every `Map` exposes **three live-backed collection views** (modifying the view modifies the underlying map):
1. `Set<K> keySet()`: Set of all unique keys.
2. `Collection<V> values()`: Collection of all values (may contain duplicates).
3. `Set<Map.Entry<K, V>> entrySet()`: Set of key-value pairs (**fastest way to iterate** because you avoid calling `map.get(key)` repeatedly!).

```java
// 1. Fastest Iteration: entrySet() (Avoids O(1)/O(log n) lookup per key!)
for (Map.Entry<String, Integer> entry : freq.entrySet()) {
    System.out.println(entry.getKey() + " => " + entry.getValue());
}

// 2. Java 8+ BiConsumer forEach()
freq.forEach((key, val) -> System.out.println(key + " : " + val));

// 3. Safe removal during iteration via entrySet().removeIf()
freq.entrySet().removeIf(e -> e.getValue() < 2);
```

---

## 5. Exclusive `TreeMap` Operations (`SortedMap` & `NavigableMap`)

`TreeMap` provides **navigation, neighbor search, and live sub-map range views** in $O(\log n)$ time:

```mermaid
flowchart LR
    subgraph Scale["Sorted TreeMap Keys: [ 10='A', 20='B', 30='C', 40='D', 50='E' ] — Target Key = 30"]
        direction LR
        K10["10:'A'"] --- K20["20:'B'\nlowerKey(30) = 20 (< 30)"] --- K30["30:'C'\nfloorKey(30) = 30 (<= 30)\nceilingKey(30) = 30 (>= 30)"] --- K40["40:'D'\nhigherKey(30) = 40 (> 30)"] --- K50["50:'E'"]
    end
```

### Complete Runnable Java Example of `TreeMap` Exclusive Methods

```java
import java.util.Comparator;
import java.util.Map;
import java.util.NavigableMap;
import java.util.TreeMap;

public class TreeMapExclusiveOperations {
    public static void main(String[] args) {
        TreeMap<Integer, String> timeline = new TreeMap<>();
        timeline.put(10, "Init");
        timeline.put(20, "Auth");
        timeline.put(30, "Query");
        timeline.put(40, "Cache");
        timeline.put(50, "Response");

        // 1. ENDPOINT INSPECTION & POLLING (O(log n))
        System.out.println("firstKey():       " + timeline.firstKey());       // 10
        System.out.println("lastEntry():      " + timeline.lastEntry());      // 50=Response
        Map.Entry<Integer, String> first = timeline.pollFirstEntry();         // Removes & returns 10=Init
        timeline.put(10, "Init"); // Restore

        // 2. NEIGHBOR / PROXIMITY QUERIES (Key & Entry variants — O(log n))
        System.out.println("lowerKey(30):     " + timeline.lowerKey(30));     // 20 (strictly < 30)
        System.out.println("floorKey(25):     " + timeline.floorKey(25));     // 20 (greatest <= 25)
        System.out.println("ceilingEntry(25): " + timeline.ceilingEntry(25)); // 30=Query (least >= 25)
        System.out.println("higherKey(30):    " + timeline.higherKey(30));    // 40 (strictly > 30)

        // 3. LIVE SUB-MAP RANGE VIEWS (O(1) creation, backed by original TreeMap!)
        NavigableMap<Integer, String> head = timeline.headMap(30, false);          // {10=Init, 20=Auth}
        NavigableMap<Integer, String> tail = timeline.tailMap(40, true);           // {40=Cache, 50=Response}
        NavigableMap<Integer, String> sub  = timeline.subMap(20, true, 40, false); // {20=Auth, 30=Query}
        System.out.println("subMap [20, 40):  " + sub);

        // 4. REVERSE-ORDER LIVE VIEW (O(1))
        NavigableMap<Integer, String> descMap = timeline.descendingMap();
        System.out.println("descendingMap():  " + descMap); // {50=Response, 40=Cache, 30=Query, 20=Auth, 10=Init}

        // 5. CUSTOM COMPARATOR TREEMAP (Descending keys)
        TreeMap<String, Integer> reverseKeys = new TreeMap<>(Comparator.reverseOrder());
        reverseKeys.put("Apple", 1);
        reverseKeys.put("Zebra", 2);
        System.out.println("Reverse Keys:     " + reverseKeys); // {Zebra=2, Apple=1}
    }
}
```

---

## 6. Side-by-Side Comparison: `HashMap` vs. `LinkedHashMap` vs. `TreeMap`

| Feature | `HashMap` | `LinkedHashMap` | `TreeMap` |
| :--- | :--- | :--- | :--- |
| **Underlying Data Structure** | Array of Buckets + LinkedList / Red-Black Tree | `HashMap` + Doubly-Linked List across entries | Red-Black Self-Balancing Binary Search Tree |
| **Key Ordering** | **None** (Unordered) | **Insertion Order** or **Access Order** (LRU) | **Strictly Sorted Order** (`Comparable` / `Comparator`) |
| **`get` / `put` / `remove` / `containsKey`** | **$O(1)$ average** ($O(\log n)$ worst in Java 8+) | **$O(1)$ average** ($O(\log n)$ worst in Java 8+) | **$O(\log n)$ guaranteed** |
| **`containsValue`** | $O(n)$ | $O(n)$ | $O(n)$ |
| **Range & Neighbor Queries** | **No** | **No** | **Yes** (`floorEntry`, `ceilingKey`, `subMap`, etc.) |
| **`null` Keys Allowed?** | **Yes** (1 `null` key at bucket `0`) | **Yes** (1 `null` key) | **No** (`NullPointerException`) |
| **`null` Values Allowed?** | **Yes** (multiple) | **Yes** (multiple) | **Yes** (multiple) |
| **Key Contract Required** | `hashCode()` + `equals()` | `hashCode()` + `equals()` | `Comparable` or `Comparator` (`compareTo() == 0`) |
| **Memory Overhead** | **Lowest** (`Node`: 32 bytes) | Medium (`Entry`: 40 bytes — adds `before`/`after`) | **Highest** (`Entry`: 40 bytes + no array packing) |
| **Thread-Safe Alternative** | `ConcurrentHashMap` | `Collections.synchronizedMap(...)` | `ConcurrentSkipListMap` |

---

## 7. Critical Production Pitfalls & Best Practices

1. **Always Make Map Keys Immutable:**
   * In **`HashMap`**, mutating a key field changes its `hashCode()`, stranding the entry in the wrong bucket forever.
   * In **`TreeMap`**, mutating a key field breaks the Binary Search Tree ordering invariant, making lookups fail silently.
   * Always use `String`, `Integer`, `UUID`, or Java `record` classes as map keys.
2. **Pre-size `HashMap` to Avoid Costly Rehashes:**
   * Use **`HashMap.newHashMap(expectedEntries)`** (Java 19+) or `new HashMap<>((int) (expectedEntries / 0.75f) + 1)`.
3. **Never Use `keySet()` + `map.get(k)` to Iterate Over Values:**
   * Calling `map.get(k)` inside a `for (K k : map.keySet())` loop performs a redundant hash lookup (in `HashMap`) or $O(\log n)$ tree walk (in `TreeMap`) on every single iteration. Always iterate using **`map.entrySet()`** or **`map.forEach((k, v) -> ...)`**.
4. **Watch Out for `Comparator` Tie-Breaking in `TreeMap`:**
   * If `comparator.compare(k1, k2) == 0`, `TreeMap` treats `k1` and `k2` as the **exact same key** and overwrites `k1`'s value with `k2`'s value! Always include a unique secondary tie-breaker in custom `TreeMap` comparators.