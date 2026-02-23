# Two-Dimensional Array (2D Array)

---

## 1. Introduction

A Two-Dimensional Array (2D Array) is a collection of elements of the same data type arranged in the form of rows and columns.

It is mainly used to represent tabular data such as matrices, tables, and grids.

A 2D array is an extension of a one-dimensional array.

---

## 2. Definition

A Two-Dimensional Array is a linear data structure that stores data in a matrix form with rows and columns and is accessed using two indices.

General Representation:

A[i][j]

Where:
- i = row index
- j = column index

---

## 3. Declaration (C Language)

int A[3][4];

This means:
- 3 rows
- 4 columns
- Total elements = 3 × 4 = 12

---

## 4. Initialization

int A[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

Matrix form:

1  2  3  
4  5  6  

---

## 5. Memory Representation

Even though a 2D array looks like a table, it is stored in linear memory.

There are two ways to store it:

1. Row Major Order
2. Column Major Order

Memory is always contiguous.

---

## 6. Row Major Order

In Row Major Order:
- Elements are stored row by row.

Example:

1  2  3  
4  5  6  

Stored in memory as:
1 2 3 4 5 6

Address Formula (Row Major):

LOC(A[i][j]) = Base + [(i × Number_of_Columns) + j] × Size

---

## 7. Column Major Order

In Column Major Order:
- Elements are stored column by column.

Example:

1  2  3  
4  5  6  

Stored in memory as:
1 4 2 5 3 6

Address Formula (Column Major):

LOC(A[i][j]) = Base + [(j × Number_of_Rows) + i] × Size

---

## 8. Accessing Elements

To access element at row i and column j:

A[i][j]

Example:

int x = A[1][2];

---

## 9. Operations on 2D Array

1. Traversal (Using nested loops)
2. Insertion (Logical)
3. Deletion (Logical)
4. Searching
5. Matrix addition
6. Matrix multiplication

Example Traversal:

for(i = 0; i < rows; i++)
{
    for(j = 0; j < cols; j++)
    {
        printf("%d ", A[i][j]);
    }
}

---

## 10. Advantages

- Easy representation of matrix data.
- Direct access using two indices.
- Contiguous memory allocation.
- Useful in mathematical computations.

---

## 11. Disadvantages

- Fixed size.
- Wastage of memory if not fully used.
- Complex address calculation compared to 1D array.

---

## 12. Applications

- Matrix operations
- Image processing
- Game boards (Chess, Sudoku)
- Database tables
- Scientific calculations

---

## 13. Important Points

- Stored in contiguous memory.
- Row major is default in C.
- Address calculation formula is very important for exams.
- Total elements = rows × columns.
