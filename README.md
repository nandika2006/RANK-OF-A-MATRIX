# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
#### Step 1: Import the NumPy library using import numpy as np.

#### Step 2: Get the elements of the matrix from the user and store them in a NumPy array.

#### Step 3: Use the np.linalg.matrix_rank() function to calculate the rank of the given matrix.

#### Step 4: Display the calculated rank of the matrix using the print() statement.
## Program:

```
#Program to find the rank of a matrix.
#Developed by: NANDIKA S
#RegisterNumber: 212224230175
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
matrix = np.array([
    [3, 2, 5],
    [1, 1, 2],
    [3, 3, 6]
])

rank = np.linalg.matrix_rank(matrix)
print(rank)


```

## Output:
<img width="1256" height="308" alt="Screenshot 2026-12-11 135338" src="https://github.com/user-attachments/assets/bc17720e-77fe-4ee2-9ba4-4206370bd634" />


## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

