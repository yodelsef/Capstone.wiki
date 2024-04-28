Jump to [StatQuest](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Machine-Learning#statquest-with-josh-starmer)

# Deep Machine Learning Explained
Deep Learning is a subset of Machine Learning that utilize deep neural networks to, in this case, perform predictive analysis. Deep learning, at its core, is just math. There are specific modern variants of neural networks that are good for specific purposes, but I will first explain a basic neural network (multilayer perceptron).

A neural network is essentially a bunch of neurons that are connected in a mesh fashion. That is, a single neuron in one layer is connected to every neuron in the previous layer and every neuron in the next layer. A **neuron** is just a thing that holds a number. It can also be thought of as a function that takes in all of the outputs from the previous neurons and outputs one value. The inital value of an input neuron is its **activation**. 

A neural network consists of three types of layers:
* Input Layer
* Hidden Layers
* Output Layer

The **input layer** is where inputs are provided to the neural network. I will be providng packet data to the network via the input layer. 

The **hidden layers** is where most of the math happens, which I will explain a bit later.

The **output layer** is where the network makes its decisions. 

At the core of Machine Learning, decisions are made via patterns. Patterns in the activations of the first layer determine a patern of activations for the next layer, and those patterns determine a pattern in the output layer. The "brightest" neuron in the output layer is the "decision" that the model is making.

The amount of layers in the **hidden layers** is variable. They are meant to represent the progression of making the decsion, where each letter is a step closer to the decision. It is debatable if this is actually how a neural network works.

## The Math
So how do we make calculations with a neural network? 

At the first layer, we start with **activations**. To get to the next layer, we assign a **weight** to each of the connections from the first layer to the next layer neuron. Using this, we can compute a weighted sum that is *almost* the value for the next neuron. 

When this weighted sum is computed, it can come out to a wide range of numbers. To combat this, we utilize a function that will compact the full range into a smaller value. For example, from -20 to 20 to -1 to 1. One such function is the **Signoid** function (another common one is ReLU).  

The final addition to this calculation is the addition of a **bias**. As an analogy, I like to think back to chemistry class. Chemical reactions require a certain threshold of energy called the activation energy. The addition of the bias serves a similar function as the activation energy of a reaction. It ensures that the value of a neuron must exceed the bias before it is considered "activated".
>💡 Note that it is important to multiply the weights and add the bias BEFORE using the Signoid function.

This may sound like a lot of math (and it is), but we can simplify this with some basic linear algebra technique. This includes using matricies and vectors. Without the simplifications, this is what the computation starts off looking like:

<pre>
a<sub>0</sub><sup>(1)</sup> = σ(w<sub>0,0</sub> a<sub>0</sub><sup>(0)</sup> + w<sub>0,1</sub> a<sub>1</sub><sup>(0)</sup> + ... + w<sub>0,n</sub> a<sub>n</sub><sup>(0)</sup> + b<sub>0</sub>)
</pre>
>💡 Where **a** is for activation values, **w** is for weights, and **b** is for biases. σ represents the Sigmoid function.

This is the mathematical representation of all of the calculations:

<pre>
    w<sub>0,0</sub> w<sub>0,1</sub> ... w<sub>0,n</sub>    a<sub>0</sub><sup>(0)</sup>       b<sub>0</sub>
σ([ w<sub>1,0</sub> w<sub>1,1</sub> ... w<sub>1,n</sub> ][ a<sub>1</sub><sup>(0)</sup> ] + [ b<sub>0</sub> ])
    ... ... ... ...     ...        ...
    w<sub>k,0</sub> w<sub>k,1</sub> ... w<sub>k,n</sub>    a<sub>n</sub><sup>(0)</sup>       b<sub>n</sub>
</pre>

>💡 Organize the weights into a matrix, where each row of the matrix corresponds to the connections between one layer and a particular neuron in the next layer. Then, organize all the activations into one vector. Then, we can add a vector of the biases, one for each row of weights. Then, the result is fed into the Sigmoid function. 

The wrapped Sigmoid function is individually applied to the resulting vector, as shown:
<pre>
     x         σ(x)
σ( [ y ] ) = [ σ(y) ]
     z         σ(z)
</pre>

The simplified statement is:
<pre>
a<sup>(1)</sup> = σ(Wa<sup>(0)</sup> + b)
</pre>
>💡 Where "W" is the weight matrix, "a<sup>(0)</sup> is the activations vector, "b" is the vector of biases, and "a<sup>(1)</sup>" is the activation value of the next neuron. 

# How Neural Networks Learn
Neural networks are designed to utilize a process called **gradient decent** to adjust weights so that the next computation will be more accurate. 

You must start by providing the model labeled data to train on. Then, you show the model a set of unlabeled data to test the accuracy of the results. 

The **cost** value is a numeric value of how far off the computed output neurons were from the correct values of output neurons (usually all 0.00 except for the correct neuron, which would be 1.00). To get this, you add the squares of the differences between each of the computed output activations and the correct values. Then, you add all of these together to get the cost. For example, the computation for one neuron could be <code>(0.41 - 0.00)<sup>2</sup></code>. 
>💡 This is the computed activation minus the correct activation, squared. This is computed for each neuron and then added together. Therefore, a high cost means that the network is innacurate, and a low cost means that the network is very accurate.

The cost is a good start, but we also need to tell the network how to adjust its weights properly. This is where gradient decent comes into play.

Picture a curve with muliple dips and peaks, where some dips are lower than others and the edges of the curve shoot to positive infinity. This line is C(w). The weight (w) is a single point on the curve, which is initially randomized. It so happens that the lowest point on C(w) is the most ideal weight value.

While it is very difficult to find the global minimum of C(w), it is much easier to find a local minimum. We determine the current slope of the line, and move in the negative direction. As we approach the local minimum, the slope approaches 0. This is the basic idea of gradient decent.

This gets much more complicated as we work in more inputs. For example, with two inputs, we get a graph C(x,y). Graphed, this looks like a flat surface with many dips and peaks in it. As the inputs increase, the dimensions of the gradient increase. These become much harder to visualize, so we rely on mathematics to calculate this by computing the slope (∇C) and then taking a small step in the negative (-∇C) direction. 
>💡 ∇ is the nabla character, which represents the differential operator for gradients. This is a multivariable calculus concept that I barely am grasping. I am sure I did not explain it perfectly, and it may benefit to watch the second video listed in the references at the bottom.

## The Math
We can visualize the math by starting with a vector of all of the weights and bias computations into one large column vector, W. We then have a second vector of the negative gradient of the cost function for each weight, -∇C(W). We can take each value from the cost vector and add it to the weight vector to make our adjustment. For example, we take the first item from the cost vector and add it to the first item in the weight vector. Then we take the second item from the cost vector and add it to the second item in the weight vector, and so on. 

# Supervised vs. Unsupervised
## Supervised
(From Chat GPT)

Supervised learning involves training a neural network on a labeled dataset. This means that each input in the training set is paired with the correct output. 

The network learns to map inputs to outputs based on these examples, typically used for classification and regression tasks.

Strengths:
* Accuracy - Tend to be highly accurate, especially with large, well-labeled datasets.
* Predictability - Provide predictable outputs for known data types.
* Feedback Loop - Direct feedback helps in fine-tuning the model’s performance.

When it comes to my project, supervised learning would be the best choice in most areas. This is because well-labeled datasets could allow for accurate trend prediction. For example, if a certain input of network traffic is labeled with a certain trend, the network can learn to pick up on this trend. 

## Unsupervised

Unsupervised learning involves training a neural network on data without any labels. The goal is often to learn the underlying structure or distribution in the data. 

Common tasks include clustering, dimensionality reduction, and feature learning.

Strengths:
* No Need for Labeled Data - Can work with unlabeled data, which is more abundant and easier to acquire.
* Discovery of Hidden Patterns - Can discover unknown patterns or relationships in the data.
* Flexibility - More flexible in handling different types of data and relationships.

I think that unsupervised models could be good at detecting anomalies in traffic. This is because, given some network data as input, the model could pick up on patterns that are not apparent, such as patterns of malicious or anomalous activity. 

# Back Propagation


References: 3Blue1Brown YouTube Videos: [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk), [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w) and [What is backpropagation really doing?](https://www.youtube.com/watch?v=Ilg3gGewQ5U).


One model I would like to create would rate the confidence that a packet/conversation is suspicious. 

Rate each packet based on how closely the bytes of the packet compare to a typical packet. (Issues would come in when you have encrypted data, but maybe we can ignore the payloads )

Alternatively:
1. Allow the model to interpret packets at the byte level.
2. Allow the model to attempt to interpret/guess the purpose of the packet. This should reflect the packet's role in the overall conversation.
3. Put the conversation together.


# StatQuest with Josh Starmer
## Essential Main Ideas of Neural Networks
The point of a Neural Network is to make accurate predictions based off of its trained dataset. It does this by fitting a line to the dataset that it trains on. 

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/171e110f-e675-4709-b261-bf3ee453de8c)

A Neural Network consists of nodes and connections between the nodes. The connections have parameter values that are estimated when a line is fit to the dataset, through a process called back propagation. 

Each node has a "curve" which can represent just a part of the line that is fit to the dataset. There are many of these, softplus, ReLU, Sigmoid, etc. These are called Activation Functions.

A Neural Network has input nodes, hidden layers, and output nodes. You can have multiple input and output nodes, and you can have multiple hidden layers with varying numbers of nodes in each layer. When starting with a new Neural Network, you have to guess how many of these hidden layers to use and adjust based on performance. 

To calculate one node, it follows the math like this:
```
a ( i * w + b )
```
>💡 Where *i* is the input value, *w* is a weight, *b* is a bias, and *a* is the activation function.

The `i * w + b` calculation essentially gives us an x-axis coordinate for the activation function, which, when plugged in, will yield the y-axis coordinate. Through this process, we will essentially be resulting with a curve that corresponds to a narrow range of values from the activation function. Because the connections have different parameters, we will be using different parts of the activation function.

By adding the resulting curves together, we can create the line of best fit for the data.

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/91c3a9f2-09d8-4a56-9d60-922cbcaa13b1)

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/cb7798fb-f706-4734-9646-00cd2fe63c08)

## The Chain Rule
A derivative essentially tells us how steep the slope of a line is at any given point. This is calculated using the Power Rule. The Power Rule is where you multiply an axis (x) value by its power, then raise it to the power minus 1.
<pre>
x = 2<sup>3</sup>
dx = 3 * 2<sup>3-1</sup>
</pre>

The essence of The Chain Rule lies in the fact that we can use derivatives to make relationship connections between two sets of relationships. For example, if we know the relationship between height & weight, and we know the relationship between height & shoe size, we are able to determine the relationship between weight & shoe size.

Most of the time we only know one of these relationships, and we must solve for the other relationship. This starts to get into some crazier algebra/calculus, so check out the quest!

The Chain Rule most importantly applies to the Residual Sum of Squares, which is a commonly used loss function for Machine Learning algorithms. This is used to calculate the error in a neuron, or how far off our line is from the ideal fit. 

Imagine we have the relationship between Height & Weight. We have a point (Observed Height) in the relationship, but we do not know where to put the line (Predicted Height) so that it goes through the point, so we randomly draw a line. 

We can plot the difference (residual) on a graph: `Residual = (Observed - Predicted)`. Where the y-intercept of the line is plotted on the x-axis and the Residual is plotted on the y-axis. This represents our relationship between the residual and the intercept of the line. As we change the intercept of the line we placed on the Height & Weight relationship, the Residual & Intercept relationship also will change. 

The Squared Residual is the relationship between the Residuals (x-axis) and the Squared Residuals (y-axis), where Residual<sup>2</sup> = (Observed - Predicted)<sup>2</sup>.

The goal is to find where the derivative of the Squared Residual lies in respect to the Intercept is 0 (or its lowest possible value).

Now we use The Chain Rule to do some maths that are kind of complicated, so check out the quest.  


## Gradient Descent
Least Squares is a linear regression process that uses some complicated math to figure out the line of best fit. It essentially will square the distance from each point to a given line. The more minimal this calculation, the better the fit of the line.

Linear Regression is when we optimize the Intercept and Slope. Logistic Regression is when we optimize a "squiggle". There are many types of regression.

Gradient Descent is useful because, if we use Gradient Descent to find the optimal line of best fit, we can also find the optimal "squiggle", or even the optimal clusters. 

Assuming we know the slope and want to find the optimal intercept, we first need to pick a random intercept.

We can evaluate how well the line fits the data with the Sum of the Squared Residuals (loss function). As we change the Intercept and calculate the Sum of Squared Residuals, we can graph the relationship. Usually the lowest value of the Sum of Squared Residuals is the best line of fit, but what if we have not already graphed the lowest point? We wouldn't want to graph EVERY point, that would take way too long.

Gradient Descent makes sure we find the lowest point most effectively. It takes big steps when far away from the optimal, but much smaller steps as it approaches the lowest value (the size of the step is related to the slope). `Step size = slope * learning rate`. 

Gradient Descent will stop when the step size is very close to 0 (0.0001). Gradient Descent will also stop after 1,000 steps.

Gradient Descent is especially useful because it can be used when it is not possible to solve for when the derivative of the relationship of the Sum of Squared Residuals with respect to the x-axis value (Intercept in this case) equals 0.  

Now, Gradient Descent gets more complicated when we want to find the best value for intercept AND slope. We get a 3d graph, where one axis is the Sum of Squared Residuals, one axis is the intercept, and one axis is the slope. Again, we want to find the lowest point on the resulting surface.

More complicated maths here, check out the quest.

The basic steps for Gradient Descent:

1. Take the derivative of the Loss Function for each parameter in it
2. Pick random values for the parameters
3. Plug parameter values into the derivatives
4. Calculate the step sizes: `Step Size = Slope x Learning Rate`
5. Calculate the New Parameters: `New Parameter = Old Parameter - Step Size`
6. Repeat 3-5 until the Step Size is very small or you reach the Maximum Number of Steps

Stochastic Gradient Descent uses a randomly select subset of the data at every step, which can be useful when working with lots of data points.

## Back Propagation
Two main ideas:
1. Using the Chain Rule to calculate derivatives
2. Plugging the derivatives into Gradient Descent to optimize parameters

We use The Chain Rule to find the derivative of the Sum of the Squared Residuals with respect to the derivative of a parameter we are trying to find. Using The Chain Rule, we can find the equation of this derivative, set the parameter to 0 temporarily (because it is a bias, a weight would be random), and plug it into Gradient Descent to find the lowest derivative of the relationship between the Sum of the Squared Residuals and the desired value. 

When the step size of Gradient Descent approaches 0, we have the optimal parameter value. 

When it comes to multiple parameters, we can optimize them at the same time. 

We start with giving the weight parameters random values, and any biases start at 0. 
>💡 Note that initializing weights can be done using Standard Normal Distribution, but this is only one of many ways to initialize weights

Then, we calculate our initial curves using the values we have picked at random. 

Based on the resulting curve, we calculate the Sum of the Squared Residuals to see how far off our curve is from what the curve should look like. We can plot the Sum of the Squared Residuals with respect to the unknown parameter. 

We optimize the parameter by finding the derivative of the Sum of the Squared Residuals with respect to the parameter we are trying to find. Then, we plug this derivative into the Gradient Descent algorithm to find the optimal value for the parameter. 

We can also do this for finding the optimal value of all parameters at the same time. 

Insert crazy maths here, check out the quest.

## ReLU/Activation Function
Activation functions are located in the hidden layers. It is also common to find an activation function right before the final output.

When computing in a Neural Network, we start with an input. This input travels to the next neuron by being multiplied by a weight and added to a bias. This gives us an x-axis coordinate to plug into the Activation Function in the hidden layer.

ReLU is an activation function that will output (or, give us a y-axis value) the larger number between either 0 or the input value. 

ReLU has one small problem due to the nature of its shape. It is basically a bent shape, where it is flat and then becomes a straight diagonal line. This is an issue for Gradient Descent, because we cannot find a derivative of the point where we go from flat to diagonal. We get around this by defining the derivative as 0 or 1.  

## Multiple Inputs and Outputs
When we have one input, all inputs can be plotted on a single x-axis. When we have one output, all outputs can be plotted on a single y-axis. That makes it very simple to visualize these examples, and how the portions of the activation functions we use map to the graph. 


WIP



## Essential Matrix Algebra for Neural Networks


## RNNs


## LSTMs


## Transformers