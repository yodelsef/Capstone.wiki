# Deep Machine Learning Explained
Deep Learning is a subset of Machine Learning that utilize deep neural networks to, in this case, perform predictive analysis. Deep learning, at its core, is just math. There are specific modern variants of neural networks that are good for specific purposes, but I will first explain a basic neural network (multilayer perceptron).

References: 3Blue1Brown YouTube Videos: [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) and [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w)

A neural network is essentially a bunch of neurons that are connected in a mesh fashion. That is, a single neuron in one layer is connected to every neuron in the previous layer and every neuron in the next layer. A **neuron** is just a thing that holds a number. The inital value of an input neuron is its **activation**. 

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

This may sound like a lot of math (and it is), but we can simplify this with some basic linear algebra technique. This includes using matricies and vectors. Without the simplifications, this is what the computation would look like:

<pre>
a<sub>0</sub><sup>(1)</sup> = σ(w<sub>0,0</sub> a<sub>0</sub><sup>(0)</sup> + w<sub>0,1</sub> a<sub>1</sub><sup>(0)</sup> + ... + w<sub>0,n</sub> a<sub>n</sub><sup>(0)</sup> + b<sub>0</sub>)
</pre>
>💡 Where 

This is the notationally compact version:

<pre>

    w<sub>0,0</sub> w<sub>0,1</sub> ... w<sub>0,n</sub>    a<sub>0</sub><sup>(0)</sup>       b<sub>0</sub>
σ([ w<sub>1,0</sub> w<sub>1,1</sub> ... w<sub>1,n</sub> ][ a<sub>1</sub><sup>(0)</sup> ] + [ b<sub>0</sub> ])
    ... ... ... ...     ...        ...
    w<sub>k,0</sub> w<sub>k,1</sub> ... w<sub>k,n</sub>    a<sub>n</sub><sup>(0)</sup>       b<sub>n</sub>

</pre>

>💡 Organize the weights into a matrix, where each row of the matrix corresponds to the connections between one layer and a particular neuron in the next layer. Then, organize all the activations into one vector. Then, we can add a vector of the biases, one for each row of weights. Then, the result is fed into the Sigmoid function.

