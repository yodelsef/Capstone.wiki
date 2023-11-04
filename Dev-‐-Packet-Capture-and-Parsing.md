Development details on the packet capture program. 
> The main code for this file can be found here: [main.rs](https://github.com/JoeyTaubert/Capstone/blob/main/rust-testing2/src/main.rs)

# The Logic
At a high level, this is what the packet capture will do:
1. Recieve desired network interface from the user
2. Start a capture on that network interface
3. Parse captures for essential information
4. Pass all essential information into a custom data type
5. Store this data for further analysis

# The Capture
I had a few options for how I would take a packet capture. 

The first was to use the `process` crate to utilize the `tshark` command. However, I found this to be unnecessarily complicated, and scraped this iteration. 

The second is to use the [(pcap)](https://crates.io/crates/pcap) crate, which includes the Rust bindings for `libpcap`. I gave this a try, but I quickly found that parsing would be a chore. 

That is why I chose to use the [pnet](https://crates.io/crates/pnet) crate. This crate has some functions that will making parsing the packets much easier. While libpnet is used more frequently for other tasks (e.g. creating a custom transport protocol), it will work well for me.

## Setup
1. Add the `Cargo.toml` entry under `[dependencies]`
```
pnet = "1.1.0"
```
>💡 Where `1.1.0` is the latest version at the time I am making this.

3. Import the crate in the Rust file
```
use pnet;
```
>💡 This is just an example, and I did not actually import the entire `pnet` crate

## Troubleshooting
The first major issue I ran into is that starting a packet capture requires elevated privileges. I first tried to use `sudo cargo build`, but I learned that `cargo` is not accessible by the root user. I could have tried to install cargo with the root user, but I took a different approach. 

I learned that there are two permissions:
* cap_net_raw
* cap_net_admin

You can manually give a file these permissions with this command:
```
sudo setcap 'cap_net_raw,cap_net_admin=eip' (path_to_compiled_binary)
```

So, I created a simple script that compiles the code, gives the binary necessary permissions, and runs the binary. The file can be found here: [run.bash](https://github.com/JoeyTaubert/Capstone/blob/main/rust-testing2/run.bash).


Another major issue I ran into was while trying to parse my capture for IP addresses. I needed to account for the possibility of an IPv4 header, or an IPv6 header. Normally, this would be no big deal. However, I only had one `source_ip` variable to write to. I gave it a data type of `IpAddr`, which is part of the `std` crate. This type can hold both IPv4 and IPv6 based data. 

By default, when I use the `pnet` provided function to grab the IPv4 address, it is stored in a `pnet` type called `Ipv4Addr`. To convert this to the `IpAddr` type, I use a little magic:
```
IpAddr::V4(Ipv4Addr::from(header.get_source()))
```

From the inside out, this code:
1. Grabs the IP address out of the header
2. Stores it into an `Ipv4Addr` type (because the `get_source()` function is exclusive to `Ipv4Addr`)
3. Constructs an `IpAddr` type from the `Ipv4Addr` type

While this deals with the variation of IPv4 vs. IPv6, I also need to deal with the options for the next layer protocol. While this is usually a layer 4 protocol such as TCP, UDP, QUIC, etc, it can also be other protocols like ICMP. See the below error in my output:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/4e9fdf94-0589-43ec-8297-668864490c46)


