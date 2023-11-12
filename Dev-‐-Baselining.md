Development details on the packet analysis program

# The Logic
At a high level, this is what the program will do:
1. Grab the packet capture data that has been organized
2. Compute key metrics on the data
3. Store these metrics
4. Discard original packet capture data
5. Convert metrics into baselines

Some data that should be generated at this point is:
1. Total amount of data recieved in `x` amount of time
2. How many packets came in from `x` IP address
3. How many packets were sent out to `x` IP address
4. Total number of times `x` protocol was found as the highest level protocol
5. How many packets came in on `x` port
6. How many packets were sent out on `x` port