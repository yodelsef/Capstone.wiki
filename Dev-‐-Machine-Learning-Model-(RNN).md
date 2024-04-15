> Credit to codemoon on YouTube, whose guide I followed for assistance with building this RNN. [link](https://www.youtube.com/watch?v=DKbz9pNXVdE&t=310s)
The RNN model has a few key components:

* Matrix
* Neural Network
* Activation function (SIGMOID)
* main()

# Matrix Type
When running an RNN, we are multiplying weights and adding biases many, many times. Instead of doing these operations individually, we can utilize matrices as a shortcut. 

Our matrix definition looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/aeeab5eb-6a08-40f1-a9a7-8b2341226434)

## impls
Functions or methods that can be called on any variable with type `Matrix`

### Randomizer
Weights generally start as a randomized number. To achieve this, we will need a function that will place random weights in the matrix:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/6cfd626d-8bba-4016-bc56-acecc33451d1)

### Add Matrices
We also need to be able to add matrices to apply our biases:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/21b17eea-9116-403e-b7c1-3a3370dfcac3)
>💡 Adding/subtracting matrices is only possible if the matrices have the same dimensions

### Subtract Matrices
We need to be able to subtract the biases during the back propagation process. See back propagation for more.

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/f498774a-ab21-415d-b427-a6505470ea4b)

### Dot Multiply
Dot multiplication is a linear algebra concept where we calculate the dot product of all rows and columns. It is a major portion of our feed forward function, as well as our back propagation function. A simple example is:

```
// Matrix A (2x3)
A = [[1, 2, 3],
     [4, 5, 6]]

// Matrix B (3x2)
B = [[7, 8],
     [9, 10],
     [11, 12]]

// Matrix C (2x2)
C = [[(1*7 + 2*9 + 3*11), (1*8 + 2*10 + 3*12)],
     [(4*7 + 5*9 + 6*11), (4*8 + 5*10 + 6*12)]]
```

In code, this looks like:
![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/75e3bd44-e5ff-4f9a-8e9b-7b88caada392)
>💡 Dot multiplication requires that the number of columns in matrix A equals the number of rows in matrix B


### Elementwise Multiplication (Hadamard Product)
Elementwise multiplication is the process of multiplying each value of matrix A against the value of the same position in matrix B. A simple example is:

```
// Matrix A (2x3)
A = [[1, 2, 3],
     [4, 5, 6]]

// Matrix B (2x3)
B = [[7, 8, 9],
     [9, 10, 11]]

// Matrix C (2x3)
C = [[1*7, 2*8, 3*9],
     [4*9, 5*10, 6*11]]
```

In code, this looks like:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/a453f1ae-3d29-4f23-a1c6-e6583310905a)
>💡 Matrices need to be the exact same dimensions!

### Transpose
Used during back propagation. Transposing a matrix is when the rows are flipped into columns, and the columns are flipped into rows. For example:

```
// Matrix A (2x3)
A = [[1, 2, 3],
     [4, 5, 6]]

// Matrix B (3x2) (transposed)
B = [[1, 4],
     [2, 5],
     [3, 6]]
```

In code:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/4e59de37-a123-491c-a0ca-79935c58495c)


### Map
Map is used during feed forward to map the activation function onto the output. Also used during back propagation to undo the mapping from feed forward. It looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d1d10444-d695-4f9e-8b36-cc7b887443e4)
