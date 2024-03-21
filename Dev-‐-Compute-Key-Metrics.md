I need to condense the packets into key metrics that I can feed the model. 

Key metrics include:
1. Total size of network traffic in bytes
    * Average packet size
    * Total amount in timeframe
2. Metrics on specific IPs
    * How many packets were sent/came from `x` IP/port
3. 

# Inserting, Querying, Deleting Data from MongoDB

## Inserting
Inserting an entry looks like this, which will be handled automatically by the capture program within Rust:
```
db.traffic.insertOne({
    number: 1,
    time: "2023-12-24T04:28:41.257",
    protocol: "UDP",
    source_mac: "00:50:56:c0:00:08",
    source_ip: "192.168.14.1",
    source_port: 57621,
    dest_mac: "ff:ff:ff:ff:ff:ff",
    dest_ip: "192.168.14.255",
    dest_port: 57621,
    length: 86,
    payload: [69, 0, 0, 72, ...] // Truncated 
});
```
>💡 This structure is just an example, and does not reflect the actual structure of the data


## Querying 
Querying data looks like this:
```
db.packets.find({ protocol: "TCP" })
```

### Deleting
I will need to delete data from the collection/table during the development process.

The format for deleting one entry:
```
db.packets.deleteOne({ "field": "value" });
```

For example, this will delete the first entry found that matches the following filter:
```
db.packets.deleteOne({ "Protocol": "TCP" });
```

The format for deleting multiple entries:
```
db.packets.deleteMany({ "field": "value" });
```

For example, this will delete all entries that match the filter:
```
db.packets.deleteMany({ "Protocol": "TCP" });
```

Or, to delete all the entries in the `packets` collection:
```
db.packets.deleteMany({});
```

# The Coding

Stuff about querying data from Mongo using Rust

Stuff on computing the key metrics

Stuff on saving key metrics