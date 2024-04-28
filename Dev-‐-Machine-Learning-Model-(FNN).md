> Credit to codemoon on YouTube, whose guide I followed for assistance with building this FNN. [link](https://www.youtube.com/watch?v=DKbz9pNXVdE&t=310s)
The FNN model has a few key components:

* Matrix
* Activation function (SIGMOID)
* Neural Network
* main()

# Matrix Type
When running an FNN, we are multiplying weights and adding biases many, many times. Instead of doing these operations individually, we can utilize matrices as a shortcut. 

My matrix definition looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/aeeab5eb-6a08-40f1-a9a7-8b2341226434)

## impls
Functions or methods that can be called on any variable with type `Matrix`

### randomm()
Weights generally start as a randomized number. To achieve this, we will need a function that will place random weights in the matrix:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/6cfd626d-8bba-4016-bc56-acecc33451d1)

### addm()
We also need to be able to add matrices to apply our biases:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/21b17eea-9116-403e-b7c1-3a3370dfcac3)
>💡 Adding/subtracting matrices is only possible if the matrices have the same dimensions

### subtractm()
We need to be able to subtract the biases during the back propagation process. See back propagation for more.

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/f498774a-ab21-415d-b427-a6505470ea4b)

### dot_multiply()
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


### elementwise_multiply() (Hadamard Product)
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

### transpose()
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


### map()
Map is used during feed forward to map the activation function onto the output. Also used during back propagation to undo the mapping from feed forward. It looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d1d10444-d695-4f9e-8b36-cc7b887443e4)

# Activation Function
The activation function I am using is called the Sigmoid activation function. It looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/e09790b8-788a-470b-88b6-e46871e43f52)

Due to the non-linear nature of activation functions, they are useful for neural networks when fitting a line to non-linear data. Each calculation iteration, we are using different parts of the activation function to build our final curve. 
>💡 Other activation functions, like ReLU, have also been very effective in machine learning models

In code, the Sigmoid activation function looks like:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/30b2a3a2-d9a1-4fa7-a501-7c87e6f82b7c)


# Neural Network type
The Neural Network type is needed to store all the different components of the network:
* layers - Defines the neurons per layer
* weights - Matrix of all our weight values
* biases - Matrix of all our bias values
* data - Holds the calculated data
* activation - Defines the activation function for the network
* learning_rate - Defines the learning rate

In code:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/34c9ca89-2993-42a4-81d4-f4f57f9240e9)


## impls
### new()
The `new()` function initializes a new neural network. It takes layers, the activation function, and the learning rate, and returns a neural network type. This is also where we create a list of matrices for each layer, a list for weights and a list for biases, and randomly initialize the values.

In code:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d1477f5a-a2d6-481b-8b72-5ca3a0511b85)


### feed_forward()
The `feed_forward()` function is where we take our inputs, multiply by the weights, add the biases, map onto the activation function, and repeat until we have reached the final layer of neurons.

The code looks like:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/f5d804f6-f968-4c28-8b43-6d6d71d386cf)

### back_propagate()
Back propagation is how we tune the weights and biases of the neural network. It involves calculating the error based on the computed output and the target output. Then, we create our error gradient matrix, which is used to update the weights and biases accordingly. 

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/0462c6b8-6dbb-4a25-9612-43dd1c492f11)

### train()
The `train()` function is used to feed forward training data, then use back propagation to adjust weights and biases until it can compute the intended output given the inputs. 

In code:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d0ee75c3-a2c2-4df2-be33-69b9fe38fd64)


# main()
We need to do a few things to get the neural network up and running:
* Set training inputs
* Set training targets
* Initialize the FNN
* Run the `train()` function
* Feed forward real data to get output

## Inputs and Targets
Inputs and targets are what train the neural network. In this example, we demonstrate training for an XOR operation:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/f1e18b05-de19-4b6a-a5c9-d68135c729b3)

Then, we specify the associated target values. This is what we want the network to output when it sees the combination:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/3f04044c-005e-4a48-bdb8-952d511ccb0f)


## Initialize the FNN
The next step is to initialize our neural network object. We need to specify the amount of layers, the activation function, and the learning rate.

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d1401618-8ca0-427c-a27b-95a1215c85d6)
>💡 NOTE, we need to specify 2 neurons in the first layer, as we are taking two input values in each dataset. We also need to specify one neuron in the final layer, as we are expecting one output value.

## Train
Then, we simply run our training function on the neural network:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/2ebd2398-97be-4075-80ef-27002fd60dec)


## Feed In Real Data
Now that the network is tuned, we can test it by feeding forward our test case:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/27847aae-cb37-46ca-9c14-26fe520ceb06)

Note that, when running the network, we want to see the output, specifically the data section, which looks like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/0a980679-a592-4fc9-b8aa-596e6975125b)

Now we can see the result in our compiled binary:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/9eabfb2c-e488-43f7-83f1-5cce70b8af03)


# PoCs
Now that you understand how the network is functioning under the hood, lets see how we can apply it.

## Predicting Packet Size
### Scaling
The one caveat I had with my packet size PoC is that I needed to scale my data down to between 0 - 1. Because my testing data has a strict range, I will scale using the following formula:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/0a674b29-776f-4faf-8b67-720c3ce54bd4)

And then I can transform the prediction back into the actual byte size with this formula:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/0ab01be7-787c-47b3-9e65-84435792613c)

### PoC
We collect 6 datasets total, 5 for training, and 1 for testing. These datasets are comprised of six data points each, which represent the total size in bytes of packets that came in over 10 seconds of time. The first 5 data points will be used for training, where we will be trying to predict the next 10 seconds.

Our inputs are as follows:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/54b1d8a2-4756-4e8c-936a-6b345b583565)

And we set our targets for each dataset:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/4c3156e1-0910-407b-a6b9-bdcccb2e7120)

Initialize our neural network (I played around with the layers already):

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/30bdf5ed-253b-4144-b9c3-2636e09ba438)

Train:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/d83b4e37-e2b8-4014-85c7-e421a7e591dd)

Provide inputs for our test dataset (this dataset was NOT in the training):

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/5281bc03-b39b-4e1e-a198-2ff2cd973330)

And feed forward to get a prediction of the sixth data point, or the final 10 seconds, of the dataset:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/852f180a-66ae-4c30-89fa-0b3e7bdf7c13)

And the result is in!!

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/081a0abc-c428-4693-8a2f-6fbea6900980)

## Detecting Malicious Packets

