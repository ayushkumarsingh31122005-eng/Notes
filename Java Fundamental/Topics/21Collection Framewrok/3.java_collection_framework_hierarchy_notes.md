# Java Collection Framework Hierarchy

## 1. Big Picture: How Java Organizes Collections

In Java, the **Collection Framework** (`java.util`) provides ready-made data structures using **interfaces** (contracts/rules) and **classes** (actual implementations). Knowing the hierarchy helps you pick the right data structure and reuse common methods across classes.

### How to Read the Hierarchy Diagram

* **Interfaces** define what operations a type supports (shown as rounded/stadium shapes in the diagram below).
* **Classes** provide concrete implementations (shown as rectangles).
* **Solid arrows (`-->`)** show interface-to-interface extension or class-to-class extension; **dashed arrows (`-.->`)** show classes implementing interfaces.

```mermaid
flowchart TD
    subgraph IterableGroup ["Top-Level"]
        Iterable(["«interface»<br/>Iterable"])
    end

    subgraph CollectionGroup ["Collection Hierarchy"]
        Collection(["«interface»<br/>Collection"])
        List(["«interface»<br/>List"])
        Set(["«interface»<br/>Set"])
        SortedSet(["«interface»<br/>SortedSet"])
        Queue(["«interface»<br/>Queue"])
        Deque(["«interface»<br/>Deque"])

        ArrayList["ArrayList<br/>(Java 1.2+)"]
        LinkedList["LinkedList<br/>(Java 1.2+)"]
        Vector["Vector<br/>(Legacy: Java 1.0/1.1)"]
        Stack["Stack<br/>(Legacy: Java 1.0/1.1)"]

        HashSet["HashSet"]
        LinkedHashSet["LinkedHashSet"]
        TreeSet["TreeSet"]

        PriorityQueue["PriorityQueue"]
        ArrayDeque["ArrayDeque"]
    end

    subgraph MapGroup ["Separate Map Hierarchy (Key-Value)"]
        Map(["«interface»<br/>Map"])
        SortedMap(["«interface»<br/>SortedMap"])
        HashMap["HashMap"]
        LinkedHashMap["LinkedHashMap"]
        Hashtable["Hashtable<br/>(Legacy)"]
        TreeMap["TreeMap"]
    end

    Iterable --> Collection
    Collection --> List
    Collection --> Set
    Collection --> Queue

    List -.-> ArrayList
    List -.-> LinkedList
    List -.-> Vector
    Vector --> Stack

    Set --> SortedSet
    Set -.-> HashSet
    Set -.-> LinkedHashSet
    SortedSet -.-> TreeSet

    Queue -.-> PriorityQueue
    Queue --> Deque
    Deque -.-> ArrayDeque

    Map --> SortedMap
    Map -.-> HashMap
    Map -.-> LinkedHashMap
    Map -.-> Hashtable
    SortedMap -.-> TreeMap
```

---

## 2. Top-Level & Core `Collection` Interface

### `Iterable` (Topmost Interface)

* Sits at the top of the `Collection` hierarchy.
* Provides `iterator()`, which lets you walk through elements one by one and supports the enhanced `for-each` loop (`for (var item : collection)`).

### `Collection` (Root of the Collection Branch)

* Every interface and class in the `Collection` branch inherits from `Collection`.
* Holds a group of elements—typically **homogeneous** (same type, such as all `Integer` objects) when using generics, or **heterogeneous** (mixed object types) if raw types are used.
* **Core methods:** `add(...)`, `remove(...)`, `contains(...)`, `size()`, and `isEmpty()`.

```java
import java.util.ArrayList;
import java.util.Collection;

public class CollectionBasicsDemo {
    public static void main(String[] args) {
        Collection<String> fruits = new ArrayList<>();
        fruits.add("Apple");
        fruits.add("Banana");

        System.out.println("Size: " + fruits.size());
        System.out.println("Has Apple? " + fruits.contains("Apple"));

        fruits.remove("Banana");
        System.out.println("Remaining: " + fruits);
    }
}
```

---

## 3. The `List` Branch: Ordered Elements & Duplicates Allowed

`List` extends `Collection` and adds **index-based ordering** (`0, 1, 2, ...`) while **allowing duplicate elements**.

```mermaid
flowchart LR
    subgraph ListExample ["Ordered List Example (Index-Based)"]
        direction LR
        E0["Index 0<br/>Val: 5"] --> E1["Index 1<br/>Val: 10"] --> E2["Index 2<br/>Val: 15"] --> E3["Index 3<br/>Val: 5 (Duplicate)"]
    end
```

### Classes in the `List` Branch

* **`ArrayList`:** Backed by a resizable array; fast random access by index (`get(index)`), introduced in **Java 1.2**.
* **`LinkedList`:** Backed by a doubly linked list; also implements `Deque`, introduced in **Java 1.2**.
* **`Vector` & `Stack` (Legacy Classes):** Early classes from **Java 1.0 / 1.1**. `Stack` extends `Vector`. Modern Java code usually prefers `ArrayList` or `ArrayDeque` instead.

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>();
        numbers.add(5);
        numbers.add(10);
        numbers.add(15);
        numbers.add(5); // Duplicates allowed

        System.out.println("Index 0: " + numbers.get(0));
        System.out.println("Index 3: " + numbers.get(3));
    }
}
```

---

## 4. The `Set` & `SortedSet` Branch: Unique Elements

`Set` extends `Collection` and **does not allow duplicate elements**.

### `List` vs. `Set`

| Feature | `List` | `Set` |
| :--- | :--- | :--- |
| **Extends `Collection`?** | Yes | Yes |
| **Duplicates Allowed?** | Yes | No (duplicate inserts are ignored) |
| **Index Access (`get(i)`)?** | Yes (`0, 1, 2, ...`) | No |
| **Typical Use Case** | Ordered sequences & duplicate items | Unique items & membership checks |

### Interfaces & Classes Under `Set`

* **`HashSet` & `LinkedHashSet`:** Use hashing (`hashCode()` and `equals()`) to keep elements unique. `HashSet` does not guarantee order, while `LinkedHashSet` preserves insertion order using a linked structure.
* **`SortedSet` & `TreeSet`:** `SortedSet` extends `Set` and keeps unique elements sorted. `TreeSet` implements `SortedSet` using a balanced tree structure (Red-Black tree).

```java
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class SetDemo {
    public static void main(String[] args) {
        Set<Integer> hashSet = new HashSet<>();
        hashSet.add(20);
        hashSet.add(10);
        hashSet.add(20); // Ignored because 20 is already present

        Set<Integer> sortedSet = new TreeSet<>(hashSet);
        System.out.println("HashSet: " + hashSet);
        System.out.println("Sorted TreeSet: " + sortedSet);
    }
}
```

---

## 5. The `Queue` & `Deque` Branch: FIFO & Double-Ended Operations

### `Queue` (FIFO Discipline)

A standard `Queue` follows **FIFO (First-In, First-Out)**: new elements join at the back/rear, and elements leave from the front.

```mermaid
flowchart LR
    In["New Element Joins<br/>(e.g., 15, 20)"] --> Back["Back / Rear<br/>(Insertion)"]
    Back --> Middle["... Queue Elements ..."]
    Middle --> Front["Front<br/>(Deletion: 5 out first, then 8)"] --> Out["Element Leaves (FIFO)"]
```

* **`PriorityQueue`:** Implements `Queue`, but removes elements by **priority** (natural order or a `Comparator`) rather than strict arrival order.

### `Deque` & `ArrayDeque`

* **`Deque` (Double-Ended Queue):** Allows inserting and removing elements from **both** the front and the back.
* **`ArrayDeque`:** A fast, resizable array-based implementation of `Deque`—widely used for queues and stacks in modern Java.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class QueueDequeDemo {
    public static void main(String[] args) {
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offer(5);
        queue.offer(8);
        queue.offer(15);

        System.out.println("Removed first (FIFO): " + queue.poll()); // 5
        System.out.println("Removed second: " + queue.poll());       // 8
        System.out.println("Next at front: " + queue.peek());         // 15
    }
}
```

---

## 6. Separate Hierarchy: `Map` & `SortedMap` (Key-Value Pairs)

`Map` is a **separate hierarchy**—it does **not** extend `Collection`. Instead of storing single elements, a `Map` stores **Key -> Value** pairs where each key maps to a value.

* **`HashMap` & `LinkedHashMap`:** Implement `Map` using hashing. `LinkedHashMap` also maintains predictable iteration order (such as insertion order).
* **`Hashtable`:** A legacy key-value class from early Java versions.
* **`SortedMap` & `TreeMap`:** `SortedMap` extends `Map` and keeps entries sorted by their **keys**; `TreeMap` provides a tree-backed implementation.

```java
import java.util.HashMap;
import java.util.Map;

public class MapDemo {
    public static void main(String[] args) {
        Map<String, Integer> scores = new HashMap<>();
        scores.put("Alice", 90);
        scores.put("Bob", 85);
        scores.put("Alice", 95); // Updates value for existing key "Alice"

        System.out.println("Alice's score: " + scores.get("Alice"));
        System.out.println("All entries: " + scores);
    }
}
```

---

## 7. Quick Reference & Related Topics to Explore Next

* **Exact `java.util` names:** Use `ArrayDeque` and `Hashtable` (single-word class names) in Java code.
* **`Map` vs. `Collection`:** `Collection` tracks individual elements, while `Map` pairs keys with values.
* **Next topics to study:** `equals()` and `hashCode()` contracts, `Comparable` vs. `Comparator`, `Iterator` vs. `ListIterator`, and time/space complexity of each implementation.