There were a few main components I needed to setup to begin development:
1. Ubuntu Server
2. Git Repo
3. Rust Compiler + VSCode IDE

# Ubuntu Server
I decided to use a Ubuntu server for this project because it is a very popular flavor of Linux that I have some experience with. It is also widely recognized as a good server operating system. Sites like Wikipedia and Quora run on Ubuntu systems.

I decided to set up a virtual machine to begin with. I am planning to prototype using an older spare laptop, but it is not ready for use just yet.

I downloaded an .iso for Ubuntu 22.04, and used it to create the virtual machine. This was a default install, besides opting out of sending system reports.

# Git Clone
> This was taken from my tech journal repo
1. Install Git on your box
```
apt get update
apt install git -y
```
2. Create an RSA keypair
```
ssh-keygen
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
git config --global user.name "(username)"
``` 
```
git config --global user.email "(email)"
```
2. Use <code>git add (file/directory)</code>. Optionally, can use <code>git add .</code> to add all files.
3. Run a <code>git commit -m "Message"</code>
4. Finally, run <code>git push</code>

# VSCode/Rust
I opened up Firefox to search for and install 