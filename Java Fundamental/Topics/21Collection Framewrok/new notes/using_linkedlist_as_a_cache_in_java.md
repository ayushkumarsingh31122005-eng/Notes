# Using a `LinkedList` as a Cache in Java — Complete Architectural & DSA Guide

Caching is the technique of storing frequently accessed data in fast in-memory structures so future requests are served immediately without recomputing or hitting slow disk/network storage. Because caches have a **strict memory limit (capacity)**, they require an **eviction policy**—and a **Doubly Linked List** is the foundational data structure behind almost every classic cache eviction policy (**LRU**, **MRU**, **FIFO**, and **LFU**).

## 1. Why a Linked List Fits Cache Design (and Its One Bottleneck)

A cache constantly performs two operations:
1. **Promote (Move to Front/Back):** When an item is accessed (`get`) or updated (`put`), mark it as the **Most Recently Used (MRU)** item.
2. **Evict (Remove from Opposite End):** When the cache exceeds `capacity`, evict the **Least Recently Used (LRU)** (or oldest) item.

### The Core Architectural Insight:

| Operation | Plain `java.util.LinkedList<K>` | Custom `DoublyLinkedList` + `HashMap<K, Node>` |
| :--- | :--- | :--- |
| **Insert at Head / Tail** | $O(1)$ | $O(1)$ |
| **Evict from Head / Tail** | $O(1)$ | $O(1)$ |
| **Find & Promote Existing Key** | **$O(n)$** *(Must scan list linearly via `.remove(key)`)* | **$O(1)$** *(`HashMap` jumps directly to the `Node` reference!)* |

```
flowchart LR
    subgraph Naive["Approach 1: Plain java.util.LinkedList Only — O(n) Lookup"]
        direction LR
        Q1["get(key)"] --> SCAN["Linear Scan from Head to Tail\nlist.remove(key) ──► O(n)"] --> ADD1["list.addLast(key) ──► O(1)"]
    end

    subgraph Optimal["Approach 2: HashMap + Custom Doubly Linked List — True O(1)"]
        direction LR
        Q2["get(key)"] --> MAP["HashMap.get(key) ──► O(1)\nDirect Pointer to Node"] --> REWIRE["Unlink & Move Node to Head\n4 Pointer Updates ──► O(1)"]
    end

```

> **Key Takeaway:** Using `java.util.LinkedList` alone gives $O(n)$ cache hits because `list.remove(Object o)` scans nodes one by one. Combining a **`HashMap<K, Node>`** (for $O(1)$ key lookup) with a **Doubly Linked List** (for $O(1)$ node removal and insertion) yields the industry-standard **$O(1)$ LRU Cache** (which is also how Java's `LinkedHashMap` works internally!).

## 2. Approach 1: Using Built-in `java.util.LinkedList` (Simple FIFO / Small LRU Cache)

When the cache capacity is very small (e.g., `capacity <= 50`) or you want a clean **FIFO (First-In, First-Out)** cache without writing custom node classes, `java.util.LinkedList` can be paired with a `HashMap<K, V>`:

```
import java.util.HashMap;
import java.util.LinkedList;
import java.util.Map;

public class BuiltInLinkedListLRUCache<K, V> {
    private final int capacity;
    private final Map<K, V> dataMap;
    private final LinkedList<K> accessOrderList; // Head = LRU (Oldest), Tail = MRU (Newest)

    public BuiltInLinkedListLRUCache(int capacity) {
        this.capacity = capacity;
        this.dataMap = new HashMap<>(capacity);
        this.accessOrderList = new LinkedList<>();
    }

    public V get(K key) {
        if (!dataMap.containsKey(key)) {
            return null; // Cache Miss
        }
        // Cache Hit: Move key to tail (MRU). Note: remove(Object) takes O(n) scan!
        accessOrderList.remove(key);
        accessOrderList.addLast(key);
        return dataMap.get(key);
    }

    public void put(K key, V value) {
        if (dataMap.containsKey(key)) {
            dataMap.put(key, value);
            accessOrderList.remove(key);      // O(n) scan
            accessOrderList.addLast(key);     // O(1)
            return;
        }

        // If full, evict the Least Recently Used key from the head in O(1)
        if (dataMap.size() >= capacity) {
            K lruKey = accessOrderList.removeFirst(); // O(1)
            dataMap.remove(lruKey);                   // O(1)
        }

        dataMap.put(key, value);
        accessOrderList.addLast(key); // O(1)
    }

    @Override
    public String toString() {
        return "LRU -> MRU Order: " + accessOrderList + " | Values: " + dataMap;
    }

    public static void main(String[] args) {
        BuiltInLinkedListLRUCache<Integer, String> cache = new BuiltInLinkedListLRUCache<>(3);
        cache.put(1, "Page_A");
        cache.put(2, "Page_B");
        cache.put(3, "Page_C");
        System.out.println(cache); // LRU -> MRU: [1, 2, 3]

        cache.get(1);              // Promotes 1 to MRU
        System.out.println(cache); // LRU -> MRU: [2, 3, 1]

        cache.put(4, "Page_D");    // Evicts 2 (LRU)!
        System.out.println(cache); // LRU -> MRU: [3, 1, 4]
    }
}

```

## 3. Approach 2: Production-Grade $O(1)$ LRU Cache (Custom Doubly Linked List + `HashMap`)

To eliminate the $O(n)$ scan of `LinkedList.remove(key)`, we build our own **Doubly Linked List** using **Sentinel Dummy `head` and `tail` nodes** and store direct references to each `Node` inside a `HashMap<K, Node>`.

### Architectural Diagram: `HashMap` + Sentinel Doubly Linked List

```
flowchart TB
    subgraph HashMap["HashMap<K, Node> (O(1) Direct Node Lookup)"]
        direction LR
        M1["Key: 1"]
        M2["Key: 2"]
        M3["Key: 3"]
    end

    subgraph DLL["Doubly Linked List with Sentinel Dummy Head & Tail"]
        direction LR
        HEAD(["DUMMY HEAD\n(MRU Side)"])
        N3["Node(3, 'C')\nMost Recently Used"]
        N1["Node(1, 'A')"]
        N2["Node(2, 'B')\nLeast Recently Used"]
        TAIL(["DUMMY TAIL\n(LRU Side)"])

        HEAD <--> N3
        N3 <--> N1
        N1 <--> N2
        N2 <--> TAIL
    end

    M3 -.->|O(1) ref| N3
    M1 -.->|O(1) ref| N1
    M2 -.->|O(1) ref| N2

```

### Why Sentinel Dummy `head` and `tail` Nodes Are Essential:

Without dummy boundary nodes, every insertion or deletion requires tedious `if (head == null)` or `if (node == tail)` null-checks. With dummy `head` and `tail` nodes permanently linked (`head.next = tail`, `tail.prev = head`), **every real node always has a non-null `prev` and non-null `next`**, reducing removal and head-insertion to 4 clean pointer assignments!

### Step-by-Step Pointer Rewiring Mechanics ($O(1)$)

```
flowchart LR
    subgraph Unlink["1. removeNode(node) — O(1)"]
        direction LR
        U1["node.prev.next = node.next\nnode.next.prev = node.prev"]
    end

    subgraph InsertHead["2. addToHead(node) — O(1)"]
        direction LR
        I1["node.next = head.next\nnode.prev = head\nhead.next.prev = node\nhead.next = node"]
    end

    Unlink ==>|"moveToHead(node)"| InsertHead

```

### Complete Runnable Java Implementation ($O(1)$ `get` & `put`)

```
import java.util.HashMap;
import java.util.Map;

public class OptimalLRUCache<K, V> {

    // Doubly Linked List Node storing both Key and Value
    // (Key is stored inside Node so we know which key to delete from HashMap on eviction!)
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> prev;
        Node<K, V> next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> cacheMap;
    private final Node<K, V> head; // Dummy MRU boundary
    private final Node<K, V> tail; // Dummy LRU boundary

    public OptimalLRUCache(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Cache capacity must be positive");
        }
        this.capacity = capacity;
        this.cacheMap = new HashMap<>((int) (capacity / 0.75f) + 1);

        // Initialize empty sentinel doubly-linked list: head <-> tail
        this.head = new Node<>(null, null);
        this.tail = new Node<>(null, null);
        this.head.next = this.tail;
        this.tail.prev = this.head;
    }

    // O(1) Lookup
    public V get(K key) {
        Node<K, V> node = cacheMap.get(key);
        if (node == null) {
            return null; // Cache Miss
        }
        // Cache Hit: Move accessed node to front (MRU) in O(1)
        moveToHead(node);
        return node.value;
    }

    // O(1) Insert / Update
    public void put(K key, V value) {
        Node<K, V> existingNode = cacheMap.get(key);

        if (existingNode != null) {
            // Update value in-place and promote to MRU
            existingNode.value = value;
            moveToHead(existingNode);
            return;
        }

        // Evict Least Recently Used node (tail.prev) if at capacity
        if (cacheMap.size() == capacity) {
            Node<K, V> lruNode = tail.prev;
            removeNode(lruNode);
            cacheMap.remove(lruNode.key); // Requires key stored in Node!
        }

        // Insert new node at MRU position (head.next)
        Node<K, V> newNode = new Node<>(key, value);
        cacheMap.put(key, newNode);
        addToHead(newNode);
    }

    // --- Helper Pointer Operations (All strictly O(1)) ---

    private void addToHead(Node<K, V> node) {
        node.prev = head;
        node.next = head.next;
        head.next.prev = node;
        head.next = node;
    }

    private void removeNode(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void moveToHead(Node<K, V> node) {
        removeNode(node);
        addToHead(node);
    }

    public void printCacheState() {
        StringBuilder sb = new StringBuilder("MRU -> ");
        Node<K, V> curr = head.next;
        while (curr != tail) {
            sb.append("[").append(curr.key).append("=").append(curr.value).append("] ");
            curr = curr.next;
        }
        sb.append("<- LRU");
        System.out.println(sb);
    }

    public static void main(String[] args) {
        OptimalLRUCache<Integer, String> lru = new OptimalLRUCache<>(3);

        lru.put(101, "Dashboard");
        lru.put(102, "Analytics");
        lru.put(103, "Settings");
        lru.printCacheState(); // MRU -> [103=Settings] [102=Analytics] [101=Dashboard] <- LRU

        // Access 101 -> Moves to MRU in O(1)
        lru.get(101);
        lru.printCacheState(); // MRU -> [101=Dashboard] [103=Settings] [102=Analytics] <- LRU

        // Add 104 -> Evicts 102 (tail.prev) in O(1)
        lru.put(104, "Billing");
        lru.printCacheState(); // MRU -> [104=Billing] [101=Dashboard] [103=Settings] <- LRU
    }
}

```

## 4. Other Cache Policies Powered by Linked Lists

| Eviction Policy | Linked List Behavior | Best Real-World Use Case |
| :--- | :--- | :--- |
| **FIFO (First-In, First-Out)** | Insert at `tail`; evict from `head`. `get()` does **not** reorder nodes. | Simple streaming buffers, time-window ring logs. |
| **LRU (Least Recently Used)** | Insert at `head`; `get()` moves node to `head`; evict from `tail`. | Page caches, database buffer pools, API response caches. |
| **MRU (Most Recently Used)** | Insert at `head`; `get()` moves node to `head`; evict from **`head.next`**. | Repeated full-table sequential scans where older items are needed sooner. |
| **LFU (Least Frequently Used)** | Maintains a `HashMap<Integer, DoublyLinkedList>` where each frequency bucket (`freq = 1, 2, 3...`) is its own Doubly Linked List! | CDN edge caches where long-term popularity matters more than single bursts. |

## 5. Comparison of All 3 Cache Implementation Options in Java

| Implementation Approach | `get(key)` | `put(key, val)` | Memory Footprint | Thread-Safe? | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`java.util.LinkedList` + `HashMap`** | **$O(n)$** | **$O(n)$** | Medium | No | Only for tiny caches (`N < 50`) or pure FIFO queues. |
| **Custom `DoublyLinkedList` + `HashMap`** | **$O(1)$** | **$O(1)$** | Medium | No | **Best for DSA interviews** (LeetCode #146) and custom eviction logic (LFU/TTL). |
| **`LinkedHashMap` (`accessOrder = true`)** | **$O(1)$** | **$O(1)$** | **Lowest** (single entry object) | No | **Best for production single-threaded Java** (zero boilerplate). |
| **Caffeine Library (`Caffeine.newBuilder()`)** | **$O(1)$** | **$O(1)$** | Optimized | **Yes** | **Best for high-concurrency enterprise Java** (uses Window-TinyLFU). |