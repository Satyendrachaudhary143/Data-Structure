# One-Dimensional Array (Single Array)

## 1. Introduction
An array is a linear data structure used to store multiple elements of the same data type in contiguous memory locations.

A One-Dimensional Array (1D Array) stores elements in a single linear sequence and is accessed using a single index.

---

## 2. Definition
A One-Dimensional Array is a collection of elements of the same data type stored in consecutive memory locations and accessed using a single index.

General representation:
A[0], A[1], A[2], ..., A[n-1]

---

## 3. Declaration (C Language)

int A[5];

This declares an integer array that can store 5 elements.

---

## 4. Initialization

int A[5] = {10, 20, 30, 40, 50};

OR

int A[] = {10, 20, 30};

---

## 5. Memory Representation

Array elements are stored in contiguous memory locations.

Example:
If:
Base Address = 1000
Size of int = 4 bytes

Then:

A[0] → 1000
A[1] → 1004
A[2] → 1008
A[3] → 1012
A[4] → 1016

Each next element address increases by the size of the data type.

---

## 6. Address Calculation Formula

If lower bound = 0:

LOC(A[i]) = Base_Address + (i × Size_of_Data_Type)

If lower bound ≠ 0:

LOC(A[i]) = Base_Address + (i - Lower_Bound) × Size

This formula is very important for exams.

---

## 7. Operations on One-Dimensional Array

### (1) Traversal
Accessing each element one by one.

for(int i = 0; i < n; i++)
{
    printf("%d ", A[i]);
}

Time Complexity: O(n)

---

### (2) Insertion

Steps:
1. Check if array has space.
2. Shift elements to the right.
3. Insert the element at desired position.

Time Complexity: O(n)

---

### (3) Deletion

Steps:
1. Find the element position.
2. Shift elements to the left.
3. Reduce logical size of array.

Time Complexity: O(n)

---

### (4) Searching

(a) Linear Search  
Compare each element one by one.  
Time Complexity: O(n)

(b) Binary Search (Only for sorted arrays)  
Divide and search method.  
Time Complexity: O(log n)

---

## 8. Advantages

- Simple to understand and implement.
- Direct access using index (O(1)).
- Efficient for fixed-size data storage.

---

## 9. Disadvantages

- Fixed size (cannot grow dynamically).
- Insertion and deletion are costly.
- Possible memory wastage.

---

## 10. Applications

- Storing student marks.
- Storing temperature data.
- Used in sorting algorithms.
- Base structure for multi-dimensional arrays.

---

## 11. Example Program in C

#include <stdio.h>

int main()
{
    int A[5] = {10, 20, 30, 40, 50};

    for(int i = 0; i < 5; i++)
    {
        printf("%d ", A[i]);
    }

    return 0;
}

---

## 12. Key Points to Remember

- Index starts from 0 in C.
- Memory is contiguous.
- Address formula is important.
- Access time is constant: O(1).
- Insertion and deletion take O(n) time.
