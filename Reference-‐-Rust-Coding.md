This is my reference page for coding in Rust. 

# Using (Importing) Crates (Libraries)

To import all public items under a specific library
```
use std::io::*;
use rand::Rng;
use std::io::{Write, BufReader, BufRead, ErrorKind};
use std::fs::File;
use std::cmp::Ordering;
```

## Unresolved import error
In the TOML file, define the library under `[dependencies]`, then save.
```
[dependencies]
rand = "0.8.5"
```

## crates.io
Can go to (crate.io)[https://crate.io] to find the correct version number to list in TOML file.

# Data Types
enum - A type that has a fixed number of possible values



# Variables
By default, all varaiables in Rust are immutable (they cannot be changed). You can get around this by defining a mutable variable as follows:
```
let mut name = String::new();
```
>💡It is much easier to tell when a variable is changing when using immutable variables. This aids in debugging.

Defining a mutable variable:
```
let greeting = "Nice to meet you";
```



#  Defining Main
The `main` function is defined as follows:
```
fn main() {
    println!("Hello, world!");
}
```
>💡Every functiom starts with `fn` and uses the `()` and `{}`. An `!` denotes a macro.



# Recieving User Input
Can gather user input using `read_line` as follows:
```
io::stdin().read_line(&mut name)
    .expect("Didn't recieve input");
```
>💡`read_line` function recieves name, and the `&` symbol defines that it is a reference to the variable. This means that `read_line` can write to the varaiable. This should be used when working with mutable varaibles.
>💡`read_line` returns something called "Result". This is an `enum` type, and can either return `Ok` or `Error`. 


