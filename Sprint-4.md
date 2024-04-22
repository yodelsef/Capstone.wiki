# Deliverable Statement
The main deliverable of to wrap up my capstone project is to finish the WebApp with a page that visualizes my RNN. This will be a great talking point for my final presentation, and will be cool to look at the data that I generate.

# Objectives
* Finish WebApp structure
    * Analysis page
    * ML/Predictions page
        * Visualize RNN within WebApp
    * MongoDB page
* Tune model (for better data output/implementing LSTM concepts)
* Polish UI ❓
* WebApp Security review ❓

# Discrete Tasks
* WebApp - Analysis page
* WebApp - ML/Predictions page
* WebApp - MongoDB page
* Tune RNN model

[Link to project board](https://github.com/users/JoeyTaubert/projects/2/views/1)

# Task Write Ups
The above tasklist changed a lot as the sprint progressed. While I still want to create the visualization piece in the WebApp, I opted to do more work with the neural network to see where I can push it (demonstrated and discussed in the Sprint 4 report Canvas assignment). 

* Traffic Size Predictions
* Analyzing DNS Traffic
* Detecting a SYN flood

I also spent a lot of time detailing how the model actually works in code. See [Dev - Machine Learning Model (RNN)](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-Machine-Learning-Model-(RNN))

# Project Outcomes
Overall, I had a lot of fun with learning about and playing around with machine learning. 

I learned the basics of Rust, and some more advanced concepts as well. I think this will be super useful for me in the future if I want to continue in tool development.

I learned about machine learning, specifically nerual networks. I learned about how they work, and I learned how we can use them to perform prediction and analysis tasks.

I directly applied these skills to predicting the total size, in bytes, of packets captured by a machine. I hope to continue my work through the final "off-week" of capstone to apply these predictions to real-time data. 

I also explored the surface of DNS packet analysis using machine learning, as well as looking at detecting SYN flood attacks. 

I spent some time working on a WebApp, which I hope to use to display the real-time data, if I can get to this part during the last "off-week."

I hope to continue to develop this project into the future. I want to push the prediction mechanism further by predicting traffic size a day in advance. I also want to look more into creating models of user traffic for anomaly detection. I would also like to experiment further with what I can do by providing a neural network with raw packet data, and see what trends it can pick up on without any outside intervention. 

<!---
# Old Content

# Objectives
* Rewrite RNN so that it incorporates LSTM concepts. Currently, the RNN implements the following concepts:
    * Matrices for simplifying the math
    * Activation function (Sigmoid)
    * Feed Forward function
    * Back Propagation Function (gradient descent)
    * Training function (for targets)

The LSTM will need to build on this by implementing the following new concepts:
    * Input Gate
    * Forget Gate
    * Output Gate
    * Careful Initialization of Weights
        * As opposed to random initialization
    * New State Vectors for Hidden State and Cell State
    * New Training Function/Modify Training Function
    * New Activation Function (ReLU or Softsign)
    * Set Dropout Rates for Connections Between LSTM Cells

I do want to look into adapting an LLM for this purpose, but I do think that LSTM will yeild me the best results. Adapting an LLM could just be easier, as the hype around them has fostered more development for Transformer models.

# Discrete Tasks
* Modify RNN
    * Decide what data type we are going to be working with: computed metrics (int/float) or raw packet data (string of raw bytes)
    * Clean up error handling to reduce panics (maybe save this for Sprint 4)
    * Feed info from my capture files directly into the network inputs
* Add LSTM concepts
    * Same concepts from above 
* Develop WebApp dashboard
    * Using the `axum` framework

## Modify RNN

### Decide on Data Type
The current state of my RNN works only with float values. This may not be an issue if I choose to use computed metrics as my input, which is highly likely. 

However, if I want the model to work with raw packet data, I would need to edit the model to be able to work with a string of bytes. This may not fit under the scope of the project, but it could be necessary if this project drifts towards Transformer networks/LLMs.

### Clean Up Error Handling
The current RNN implements some validation checks, mostly for the matrix algebra to ensure that we are not performing an algebraic operation on the wrong size matrix. However, these checks lead to a panic in the program, and need to be handled gracefully. 

## Add LSTM Concepts
The following concepts will need to be implemented in code.

* Input Gate
* Forget Gate
* Output Gate
* Careful Initialization of Weights
    * As opposed to random initialization
* New Training Function/Modify Training Function
* New Activation Function (ReLU or Softsign)
* Set Dropout Rates for Connections Between LSTM Cells
* New State Vectors for Hidden State and Cell State

--->