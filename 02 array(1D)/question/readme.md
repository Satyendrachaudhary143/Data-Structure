# 1D Array Address Calculation – Solved Questions

## Formula

If lower bound = 0:

LOC(A[i]) = Base_Address + (i × Size)

If lower bound ≠ 0:

LOC(A[i]) = Base_Address + (i - Lower_Bound) × Size

Where:
- Base_Address = address of first element
- i = index
- Size = size of data type in bytes

---

## Question 1
Base = 1000  
Size of int = 4 bytes  
Find address of A[5]

Solution:
LOC(A[5]) = 1000 + (5 × 4)  
= 1000 + 20  
= 1020  

Answer: 1020

---

## Question 2
Base = 500  
Size = 2 bytes  
Find address of A[8]

Solution:
LOC(A[8]) = 500 + (8 × 2)  
= 500 + 16  
= 516  

Answer: 516

---

## Question 3
Base = 2000  
Size = 8 bytes  
Find address of A[3]

Solution:
LOC(A[3]) = 2000 + (3 × 8)  
= 2000 + 24  
= 2024  

Answer: 2024

---

## Question 4
Base = 1500  
Size = 4 bytes  
Find address of A[0]

Solution:
LOC(A[0]) = 1500 + (0 × 4)  
= 1500  

Answer: 1500

---

## Question 5
Base = 3000  
Size = 1 byte  
Find address of A[25]

Solution:
LOC(A[25]) = 3000 + (25 × 1)  
= 3025  

Answer: 3025

---

## Question 6 (Lower Bound ≠ 0)

Base = 4000  
Size = 4 bytes  
Lower Bound = 1  
Find address of A[6]

Solution:
LOC(A[6]) = 4000 + (6 - 1) × 4  
= 4000 + (5 × 4)  
= 4000 + 20  
= 4020  

Answer: 4020

---

## Question 7

Base = 2500  
Size = 2 bytes  
Lower Bound = 5  
Find address of A[9]

Solution:
LOC(A[9]) = 2500 + (9 - 5) × 2  
= 2500 + (4 × 2)  
= 2500 + 8  
= 2508  

Answer: 2508

---

## Question 8

Base = 10000  
Size = 8 bytes  
Find address of A[12]

Solution:
LOC(A[12]) = 10000 + (12 × 8)  
= 10000 + 96  
= 10096  

Answer: 10096

---

## Question 9 (Reverse Type Question)

Address of A[7] = 2048  
Base = 2000  
Size = 4 bytes  
Find index i

Solution:

2048 = 2000 + (i × 4)  
2048 - 2000 = i × 4  
48 = 4i  
i = 12  

Answer: 12

---

## Question 10 (Lower Bound Reverse)

Address of A[i] = 3050  
Base = 3000  
Size = 5 bytes  
Lower Bound = 2  

Solution:

3050 = 3000 + (i - 2) × 5  
3050 - 3000 = (i - 2) × 5  
50 = 5(i - 2)  
10 = i - 2  
i = 12  

Answer: 12

---

## Important Reminder

- Always check lower bound.
- Units must be in bytes.
- Reverse problems are common in exams.
- Calculation mistakes lose easy marks.
