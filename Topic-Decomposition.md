# Mind Map
![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/c8a9dce7-8bd6-44b0-bbb7-179a91b50df9)


# Outline
My project has a few distinct elements, which are expanded upon below.

## Core Features
### Baselining
The main goal of this project is to be able to generate an acurate and useful network baseline. The intent is that this baseline will be utilized to create rules and alerts if certain anomalous conditions arise. An easy example of this could be detection of an unexpected increase in network traffic.

### Network Statistics
Another goal of this project is to be able to provide reports on certain types of network traffic. I hope to be able to provide these reports in CSV or XLSX format (or both) for ease of analysis. 

## Extended Features
### Attack Detection and Alerting
Once a baseline is created, I am hoping to develop a system of rules and alerts that will reliably detect when suspicious traffic is present. I would most likely utilize heuristic-based detections, if possible.
### AI Predictions and Detections
I think that it would be very cool to implement a ML algorithm that both predicts certain traffic and detects anomalous traffic. This will be a very important element of my project, and I plan on 100% including this. AI/ML will predict traffic for the day, based on previous data. This may function similar to a weather forcast, where the prediction is slightly different from the reality. 
### Traffic of Interest/Decrypting TLS Conversations
I also would like to create a section in my program that holds all traffic that is found to be suspicious. This would be able to be downloaded for further analysis. I would also like to implement decryption of TLS conversations. This would require capturing the plethora of keys within a TLS exchange. 

## Frontend
### Web Interface
A web interface is an option for my program, but currently lower on my list.
### GUI
It is more likely that I will implement a GUI in my Python program with a library called Custom Tkinter. This has a modern look of a GUI and could work for my use case.
### Excel Dashboard
An excel dashboard for my program is a fallback plan. I think Excel could be a very effective way of communicating information. However, a GUI would be ideal. 

## Backend
### Server
I will be using a CentOS Stream 9 server. This will be handling all of the processing. 
### Database
If a database is needed, I will be using SQL Server on Linux, released by Microsoft. 
### Network Tap
I will need a network tap installed at a strategic point in the network to effectively capture information. This device will then send captures to the server for processing. I am going to use Python to invoke a tshark capture. 