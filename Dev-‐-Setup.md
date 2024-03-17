There were a few main components I needed to setup to begin development:
1. Ubuntu Server
2. Git Repo
3. Rust Compiler + VSCode IDE
4. Wireshark/Tshark (not actually needed anymore)
5. MongoDB

# Ubuntu Server
I decided to use a Ubuntu server for this project because it is a very popular flavor of Linux that I have some experience with. It is also widely recognized as a good server operating system. Sites like Wikipedia and Quora run on Ubuntu systems.

I decided to set up a virtual machine to begin with. I am planning to prototype using an older spare laptop, but it is not ready for use just yet.

I downloaded an .iso for Ubuntu 22.04, and used it to create the virtual machine. This was a default install, besides opting out of sending system reports.

# Git Clone my Repo
> This was taken from my tech journal repo
1. Install Git on your box
```
# apt update
# apt install git -y
```
2. Create an RSA keypair
```
$ ssh-keygen
```
3. Copy the /home/user/.ssh/id_rsa.pub text
4. Go to GitHub repository settings
5. Click "Add deploy key" 
6. Copy in the key 
7. Check on "Allow write permissions" and then OK
8. Click on the "Code" section
9. Click on the green "<> Code" dropdown
10. Copy the "SSH" tab
11. On the linux device, run <code>git clone git@github.com...</code>

## Pushing Files
1. First time, run:
```
$ git config --global user.name "(username)"
``` 
```
$ git config --global user.email "(email)"
```
2. Use <code>git add (file/directory)</code>. Optionally, can use <code>git add .</code> to add all files.
3. Run a <code>git commit -m "Message"</code>
4. Finally, run <code>git push</code>

# Required Package
A C linker is required for Rust to run. To install it:
```
sudo apt install build-essential
```

# Rust + VSCode
I opened up Firefox to search for and install [VSCode](https://code.visualstudio.com/download) and [Rust](https://www.rust-lang.org/tools/install). 

The first command I run is:
```
$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
>💡 Type `1` for default install

Instead of restarting my shell, I just add the environment variable:
```
source "$HOME/.cargo/env"
```

Create the project:
```
$ cargo new rust-testing --vcs none
```
> 💡 This creates the binary project. There is a `Cargo.toml` file, which has information on dependecies for the project. There is also a `src` folder. This folder contains a file called `main.rs`. It already contains a hello world function. I also did not want cargo to make a new GitHub repo, so I used the `--vsc none` option.

Compile the code:
```
$ cargo run
```
> 💡 A new folder is created alongside src called `target`. This contains a new directory structure, aka a "crate." Another option is to use `cargo build`, which compiles the code and outputs an executable file, but does not immediately run it.

To clean up the target directory, run:
```
cargo clean
```
> 💡 Cargo is a very powerful package manager for Rust, and will come into use in my project.

## VSCode
To get VSCode running properly for my project, I only need to do two things:
1. Install the `rust-analyzer` extension
2. Open my project folder

To install the `rust-analyzer` extension, I simply go to the "Extensions" tab and search for it. Then I click "install."

To point VSCode to my project, I click `File > Open Folder`. I navigate to the folder that holds `Cargo.toml` and the `src` directory. 

Finally, I sync up my GitHub repo:
1. (In the project parent folder) `git add .`
2. `git commit -m "Add rust_testing`
3. `git push`

# Wireshark/Tshark
I first install Wireshark by heading to the Ubuntu Software app and searching for Wireshark. I can directly install it from here.

To install `tshark`, I run:
```
sudo apt install tshark -y
```
>💡 This may be optional, but after installing I had to run `sudo dpkg-reconfigure wireshark-common` and select the "Yes" option.

Then, I need to add my user to the wireshark group:
```
sudo usermod -aG wireshark joey
```
>💡 This requires a re-log to take effect.

# MongoDB
I had been planning to use flat files, but MongoDB is a more stable method of storing my data. 

To install and set up MongoDB, I follow their official documentation here: [mongodb.com](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)

1. Install `gnupg` and `curl`, I already had these installed:
```
sudo apt-get install gnupg curl
```
2. Import the MongoDB public GPG key:
```
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
```
3. Create the list file, `/etc/apt/sources.list.d/mongodb-org-7.0.list`, for MongoDB
```
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
```
4. Reload local package database
```
sudo apt-get update
```
5. Install MongoDB
```
sudo apt-get install -y mongodb-org
```
>💡 Creates `/var/lib/mongodb` and `/var/log/mongodb` directories. Also creates `mongodb` user.

The configuration file for MongoDB can be found at `/etc/mongod.conf`

Run MongoDB:
```
sudo systemctl start mongod
```

Open up MongoDB:
```
mongosh
```

Create a new database:
```
use captures
```

Create the main table that we will be storing the data in:
```
db.createCollection("packets")
```
>💡 Instead of creating many tables for each day/month, I can just utilize indexing to mark the start of each day.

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

Querying data looks like this:
```
db.packets.find({ protocol: "TCP" })
```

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