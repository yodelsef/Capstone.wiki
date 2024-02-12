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
## Neural Networks Explained

## Back Propagation

## ReLU/Activation Function

## Essential Matrix Algebra for Neural Networks

## RNNs

## LSTMs

## Transformers