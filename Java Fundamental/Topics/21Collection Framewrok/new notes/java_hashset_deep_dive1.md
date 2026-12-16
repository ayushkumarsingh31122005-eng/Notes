# Java `HashSet` — Complete Architectural, Methods & Practical Guide

The `HashSet` class in `java.util` (introduced in **Java 1.2**) is the most widely used implementation of the `Set` interface in the Java Collections Framework. It stores a collection of **unique elements** with $O(1)$ **average-time** complexity for `add`, `remove`, and `contains` operations, backed internally by a **`HashMap`** instance.

## 1. Class Hierarchy & Core Interfaces

`HashSet` extends `AbstractSet` and implements `Set`, `Cloneable`, and `Serializable`. Unlike `List` implementations (`ArrayList`, `LinkedList`), `HashSet` does **not** support index-based access (`get(int index)`).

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

## 2. Internal Architecture: How `HashSet` Wraps `HashMap` (Adapter Pattern)

Inside `java.util.HashSet`, there is **no custom hash table array**—instead, `HashSet` wraps a `HashMap<E, Object>`:

* Every element added to the `HashSet` becomes a **Key** in the backing `HashMap`.

* Every key maps to a single shared static dummy object named **`PRESENT`** (`new Object()`), saving memory because no extra value objects are ever allocated!

```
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

```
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

1. **If `e` is NOT in the set:** `map.put(e, PRESENT)` inserts the new entry and returns **`null`**. Thus `null == null` evaluates to **`true`**.

2. **If `e` IS already in the set:** `map.put(e, PRESENT)` overwrites the old `PRESENT` value with `PRESENT` and returns the **previous value (`PRESENT`)**. Since `PRESENT != null`, `add(e)` evaluates to **`false`**!

## 3. All `HashSet` Constructors Explained with Code

`HashSet` provides **4 constructors** and **1 static factory method** (Java 19+):

```
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

public class HashSetConstructorsDemo {
    public static void main(String[] args) {
        // 1. Default Constructor: Initial capacity = 16, Load Factor = 0.75f
        Set<String> set1 = new HashSet<>();

        // 2. Initial Capacity Constructor: Rounded up to next power of 2 (20 -> 32)
        Set<String> set2 = new HashSet<>(20);

        // 3. Initial Capacity + Custom Load Factor Constructor
        Set<String> set3 = new HashSet<>(32, 0.80f);

        // 4. Collection Constructor: Copies elements & strips duplicates in O(n)
        List<Integer> numbersWithDups = Arrays.asList(10, 20, 10, 30, 20);
        Set<Integer> set4 = new HashSet<>(numbersWithDups); // [20, 10, 30]

        // 5. Java 19+ Factory Method: Automatically calculates capacity (numElements / 0.75 + 1)
        // Avoids any intermediate resizing when inserting up to 100 elements!
        Set<String> set5 = HashSet.newHashSet(100);
    }
}

```

## 4. Complete Catalog of All `HashSet` Methods & Operations (With Code Examples)

Every method in `HashSet` belongs to one of **7 operational categories**. Below is a detailed breakdown of each method with individual code examples.

### Category 1: Insertion Operations (`add`, `addAll`)

* **`boolean add(E e)`** — $O(1)$ average: Inserts `e` if not already present. Returns `true` if added, `false` if duplicate.

* **`boolean addAll(Collection<? extends E> c)`** — $O(m)$ average: Performs a **Set Union** ($A \cup B$), adding all unique elements from `c`. Returns `true` if the set changed.

```
Set<String> languages = new HashSet<>();

// add(E e)
System.out.println(languages.add("Java"));   // true  -> [Java]
System.out.println(languages.add("Python")); // true  -> [Java, Python]
System.out.println(languages.add("Java"));   // false (duplicate ignored!)
System.out.println(languages.add(null));     // true  (one null allowed)
System.out.println(languages.add(null));     // false (second null ignored)

// addAll(Collection c) — Set Union
Set<String> moreLangs = Set.of("Go", "Rust", "Java");
boolean modified = languages.addAll(moreLangs); // true (adds Go and Rust)
System.out.println("After addAll: " + languages); // [null, Go, Rust, Java, Python]

```

### Category 2: Search & Inspection Operations (`contains`, `containsAll`, `size`, `isEmpty`)

* **`boolean contains(Object o)`** — $O(1)$ average: Checks whether `o` exists in the set using `hashCode()` and `equals()`.

* **`boolean containsAll(Collection<?> c)`** — $O(m)$ average: Checks if this set is a **Superset** of `c` (i.e., contains every element in `c`).

* **`int size()`** — $O(1)$: Returns the total count of unique elements.

* **`boolean isEmpty()`** — $O(1)$: Returns `true` if `size() == 0`.

```
Set<Integer> evens = new HashSet<>(Arrays.asList(2, 4, 6, 8, 10));

// contains(Object o)
System.out.println("Has 6? " + evens.contains(6));   // true  O(1)
System.out.println("Has 7? " + evens.contains(7));   // false O(1)

// containsAll(Collection c) — Subset / Superset check
Set<Integer> sub = Set.of(2, 8);
System.out.println("Is {2, 8} a subset? " + evens.containsAll(sub)); // true

// size() and isEmpty()
System.out.println("Total count: " + evens.size());    // 5
System.out.println("Is empty?    " + evens.isEmpty()); // false

```

### Category 3: Deletion & Set-Algebra Operations (`remove`, `removeAll`, `retainAll`, `removeIf`, `clear`)

* **`boolean remove(Object o)`** — $O(1)$ average: Removes `o` if present; returns `true` if removed.

* **`boolean removeAll(Collection<?> c)`** — $O(m)$ or $O(n)$: Performs **Set Difference** ($A - B$), removing all elements that also exist in `c`.

* **`boolean retainAll(Collection<?> c)`** — $O(n)$: Performs **Set Intersection** ($A \cap B$), keeping *only* elements that also exist in `c`.

* **`boolean removeIf(Predicate<? super E> filter)`** — $O(n)$: Java 8+ lambda removal of all elements matching a condition without `ConcurrentModificationException`.

* **`void clear()`** — $O(N)$: Removes all elements and resets `size = 0` (retains allocated bucket capacity).

```
Set<Integer> setA = new HashSet<>(Arrays.asList(1, 2, 3, 4, 5, 6));

// 1. remove(Object o)
boolean removed = setA.remove(6); // true -> [1, 2, 3, 4, 5]

// 2. removeIf(Predicate) — Conditional bulk removal
setA.removeIf(n -> n % 2 != 0);   // Removes odd numbers (1, 3, 5) -> [2, 4]

// 3. retainAll(Collection) — Set Intersection (A ∩ B)
Set<Integer> allowed = Set.of(4, 8, 12);
setA.retainAll(allowed);          // Keeps only common elements -> [4]

// 4. removeAll(Collection) — Set Difference (A - B)
setA.addAll(Arrays.asList(10, 20, 30)); // [4, 10, 20, 30]
setA.removeAll(Set.of(10, 30));         // Removes 10 and 30 -> [4, 20]

// 5. clear()
setA.clear();
System.out.println("After clear(), size: " + setA.size()); // 0

```

### Category 4: Traversal & Iteration Operations (`iterator`, `forEach`, `spliterator`, `stream`)

* **`Iterator<E> iterator()`** — $O(N + n)$: Returns a fail-fast iterator over the elements in arbitrary hash order.

* **`void forEach(Consumer<? super E> action)`** — $O(N + n)$: Java 8+ internal iteration using a lambda or method reference.

* **`Stream<E> stream()` / `parallelStream()`**: Enables functional pipelines (`filter`, `map`, `collect`).

* **`Spliterator<E> spliterator()`**: Returns a late-binding, fail-fast `Spliterator` (`Spliterator.DISTINCT` characteristic).

```
Set<String> cities = new HashSet<>(Arrays.asList("Bhopal", "Indore", "Pune", "Delhi"));

// 1. Enhanced for-each loop (uses iterator() under the hood)
for (String city : cities) {
    System.out.print(city + " ");
}

// 2. Explicit Iterator (safe way to remove during manual traversal)
Iterator<String> it = cities.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("D")) {
        it.remove(); // Removes "Delhi" safely without ConcurrentModificationException!
    }
}

// 3. Java 8+ forEach with Method Reference
cities.forEach(System.out::println);

// 4. Stream API pipeline
long countLongNames = cities.stream()
                            .filter(c -> c.length() > 4)
                            .count(); // 3 (Bhopal, Indore)

```

### Category 5: Conversion & Cloning Operations (`toArray`, `clone`)

* **`Object[] toArray()`** — $O(N + n)$: Converts the set into a new `Object[]` array.

* **`<T> T[] toArray(T[] a)`** — $O(N + n)$: Converts the set into a strongly-typed array (pass `new String[0]` as best practice).

* **`Object clone()`** — $O(N + n)$: Creates a **shallow copy** of the `HashSet` (the elements themselves are not cloned).

```
HashSet<String> original = new HashSet<>(Arrays.asList("Alpha", "Beta", "Gamma"));

// 1. Typed toArray(T[] a)
String[] arr = original.toArray(new String[0]);
System.out.println("Array: " + Arrays.toString(arr));

// 2. Shallow clone()
@SuppressWarnings("unchecked")
HashSet<String> clonedSet = (HashSet<String>) original.clone();
clonedSet.add("Delta");

System.out.println("Original: " + original);  // [Gamma, Alpha, Beta] (unchanged)
System.out.println("Cloned:   " + clonedSet); // [Gamma, Alpha, Delta, Beta]

```

### Category 6: Object Comparison & Hashing Operations (`equals`, `hashCode`)

* **`boolean equals(Object o)`** — $O(n)$: Inherited from `AbstractSet`. Returns `true` if `o` is also a `Set`, has the exact same `size()`, and contains all the exact same elements—**regardless of underlying implementation** (a `HashSet` and a `TreeSet` with identical elements are `.equals() == true`!).

* **`int hashCode()`** — $O(N + n)$: Inherited from `AbstractSet`. Computes the **sum of `e.hashCode()`** for all elements in the set (`0` for `null`), ensuring two equal sets always produce the exact same hash code regardless of bucket ordering.

```
Set<String> hashSet = new HashSet<>(Arrays.asList("A", "B", "C"));
Set<String> listSet = Set.of("C", "A", "B"); // Different order & implementation!

System.out.println("Are sets equal? " + hashSet.equals(listSet)); // true!
System.out.println("Same hashCode?  " + (hashSet.hashCode() == listSet.hashCode())); // true!

```

## 5. Time & Space Complexity Summary Matrix

| Operation | Method Signature | Average Case | Worst Case (Java 8+) | Explanation | 
| ----- | ----- | ----- | ----- | ----- | 
| **Add Element** | `add(E e)` | $O(1)$ | $O(\log n)$ | Computes `hashCode()`, locates bucket, checks `equals()`. ($O(n)$ only during rehash). | 
| **Remove Element** | `remove(Object o)` | $O(1)$ | $O(\log n)$ | Hashes `o`, locates bucket, unlinks `Node` or `TreeNode`. | 
| **Check Membership** | `contains(Object o)` | $O(1)$ | $O(\log n)$ | Hashes `o` and inspects only its target bucket. | 
| **Size / Empty Check** | `size()`, `isEmpty()` | $O(1)$ | $O(1)$ | Reads `map.size()` directly. | 
| **Union / Difference** | `addAll(c)`, `removeAll(c)` | $O(m)$ | $O(m \log n)$ | Iterates through the $m$ elements of collection `c`. | 
| **Intersection** | `retainAll(c)` | $O(N + n)$ | $O(N + n)$ | Scans all buckets of `this` set and checks `c.contains(e)`. | 
| **Iteration / `toArray`** | `iterator()`, `toArray()` | $O(N + n)$ | $O(N + n)$ | Must scan all $N$ buckets (capacity) plus $n$ elements (`size`). | 
| **Clear Set** | `clear()` | $O(N)$ | $O(N)$ | Nulls out every slot in the backing `Node[]` table. | 

## 6. `HashSet` vs. `LinkedHashSet` vs. `TreeSet`

| Feature | `HashSet` | `LinkedHashSet` | `TreeSet` | 
| ----- | ----- | ----- | ----- | 
| **Backing Data Structure** | `HashMap` (Hash Table) | `LinkedHashMap` (Hash Table + Doubly-Linked List) | `TreeMap` (Red-Black Balanced BST) | 
| **Ordering Guarantee** | **None** (arbitrary hash order) | **Insertion Order** preserved | **Sorted Order** (`Comparable` / `Comparator`) | 
| **`add` / `remove` / `contains`** | $O(1)$ average | $O(1)$ average | $O(\log n)$ guaranteed | 
| **`null` Elements Allowed?** | **Yes** (1 `null`) | **Yes** (1 `null`) | **No** (`NullPointerException` — cannot compare `null`) | 
| **Memory Overhead** | **Lowest** | Medium (extra `before`/`after` pointers per entry) | High (extra `left`/`right`/`parent`/`color` per entry) | 
| **Best Use Case** | Fast $O(1)$ uniqueness & lookup | Deduplication while preserving original order | Range queries (`subSet`, `floor`, `ceiling`) & sorted sets | 

## 7. Critical Pitfalls & Custom Object Example

1. **Always Override Both `equals()` and `hashCode()` for Custom Objects:**
   If you store custom objects in a `HashSet` without overriding `hashCode()` and `equals()`, `HashSet` falls back to `Object`'s memory-address identity—allowing logically identical objects to be inserted as duplicates!

2. **Never Mutate Elements Stored Inside a `HashSet`:**
   Mutating a field used in `hashCode()` after adding an object strands it in the wrong bucket, causing subsequent `.contains()` and `.remove()` calls to return `false`. Always use immutable objects (`record` or `final` fields).

```
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

// Using a Java Record automatically generates proper immutable equals() & hashCode()!
record Student(int rollNo, String name) {}

// Or for a traditional class:
final class Book {
    private final String isbn;
    private final String title;

    public Book(String isbn, String title) {
        this.isbn = isbn;
        this.title = title;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Book book)) return false;
        return Objects.equals(isbn, book.isbn);
    }

    @Override
    public int hashCode() {
        return Objects.hash(isbn);
    }
}

public class CustomHashSetExample {
    public static void main(String[] args) {
        Set<Student> students = new HashSet<>();
        students.add(new Student(101, "Rohan"));
        students.add(new Student(101, "Rohan")); // Duplicate rejected!
        System.out.println("Unique students count: " + students.size()); // 1
    }
}

```