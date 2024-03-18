# Week 01 (1/22 - 1/28)
## Accomplishments
This week I made good progress on my RNN. I primarily followed [this](https://www.youtube.com/watch?v=DKbz9pNXVdE) video, where `codemoon` takes you through developing a neural network without relying on many external librarys (just relying on `Rand`, used for random number generation.)

In the video, `codemoon` shows how the network can quite easily solve a simple XOR example:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/4e7ef01e-9432-4284-8d7e-068a63d45588)

I also have been using free time to continue learning about Rust. See [Reference - Rust Book](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Book). 

## Issues
I have made some edits to the program which have led to some errors I am working through. The Rust compiler gives great feedback on why an error may be present, and sometimes even provides the way to fix the issue. 
>💡 Slow coding is a common issue for Rust developers. However, I am willing to put more time into the devlopment considering that my code will be very safe.

## Skills Improved/Lessons Learned
I have continued to improve my Rust coding skills. I also am finding more great resources to further my understanding of Machine Learning and Computer Science concepts.

## Thoughts
I will need to put a lot of thought into how I will adapt the RNN to take inputs from network packets. Some questions I need to answer are:

1. Conceptually, what will I use as inputs? How do I represent this numerically?
2. How many input values to use?
3. How many hidden layers of computation? (Not many due to issue of exploding/vanishing gradient).
4. What will the output look like and how will I interpret this? 

# Week 02 (1/29 - 2/4)
## Accomplishments
The main accomplishment I made this week was understanding the new structure of my program. This mostly entails the features of the backend, and what moving parts are involved in it. I also decided I will be using a web frontend.

## Issues
The main issue I ran into this week is deciding how I would implement the frontend. Until this point, I had envisioned using a native GUI for my application. However, I came to the realization that many modern cybersecurity tools use a web frontend. This format seems to be much more versatile, as the tool could be accessed from machines that do not have the app installed. 

The conveniece factor does come with security implications. Proper IAM will need to be setup, and I will need to test the web app for vulnerabilities.

## Skills Improved/Lessons Learned
I learned a bit about the `axum` webapp framework. Compared to other frameworks, `axum` has the most community support. While this is not going to be the main focus of my capstone from here on out, it is a very important piece of my program, seeing as this is where data will be respresented. 

## Thoughts
While I made some strides on the structure of my overall program, I did not focus on the Machine Learning aspect of my project very much this week. Next week, I hope to transform my generic RNN into a proof of concept for my project. 

# Week 04 (2/5 - 2/11)
## Accomplishments
Finished RNN. See code for more. Also begun implementing WebApp framework, `axum`. 

## Issues
One issue that came about in my demonstration was that the network appeared to be wrong about 25% of the time. I will need to do some tuning to ensure the network is more accurate.

I also need to begin testing for my Proof of Concept.

## Skills Improved/Lessons Learned
Improved my Rust skills. Also improved my understanding of RNNs.

## Thoughts
I want to get the Proof of Concept out of the way so I can begin developing the Long Short-Term Memory model, which will be my biggest challenge yet.

# Weeks 05 - 08 (2/12 - 3/10)
## Accomplishments
The main accomplishments associated with Sprint 2 and Week 8 are changes in direction of my project, as well as understanding the math behind neural networks more. 

**Some Changes in Direction and Further Considerations**
* WebApp format, rather than a local program
* Utilize SIEM logs, due to the fact that network TAPs/SPAN ports are expensive. However, going to continue using packet data for now.
* NoSQL for storing data, however, will continue with flat files for now
* May look into adapting an LLM for the main model
    * However, I would like to build and test an LSTM, as I truly think it will be the most effective model

**Learning the Math**
* Primarily using a playlist from StatQuest with Josh Starmer ([link](https://www.youtube.com/playlist?list=PLblh5JKOoLUIxGDQs4LFFD--41Vzf-ME1))
* Taking notes [here](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Machine-Learning#statquest-with-josh-starmer)

>💡 Because Rust, in comparison to Python, has less libraries available and is more low-level, I need to really understand the math that I will be using so I can build the models properly

## Issues
My main gripes in this sprint are:
* To use NoSQL or flat files
NoSQL could be a more efficient way to store and retrieve data, rather than using flat files. However, this will take some setup that is not really in the scope of this project.

* Utilize SIEM logs or packet info
Network TAPs/SPAN ports are generally expensive to implement, which could be a major drawback of a product like this. This is why I have the idea to instead utilize logs for anomaly detection. However, I would like to stick to the Network Forecasting idea, which will require use of packet data.

## Skills Improved/Lessons Learned
* Improved my calculus skills, learned that the math is a bit more complicated than I thought, but is still manageable
* Improved my application design skills, considering things like cost of TAP/SPAN and how I would be storing data.

## Thoughts
Overall, I am exciting to begin developing my LSTM network. I also want to continue learning about the math behind these networks so I can effectively implement the model using Rust. 


# Week 09 (3/11 - 3/17)
## Accomplishments
## Issues
## Skills Improved/Lessons Learned
## Thoughts

# Week ## (Start Date - End Date)
## Accomplishments
## Issues
## Skills Improved/Lessons Learned
## Thoughts