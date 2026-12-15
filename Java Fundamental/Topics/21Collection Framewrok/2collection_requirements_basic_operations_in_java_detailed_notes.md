# Collection Requirements & Basic Operations in Java (Detailed Notes)

## 1. The Core Limitation of Arrays: Fixed Size

An **Array** is a basic data structure (or basic collection) built into Java, but it comes with a major limitation: **its size is fixed**.

* Once you create an array of a certain size, **that same array object cannot be modified**—you cannot expand or shrink the existing array object itself.
* For example, if you create an array of size `10` and already fill `8` elements, `2` slots are free. Even with those free slots or when you need more space, you cannot resize that same array object.
* If you want a bigger or smaller array, you must **create a brand-new array object** of that desired size.

### Step-by-Step Procedure: Creating a Larger Array (`A` to `B`)

Suppose you have an array `A` of size `5` that is already full with `5` elements, and you want a larger array of size `10`:

1. **Create a bigger array (`B`):** Create a new array `B` of size `10`.
2. **Copy elements:** Copy all `5` elements from array `A` into the new array `B`.
3. **Point `A` to the new array:** Assign `B` to `A` (`A = B`). Now `A` stops pointing to the old size-`5` array and starts pointing to the new size-`10` array.
4. **Clear `B` (optional cleanup):** Set `B = null` so `B` no longer points to that array, leaving `A` as the reference to the larger array object.

#### Process Flowchart: Resizing an Array

```text
+-------------------------------------------------------------------+
| 1. Array A (size 5) has 5 elements.                               |
|    Create a new Array B of size 10.                               |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 2. Copy all 5 elements from Array A into Array B.                 |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 3. Assign B to A (A = B).                                         |
|    Reference A now points to the size-10 array.                   |
+-------------------------------------------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 4. Set B = null.                                                  |
|    B no longer points to the array; A holds the sole reference.   |
+-------------------------------------------------------------------+
```

#### Memory State Diagram: Before vs. After

```text
BEFORE RESIZING:
----------------
Reference A  --->  [ e1 | e2 | e3 | e4 | e5 ]               (Array of Size 5)
Reference B  --->  [    |    |    |    |    |   |   |   |   |   ]  (Array of Size 10)


AFTER COPY + (A = B) + (B = null):
----------------------------------
                   [ e1 | e2 | e3 | e4 | e5 ]               (Old Array - Unreferenced)

Reference A  --->  [ e1 | e2 | e3 | e4 | e5 |   |   |   |   |   ]  (New Array of Size 10)
Reference B  --->  null
```

### Why This Is a Drawback in Real Programs

* In real applications, we often **do not know in advance** how much data will arrive or how large the collection will grow.
* If the number of objects increases after an array is initially created, the programmer has to write code to create a bigger array and shift/copy elements over.
* Because of this fixed-size limitation, a plain compiler-provided array is not always suitable when we need a **variable-size collection**.

---

## 2. Key Requirements for Storing Collections

Depending on application requirements, Java provides built-in classes under the **Collection Framework** so programmers don't have to build these mechanisms from scratch:

#### Overview Diagram: Collection Requirements

```text
                        [ COLLECTION REQUIREMENTS ]
                                     |
        +----------------------------+----------------------------+
        |                            |                            |
        v                            v                            v
+---------------+            +---------------+            +---------------+
| Variable Size |            |   Distinct    |            |  Distinct +   |
|               |            |  Collection   |            |    Sorted     |
+---------------+            +---------------+            +---------------+
| • Auto-grows  |            | • Unique      |            | • Unique      |
| • Auto-shrinks|            |   objects     |            |   elements    |
|               |            | • No          |            | • Maintained  |
| Classes:      |            |   duplicates  |            |   in sorted   |
| - ArrayList   |            |               |            |   order       |
| - LinkedList  |            | Interface:    |            |               |
|               |            | - Set         |            | Interface:    |
|               |            |               |            | - SortedSet   |
+---------------+            +---------------+            +---------------+
```

### A. Variable-Size Collection (`ArrayList`, `LinkedList`)

* When we don't know how much data is coming in, we want a collection/data structure that **changes its size on its own**:
  * **Grows** in size as you insert elements.
  * **Reduces** in size as you delete elements.
* Java provides built-in classes under the Collection Framework such as **`ArrayList`** and **`LinkedList`**, which handle this resizing mechanism internally.

### B. Distinct Collection (`Set`)

* Sometimes a requirement is that a collection must hold **only unique objects** with **no duplicates**.
* For example, if certain elements are already present and you do **not** want `2` or `4` to be inserted again, a programmer would otherwise have to write custom logic to prevent duplicates.
* Java provides **`Set`** collections under the Collection Framework that allow only a unique set of objects.

### C. Distinct and Sorted Collection (`SortedSet`)

* If your requirement is that elements must be **both unique (distinct) and sorted**, Java provides built-in classes under **`SortedSet`** that maintain distinct elements in sorted order.

---

## 3. Basic Operations on a Collection of Objects

Beyond storage rules, applications routinely perform core operations on collections where plain arrays force extra manual work on the programmer:

### A. Insertion and Deletion (Shifting Elements)

#### Inserting an Element in Between
Suppose you want to insert `15` at a specific position where elements already exist (for example, shifting elements such as `A`, `2`, and `9` to make room):
* In a plain array, if there is no open spot at that position, you must **shift existing elements** to make space and then insert `15`.
* With built-in collection classes, insertion at a specified position is handled automatically—you don't have to write the element-shifting code yourself.

#### Deleting an Element
Suppose you want to delete `15` from a collection/array:
* In a plain array, after removing `15`, you must **shift the remaining elements** over to close the gap (similar to shifting during insertion, just in the opposite direction).
* Built-in collection classes handle deletion and shifting automatically so the programmer can focus on using the data rather than writing low-level data-shifting logic.

#### Operation Diagram: Shifting on Insertion vs. Deletion

```text
1. INSERTING '15' AT INDEX 1:
   Initial:  [  A  |  2  |  9  |     ]
                    \     \
   Shift ->  [  A  |     |  2  |  9  ]   (Existing elements shift right)
   Insert->  [  A  | 15  |  2  |  9  ]   ('15' placed in open slot)


2. DELETING '15' FROM INDEX 1:
   Initial:  [  A  | 15  |  2  |  9  ]
   Remove->  [  A  |     |  2  |  9  ]   ('15' is removed)
                    /     /
   Shift <-  [  A  |  2  |  9  |     ]   (Remaining elements shift left)
```

### B. Searching and Hashing

Searching for an element (such as `10` or `2`) is one of the **most frequently used operations** on any collection, and we want it to be as fast as possible.

#### Diagram: Built-in Search Approaches

```text
                   [ SEARCHING A COLLECTION ]
                   (e.g., finding 10 or 2)
                              |
       +----------------------+----------------------+
       |                      |                      |
       v                      v                      v
+--------------+      +---------------+      +---------------+
| Linear Search|      | Binary Search |      |    Hashing    |
+--------------+      +---------------+      +---------------+
| Checks items |      | Fast search   |      | Key-Value     |
| sequentially |      | on sorted     |      | pair storage  |
| via built-in |      | data via      |      | for instant   |
| methods      |      | built-in      |      | lookup via    |
|              |      | methods       |      | the Key       |
+--------------+      +---------------+      +---------------+
```

| Approach | How It Is Used in Java Collections |
| :--- | :--- |
| **Linear Search & Binary Search** | Well-known search procedures in data structures. Instead of writing linear or binary search code manually, collection objects provide built-in methods (like `contains()`, `indexOf()`, or `Collections.binarySearch()`) to search using these approaches. |
| **Hashing (Key-Value Pair)** | Arranges data as a **key-value pair** (storing data with a key and value) so searching can be done via the **key** for faster lookup. Java provides built-in classes (such as `HashMap`) for hashing as well. |

---

## Summary

* **Arrays have a fixed size** and cannot be resized in place; growing requires creating a new array, copying elements, and updating references.
* **Built-in Collection classes** solve real-world requirements like **variable size** (`ArrayList`, `LinkedList`), **uniqueness** (`Set`), and **uniqueness + sorting** (`SortedSet`).
* **Built-in operations** save programmers from manually writing logic for **inserting/shifting**, **deleting/shifting**, and **searching** (including linear/binary search and **key-value hashing**).