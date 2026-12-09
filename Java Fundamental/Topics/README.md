# Linear Search in Array

**One-Line Intuition:** Linear Search checks every element of an array one by one until the required element (key) is found or the array ends.

## 1. Visual & Pictorial Breakdown

Suppose we have an array:

```java
int arr[] = {10, 25, 30, 45, 50};
int key = 45;


We need to find 45 in the array.
Step-by-step searching
Array:  [10] [25] [30] [45] [50]
Index:    0   1    2    3    4

Step 1:  10 == 45 ?  NO
Step 2:  25 == 45 ?  NO
Step 3:  30 == 45 ?  NO
Step 4:  45 == 45 ?  YES

          [45]
            |
       Element Found!
       Index = 3


Important: Linear Search starts from index 0 and moves towards the last index, checking each element.
2. Core Concept & Working
- Start from the first element of the array.
- Compare the current element with the search key.
- If both are equal, return the current index.
- Otherwise, move to the next element.
- If the loop finishes without finding the key, return -1.
Algorithm
1. Start from index 0.
2. Compare arr[i] with key.
3. If arr[i] == key, return i.
4. Otherwise, move to the next index.
5. If the array ends, return -1.


Why return -1?
Array indices start from 0, so -1 is not a valid array index.

Therefore, we use -1 to indicate that the element does not exist in the array.
3. Java Syntax & Clean Code Example
public class LinearSearch {

    public static int linearSearch(int arr[], int key) {

        // Traverse the array
        for (int i = 0; i < arr.length; i++) {

            // Compare current element with key
            if (arr[i] == key) {
                return i;
            }
        }

        // Key not found
        return -1;
    }

    public static void main(String args[]) {

        int arr[] = {10, 25, 30, 45, 50};
        int key = 45;

        int result = linearSearch(arr, key);

        if (result == -1) {
            System.out.println("Element not found");
        } else {
            System.out.println("Element found at index: " + result);
        }
    }
}


Output
Element found at index: 3


Dry Run
Input: arr = {10, 25, 30, 45, 50}, key = 45
Iteration	i	arr[i]	Comparison	Result
1	0	10	10 == 45	False
2	1	25	25 == 45	False
3	2	30	30 == 45	False
4	3	45	45 == 45	True

At i = 3, the condition becomes true, and return i immediately terminates the method.
4. Complexity Analysis
Let n represent the total number of elements in the array.
Case	Condition	Time Complexity
Best	Key at first index	O(1)
Average	Key somewhere in the middle	O(n)
Worst	Key at last index or absent	O(n)

Space Complexity: O(1)
- We use only a loop variable and a few variables.
- No additional array or data structure is created.
5. Famous Interview Traps
1. Does Linear Search require a sorted array?
No. Linear Search works on both sorted and unsorted arrays.
2. What happens if the array is empty?
The loop never executes, and the method returns -1.
3. What happens if the array contains only one element?
The algorithm checks that single element and returns its index if it matches the key. Otherwise, it returns -1.
4. What happens if duplicate elements exist?
The given implementation returns the index of the first occurrence because it immediately returns when a match is found.

Example:
int arr[] = {10, 20, 30, 20, 40};
int key = 20;


Output:
Element found at index: 1


5. Can Linear Search find negative numbers?
Yes. It works with positive numbers, negative numbers, and zero.
Common Interview Variations
- Find the first occurrence of an element.
- Find the last occurrence of an element.
- Count occurrences of a given element.
- Search in an unsorted array.
- Return all indices where a key exists.
Important: Linear Search is simple but becomes inefficient for large arrays because it may need to check every element.