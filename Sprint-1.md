# Deliverable Statement
The delvierable for Sprint 1 is creating a Recurrent Neural Network and begin testing to demonstrate a proof of concept. 

# Objectives
* Finish coding RNN model ✅
* Proof of Concept ❌
* Testing + Adjust (and repeat) ❌

# Finish Coding RNN Model
I primarily used [this](https://www.youtube.com/watch?v=DKbz9pNXVdE) YouTube video by codemoon. This gave me the basic code for my RNN. 

The major issue I ran into with this is that codemoon has his code spread out among many files. I decided I wanted to put it all in one file, as I will be using this as the base of my Long-Short Term Memory (LSTM) model. 
>💡 This is also where I will be putting my Rust skills to the test, as there are no videos that show the creation of an LSTM model in Rust. 

# Proof of Concept/Testing + Adjust (and repeat)
I fell short at this part of the sprint, as I did not do too much PoC testing with the RNN. I have realized that this will be an extremely easy and short phase, however, due to the way that an RNN works. It is not a question if the network will be able to predict an echo request or reply.

I control the:
* Input vectors
* Number of hidden layers (calculation layers)
* Target vectors
* Learning rate

And it is without a doubt in my mind that the network will be able to tune its hidden layers to reach the target vectors. 

However, I also know that an RNN is not capable of understanding network traffic. Compared to LSTM and Transformer networks, which actually can begin to make meaning of the input it is provided, RNNs can only become good at a single task. My goal is to create a model that will actually understand networking information.

For example, ChatGPT is really a Transformer that has been trained on the english language, making it a Large Language Model. My ultimate goal would be to create a similar model to an LLM, but for networking information. This is just not possible with an RNN. 

 