# Deliverable Statement
The deliverable for this sprint can be split into two main pieces:
* Stand up database
    * MongoDB
* Alter logic to interact with database
    * cap.rs - Send packet data to MongoDB collection "packets" in the "captures" database
    * analysis.rs - Pull packet data from MongoDB, insert calculation into various collections under a "metrics" database
    * ml.rs - Pull inputs from "metrics" database
* WebApp dashboard
    * To display the network forecast, and other info

# Objectives
* Stand up MongoDB
* Edit logic
    * cap.rs
    * analysis.rs
    * ml.rs
* Stand up WebApp
    * axum

# Discrete Tasks
## Stand up MongoDB
1. Download and install MongoDB
2. Configure MongoDB
3. Set up database structure

See [MongoDB](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-Setup#mongodb)

## Edit logic
1. Edit cap.rs
    * Need to insert packet data into the database in a parsable format
2. Edit analysis.rs
    * Need to pull from the data that cap.rs inserted into Mongo
    * Need to insert analysis results back into a separate database in Mongo
3. Edit ml.rs
    * Need to pull RNN inputs from Mongo
    * May need to insert the predicted value into Mongo, depending how visualization works 

See [Storing the Data w/ MongoDB](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-Packet-Capture-and-Parsing#storing-the-data-w-mongodb)

## Stand up WebApp
1. Import business logic into axum's format
    * Routers - Routes a specific URL path to a handler
    * Handler - Function that accepts and extractor, returns a response
    * Extractor - Used to pick apart requests to obtain the data needed for processing
2. Develop frontend UI

See [Dev - WebApp (axum)](https://github.com/JoeyTaubert/Capstone/wiki/Dev-%E2%80%90-WebApp-(Axum)#overview)


# References
[References](https://github.com/JoeyTaubert/Capstone/wiki/References)