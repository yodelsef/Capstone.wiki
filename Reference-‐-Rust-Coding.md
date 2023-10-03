This is my reference page for coding in Rust. I used this [YouTube video](https://www.youtube.com/watch?v=ygL_xcavzQ4) by Derek Banas and the official [Rust book](https://doc.rust-lang.org/book/title-page.html).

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
Can go to [crate.io](https://crate.io) to find the correct version number to list in TOML file.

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

# Built-In Functions/Macros
## println
Prints text to the screen. Here is an example:
```
println!("What is your name?");
```
To insert varaiables:
```
println!("Hello {}! {}", name.trim_end(), greeting);
```
>💡The `{}` denotes where a variable will be added. They are then specified as parameters with commas. You could instead specify the variable inside the brackets, but I will be following the above syntax. (Ex. {name.trim_end()})
>💡`trim_end` will remove any whitespace to the right, as Rust tends to create new blank lines.



#  Defining Functions
Every functiom starts with `fn` and uses the `()` and `{}`.  An `!` denotes a macro.

## Main
The `main` function is defined as follows:
```
fn main() {
    println!("Hello, world!");
}
```




# Recieving User Input
Can gather user input using `read_line` as follows:
```
io::stdin().read_line(&mut name)
    .expect("Didn't recieve input");
```
>💡`read_line` function recieves name, and the `&` symbol defines that it is a reference to the variable. This means that `read_line` can write to the varaiable. This should be used when working with mutable varaibles.
>💡`read_line` returns something called "Result". This is an `enum` type, and can either return `Ok` or `Error`. 


