Development details on the packet capture program. 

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



