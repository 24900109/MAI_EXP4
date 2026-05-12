# EIGENVALUES-AND-EIGENVECTORS
## Name: KIRUTHIKA N
## Register number: 212224230127
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 :
Read the given square matrix.
### Step 2: 
Import the NumPy library and store the matrix in array form.
### Step 3:
Using np.linalg.eig(), obtain the eigenvalues and eigenvectors of the given matrix.
### Step 4: 
Display the eigenvalues and the corresponding eigenvectors.

## Program:
```
#Program to find the eigen values and eigen vectors.
#Developed by: KIRUTHIKA N
#RegisterNumber: 212224230127

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np

A = np.array([[-2,2,-3],
              [2, 1,-6],
              [-1,-2,0]])
              
values, vectors = np.linalg.eig(A)

print("Eigen values are", values, "and Eigen Vectors are", vectors)
```

## Output:
<img width="1376" height="174" alt="4" src="https://github.com/user-attachments/assets/54af9be2-12b9-4100-8328-7f7404f80542" />


## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
