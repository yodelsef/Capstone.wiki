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
This week yielded tangible results that I am very happy with:
* Further fleshed out WebApp structure, stood up "Hello World" example
    * See [Dev - WebApp (Axum)](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-WebApp-(Axum)#overview)
* Implemented MongoDB
    * See [MongoDB](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-Setup#mongodb)
* Edited capture program to push packet data to MongoDB
    * See [Storing the Data w/ MongoDB](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-Packet-Capture-and-Parsing#storing-the-data-w-mongodb)

## Issues
The main issue this week popped up while I was editing my capture program to push packet data into MongoDB.

The `mongodb` crate in Rust relies heavily on its fully async API that supports `tokio` to make this happen. I have not done much with async Rust yet (although I did dedicate some time over winter break to getting at least introduced to the concept). 

The current program flow is as follows:
1. Packet is captured
2. Packet is passed to parsing function, where all data fields are parsed out and passed to an instance of my `PacketStruct` type
3. The `PacketStruct` is passed to the `insert_packet_to_mongo()` function
4. Move on to next packet

The issue arises when we pass the packet info into MongoDB. Due to the async nature of the API, we must `.await` until the DB interaction is finished until we can resume capturing packets. This is obviously not desirable, as I don't want to miss any packets coming in.

The solution is to spawn an async task via `tokyo` that will handle the DB operation:
```
tokio::spawn(async move {
    insert_packet_to_mongo(packet_data).await.expect("[-]ERROR: Failed to start insert_packet_to_mongo function.");
});
```

I had some other minor issues around marking my `main()` and `capture()` functions as async, but it was a quick fix.

## Skills Improved/Lessons Learned
* General Rust Coding
* Async Rust (tokio)
* axum (WebApp)
* MongoDB 

I learned that async Rust can introduce unintended side-effects that may not always be desirable. It is important to understand these concepts. I was lucky that I had enough understanding to catch my mistake and fix it. 

## Thoughts
I have paved the way for another extremely productive week. What I would like to get done over the next week are as follows:
* Edit `analysis.rs` to query database for packet data, compute key metrics, and store key metrics in DB
* Edit `ml.rs` to take in key metrics from DB and predict future metrics
* Set up WebApp
    * Import logic
    * Design frontend layout

# Week 10 (3/18 - 3/24)
## Accomplishments
* Worked on analysis piece of program
    * Reprogrammed so that data is retrieved from MongoDB
    * Working on computing and storing key metrics
* Figured out top deliverables by the end of Sprint 3
    * Finish editing **analysis.rs**
    * Change **ml.rs** to take inputs from DB query
    * Work on WebApp
        * HTML Frontend/UI
        * Import logic into `axum` framework
## Issues
My major issue this week was figuring out how to query MongoDB from Rust.

I primarily wanted to base my query on timestamps, so I can get all the data for a certain time period. For now, this is a start.

The first metric I am using is the total data in bytes that was seen in the time period. 

I was able to get the program to query based on (greater than) a start timestamp and (less than) an end timestamp. This gets all packets between the start and end timestamps. 

Then, I grab all of the **length** fields, and add it. This gives me total bytes across all packets in the time period.

If I use three of these calculations, I could get the totals for the last three days. Then, I can pump them over to the Neural Network, where I will get an output prediction of the next day.

## Skills Improved/Lessons Learned
* Rust coding
    * `mongodb` crate
* Project management
    * Identifying deliverables 

## Thoughts
Next week I plan to set aside plenty of time to finish my top priorities. I would like to get the main logic finished, so then I can being to build out the WebApp. 

If I can get this done before the start of Sprint 4, I will be in good shape to put polishing touches on the model and UI. 

# Week 11 (3/25 - 4/7)
## Accomplishments
* Created new database "metrics" in MongoDB for holding key metrics
    * Each metric will have its own collection (e.g. total_size, source_port, etc...)
* Analysis program now computes key metrics and inserts them into DB
* Continued working on importing logic into WebApp
* WebApp progress
    * Capture page created and completed
        * Allows you to set interface & number of packets
        * Allows you to start captures
    * Began work on analysis page 


## Issues
The first major issue I ran into when creating the capture page was the introduction of a new topic that I needed to learn: shared states. 

I needed to capture some user input, which I wanted to display to the user on a separate page. To be able to display this data across multiple pages (handlers), I needed to implement a shared state for the parameters. 

```
#[derive(Clone, Deserialize, Default)]
/// Struct for holding the capture parameters
struct CaptureParams {
    interface: String,
    num_packets: u32,
}

// State tracking of the capture parameters for shared state
#[derive(Clone, Default)]
struct CaptureConfig {
    capture_params: Arc<RwLock<CaptureParams>>, // Rwlock for preventing multiple threads from writing to the data at once
}
```

This led into my second issue, which occured with my handlers that process the user input. I needed these functions to take in the form and the state as parameters. After looking into this issue for hours, I found a handy procedural macro `#[debug_handler]`, provided by the `axum-macros` crate. 

My issue was in the order of the parameters, which I had as Form, State. The Form parameter consumes the entire request body, so that State will not be processed properly. The fix was to put the Form parameter as the last parameter.

```
async fn submit_capture(
    State(state): State<CaptureConfig>,
    Form(data): Form<CaptureParams>,
) -> Redirect {
    let mut params = state.capture_params.write().await;
    params.interface = data.interface;
    params.num_packets = data.num_packets;
    Redirect::to("/capture.html")
}
```

## Skills Improved/Lessons Learned
* WebDev
* Rust coding
* Code troubleshooting

## Thoughts
I hope to finish the basic pages in the next week, so that I can focus my time on visualizing the RNN as a good talking point for my presentation. 

# Week 12 (4/8 - 4/14)
## Accomplishments
* Touched up Capture page
* Started on Analysis page
* Switched gears to finishing the model
    * Working on allowing user input to dictate
        * training inputs/targets
        * prediction of following timeline
        * continuous training and predicting

## Issues
No major issues this week, aside from only having one week left...

## Skills Improved/Lessons Learned
* Rust coding
    * Axum
    * RNN
* Math skills
    * Linear algebra - matrix arithmetic, linear regression
    * Calculus - derivatives, the chain rule

## Thoughts
I have a strict timeline on how I can finish out the project:

Phase 1: FINISH MODEL (Due 4/15)
* Training datasets with targets (based on real data)
* Get some one-minute datasets
    * depending on training needs, may need more datasets
* For each dataset 
    * take metrics of each 10 second interval
    * pump first 5 metrics as training
    * 6th metric as target
* On the dataset you would like the prediction of (NOT ONE THAT HAS ALREADY BEEN TRAINED ON), provide first 5 metrics 
compare output to the 6th metric of that dataset
* Pull feed-forward inputs from metrics database based on current time

Phase 2: Continuous training (Due 4/17)
* Pull training datasets on the fly by computing timestamps and querying Mongo
* Grab target value based on real metric once it comes in and train on it

Phase 3: WebApp (Due 4/19)
* Submitting analysis form (may skip this, analysis will be automated)
* Predictions page
    * https://users.rust-lang.org/t/is-it-possible-to-create-and-show-plotters-graphs-directly-via-axum-without-wasm/98554 
* Mongo page (for interacting with the database
    * Commented out currently

# Week 13 (4/15 - 4/21)
## Accomplishments
* Polished Packet Size PoC
* Started on DNS Exfil PoC
* Started on SYN FLood PoC

## Issues
The main issues I had this week was in during the process of data collection and handling for my new PoCs. I had written my original capture and analysis programs with packet size in mind as a metric. 

If I wanted to pull out other metrics (e.g. domain field of DNS requests) to store in MongoDB, I needed to overhaul my capture program and analysis program to be able to capture relevant metadata in the packets, as well as compute the needed metrics.

This meant that, for my newly started PoCs, I needed to create my own datasets that could scale properly to work as inputs for my network. 

## Skills Improved/Lessons Learned
* Rust Programming
    * Specifically using nested `for` loops to access a Vec<Vec<f64>>
* Neural Networks
    * How training affects outputs
    * What kinds of outputs we can actually get
        * Boolean (e.g. 0, 1. No, yes. Undetected, detected. etc...)
        * Values (e.g. packet size)

## Thoughts
I would like to still create a good visualization on my WebApp. If I don't get to this, I will at least be manually creating some graphics. 

<!--
# Week ## (Start Date - End Date)
## Accomplishments
## Issues
## Skills Improved/Lessons Learned
## Thoughts
-->