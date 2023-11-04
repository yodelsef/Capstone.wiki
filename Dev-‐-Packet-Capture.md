Development details on the packet capture program. 

# The Logic
At a high level, this is what the packet capture will do:
1. Recieve desired network interface from the user
2. Start a capture on that network interface
3. Parse captures for essential information
4. Pass all essential information into a custom data type
5. Store this data so it can be analyzed

# libpcap
I had a couple of options for how I would take a packet capture. 

The first was to use the `process` crate to utilize the `tshark` command. However, I found this to be unnecessarily complicated. 

I decided to use the [pcap](https://crates.io/crates/pcap) crate, which includes the Rust bindings for `libpcap`. It seems more straight-forward for my use case. 

## Setup
1. Install libpcap on the system:
```
sudo apt install libpcap-dev
```
2. Add the `Cargo.toml` entry under `[dependencies]`
```
pcap = "1.1.0"
```
>💡 Where `1.1.0` is the latest version at the time I am making this.

3. Import the crate in the Rust file
```
use pcap::{Device, Capture};
```



![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/4e9fdf94-0589-43ec-8297-668864490c46)


