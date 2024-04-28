Used Let's Get Rusty's video series found here: [www.youtube.com](https://www.youtube.com/playlist?list=PLai5B987bZ9CoVR-QEIN9foz4QCJ0H2Y8)

This page serves as a deeper reference for Rust programming. Understanding these topics is essential for creating a software product in Rust.

# Understanding Ownership in Rust
Rust's unique ownership model has granular control over memory, it is error free, there is a faster runtime, and there is an overall smaller program size. The tradeoff is that there is a slower write time, and a bigger learning curve.

## Stack
* Fixed size
* Cannot grow or shrink during runtime
* Stores stack frames for every function
* Size of a stack frame is calculated at compile time
* Variables inside of a stack frame live only as along as the stack frame lives

## Heap
* Less organized, can grow or shrink during runtime
* Data stored on the heap can be dynamic in size, and we control lifetimes
* A pointer will be stored on the stack that points to the heap

>💡 Pushing to the stack is faster than allocating on the heap. Accessing data on the stack is faster than accessing data on the heap.

## Ownership Rules
1. Each value in Rust has a variable that is called its owner
2. There can only be one owner at a time
3. When the owner goes out of scope, the value will be dropped

>💡 When we pass a variable into a function, the function will take ownership of that variable. Returning a value from a function into a variable yeilds ownership to that variable. References can be used to avoid this confusion.

## Borrowing/Reference Rules
1. At any given time, you can have either one mutable reference, or any number of immutable references.
2. References must always be valid.

>💡 Rust defaults to moving a value, this is why the `clone()` function can be useful.

# Structs in Rust
Enums and Structs are the building blocks of creating new types in Rust.

Defined as:
```
struct User {
username: String,
active: bool,
}
```
>💡 We could set username to a borrowed type, such as `&str`, but this involves using lifetimes because we would not own the data. 

Can be referenced using dot notation:
```
let name = user1.username;
```

And edited as follows:
```
user1.username = String::from("newname");
```
>💡 Entire struct must be mutable. In this case, the definition of `user1`

Can be constructed with functions:
```
fn build_user(email: String) -> User {
    User {
        email,
        active: true
    }
}
```
>💡 `email` can be defined as above because the field has the same name as the function parameter

We can also auto-fill from another instance of a struct by the following:
```
let user2 = User {
    User {
        email,
        ..user1
    }
}
```

## Tuple Structs
A tuple struct is a struct without named fields. They are defined as follows:
```
struct Color(i32, i32, i32);
```
>💡 Useful when you want your tuple to have a name but be a different type than other tuples.

## Methods
For a struct, Rectangle, defined as:
```
struct Rectangle {
    width: u32,
    height: u32
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height //Implicit return
    }
}
```
>💡 The first argument in a method is always `&self`. We could take a mutable reference or outright take ownership, but generally &self will be used.

To call:
```
rect.area()
```

## Associated Functions
Associated functions are not tied to an instance of our struct, unlike methods.

```
impl Rectangle {
    fn square(size: u32) -> Rectangle {
        Rectangle {
            width: size,
            height: size
        }
    }
}
```
>💡 Differentiated by the fact that `self` is not passed into the `square()` function.

# Enums and Pattern Matching
Enums allow us to enumerate a list of variants. A good use case example for this is anything with a finite number of variants, such as an IP address. 

To define:
```
enum IpAddrKind {
    V4,
    V6,
}
```

But to capture the actual IP address, we would want to create a struct:
```
struct IpAddr {
    kind: IpAddrKind
    address: String,
}
```
Can store data inside the enum variant as follows:

```
enum IpAddrKind {
    V4(String),
    V6(String),
}
```
>💡 We can pass different data types to the variants. For example we could define an IPv4 address as `V4(u8, u8, u8, u8),` while `V6` still takes `String`. 

Storing data in an enum can be more efficient than creating a differnet struct for each type. Enums allow us to store all these different types under one collection.

## Option Enum
In Rust, there are no NULL values. The Option enum looks like this:
```
enum Option<T> {
    Some(T),
    None,
}
```
>💡 Where `T` is a generic type. If the result is `None`, you would have to annotate the type in the variable definition.

Sidenote: We can use the `unwrap_or()` method to handle a potentially empty variable.
```
let sum = x + y.unwrap_or(0);
```
>💡 Where `y` is defined as `let y: Option<i8> = None;

## Combining with match
Can be used to match on variants of the enum. One good example of this is to match a variable to the Option enum:
```
match x {
    None => None,
    Some(i) => Some(i + 1),
    _ => (),
}
```
>💡 Where `_` is a catch-all match

## if let
Given a variable (`some_value`) set to `Some(3)`, match is not the best syntactical choice. Instead, we can use `if let` to see if the value of the variable matches what we are expecting:
```
if let Some(3) = some_value {
    println!("three);
}
```
>💡 Basically, we are asking if `some_value` is equal to `Some(3)`. This is adventageous because we do not have to write out every possible pattern in a `match` statement.

# Module Structure (Managing Growing Projects)
We can use packages, crates, and modules to organize our code. This allows us to store our code in multiple files, so that not all of our code needs to be publicly visible.

For example, we would not want to expose our entire authentication logic. We would only want to expose a module for the user to log in. 

`cargo new` creates a new package. A package stores crates:
* Binary crate - Code that can be executed
* Libarary crate - Code that can be used by other programs

Crates contain modules. Modules allow you to organize your program to control privacy rules. 

Rust also has workspaces that should be used for very large projects so that we can store inter-related projects inside the workspace (see below). 

We can define crates in our `cargo.toml` file. Each package always has one binary crate, assuming that the `src` directory has a `main.rs`. If these conditions are present, a binary crate is automatically created with the same name as the package. It is the root module of your crate.

For any `.rs` files that are defined in the same `src` directory, a library crate is automatically created for that file. 

## Rules
1. A package must have at least one crate
2. A package can have either 0 or 1 library crates
3. A package can have any number of binary crates

To define multiple binary crates, a folder, `bin`, must be created under `src`. Each file in the `bin` directory represents a binary crate.

## Modules
To create a library crate with `cargo` in CLI, type `cargo new --lib (name)`

Modules are specified using the `mod` keyword. Modules can be nested:
```
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
        fn seat_at_table() {}
}
    mod serving {
        fn take_order {}
        //...
}
```

And the structure would look as follows:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/0bce771c-4c80-4439-b2ec-b4521c6cdb7b)

To reference an item in your module tree, you need to specify a path:
```
//Absolute path
crate::front_of_house::hosting::add_to_waitlist();

//Relative path (starts from current module)
front_of_house::hosting::add_to_waitlist();
```

## Privacy Rules
By default, a child module and everything inside of it is private from the persepctive of the parent module, while child modules are able to view anything defined in their parent modules.

We only should expose the functions we need to. A module or function can be made public using the `pub` keyword.

```
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
}
```

To access the parent module, we can use the `super` keyword. 

```
fn serve_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        super::serve_order(); //Allows us to access the parent module, 
                              //which is crate in this case
    }
}
```

We can also make a struct public with the `pub` keyword. This can also be applied to any functions defined in an `impl` block. 
>💡 Note that the `impl` block itself does not need to be made public, just the function defined within.

Fields in structs also need to be made public if they are being accessed by the parent. 
>💡 Unless all fields are public, a new instance of the struct cannot be created outside of the child module. 

We can also make enums public. By default, if an enum is marked public, its variants are also made public. 

## Use
`use` allows you to bring a path into scope. This way, we do not need to specify the path. 

The idomatic way to bring functions into scope is to bring the function's parent into scope. 

If you are bringing struct's, enums, or other items into scope, it is idomatic to specify the full path with `use`. 
>💡 The exception to this is if two items have conflicting names. A workaround to this is to use the `as` keyword to rename the item. (e.g. `use` crate::module `as` mod) 

To allow external code to access a function that is being brought into scope via `use`, we prefix the line with the `pub` keyword.
>💡 

## The Glob Operator
Allows us to bring in all of the items in a module into scope: 
```
use std::io::*;
```

## Modules in Separate Files
For large modules, it makes sense to give them their own library crate. To call that module into scope in another program (assuming the library crate is under the same `src/` directory, can call it with the `mod` keyword:
```
mod front_of_house; //Gets the module from ~/front_of_house.rs. This is a declaration.
```

To further extract submodules into their own files, you need to start with a subdirectory in the `src/` folder. For example, if `front_of_house.rs` is defined under `src/`, you can create a directory called `front_of_house` and store more modules in there. The structure would look like this:

![image](https://github.com/JoeyTaubert/Capstone/assets/71150744/522d908f-1197-4d1b-a1ca-241a5a0739b5)
>💡 The directory must have the same name as the parent module

# Common Collections in Rust
Collections allow you to store multiple values. Collections are stored on the heap, unlike arrays and tuples. 
>💡 This means that collections can grow or shrink as needed

## Vectors
To define:
```
let v: Vec<i32> = Vec::new();
```
>💡 Vectors can hold any types of values. In this case, we needed to define the type since Rust cannot infer it (we defined it as empty, if we had defined it with values Rust could have inferred the type).

To add to a vector, use the `push()` function:
```
v.psuh(1); //Pushes 1 to the vector
```

The `vec!` macro can be used to create a vector and give it values at the same time:
```
let v2 = vec![1, 2, 3]; 
```
>💡 Vectors will be dropped when they go out of scope

To reference the third position of the vector:
```
let third = &v2[2];
```
>💡 Trying to access an index that does not exist, we will get an "index out of bound" runtime error. Doing this with an array will cause a compile time error.

To handle gracefully using the `get()` method: 
```
match v2.get(2) {
    Some(third) => println!("{}", third),
    None() => println!("No third element"),
}
```

We can iterate over the vector using a `for` loop:
```
for i in &v {
    println!("{}", i);
}
```
>💡 Could also take a mutable reference and modify each value

Storing enums in a vector:
```
enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
}

let row = vec![
    Int(i32),
    Float(f64),
    Text(String),
];
```

To use this, we need to use a `match` statement to figure out which variant of the enum we have:
```
match &row[1] {
    SpreadsheetCell::Int(i) => println!("{}", i),
    _ => println!("Not a integer!")
};
```

## Strings
>💡 Unicode is a universal character set that represents characters from all of the well-known languages. Unicode is backwards compatible with ASCII. UTF-8 is a variable-width encoding for unicode. It is variable in nature because each character can be represented as 1-4 bytes.

Strings are stored as a collection of UTF-8 encoded bytes. To create a new string:
```
let s1 = String::new(); //String type

let s2 = "initial contents"; //&str type

let s3 = s2.to_string(); //Convert &str to String

let s4 = String::from("initial contents"); //Creates String type with contents that are technically &str
```

Append to a string with the `push_str()` method:
```
s.push_str("bar"); //Takes a string slice as we do not want to take ownership of the string we are passing in
```

Append a character:
```
s.push("!"); //Takes one character
```

Append using `+` operator:
```
let s3: String = s1 + &s2;
```

`format!` macro does not take ownership of the variables when printing:
```
let s3 = format!("{}{}", s1, s2);
```

String cannot be indexed by an integer. This is primarily because, in UTF-8, characters can be 1-4 bytes long. 

### Representation Methods
* Bytes - A collection of bytes
* Scalar Values - Can represent full characters or parts of characters
* Grapheme Clusters - Represents each full character
 
### Iterating

The `.bytes()` method returns a collection of bytes. 

The `.chars()` method returns the list of scalar values

The ability to iterate over grapheme clusters requires the `unicode-segmentation` crate. 
```
use unicode_segmentation::UnicodeSegmentation;
```

Then, call the `graphemes()` method:
```
for g in "Namaste".graphemes(true) {
    println!("{}", g);
}
```

## HashMaps
Allows you to store key-value pairs. Uses a hashing function to determine how to place the keys & values into memory.

To use:
```
use std::collections::HashMap;
```

### Example
Given a blue and yellow team, track their score:
```
let blue = String::from("Blue");
let yellow = String::from("Yellow");

let mut scores = HashMap::new();

scores.insert(blue, 10);
scores.insert(yellow, 50); //More on insert() below
```
>💡 The HashMap takes ownership of `blue` and `yellow`. We could pass a reference to these variables, which would involve lifetimes.

You can also get values with the `.get()` method:
```
let team_name = String::from("Blue");
let score = scores.get(&team_name); //Reference to a key
```
>💡 Returns `Option<&i32>` because it is not certain that the requested key will be present

To iterate over the HashMap:
```
for (key, value) in &scores {
    println!("{}: {}", key, value);
}
```

Adding entries can be done with `.insert()` and `.entry()`. 
```
scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Blue"), 20); //Overwrites
```
```
scores.entry(String::from("Yellow")).or_insert(30); //Creates "Yellow" because that key does not yet exist
scores.entry(String::from("Yellow")).or_insert(40); //Does nothing if "Yellow" exists
```
>💡 Utilizes an entry enum that represents the value for a given key. We can call methods on that enum (`or_insert()`).

### Word Counter Example
Given a string, store the amount of times the word (key) was used (value) in a HashMap.

```
let mut map = HashMap::new();

for word in text.split_whitespace() {
    let count = map.entry(word).or_insert(0);
    *count += 1;
}

println!("{:?}", map)
```

# Error Handling
`panic!()` - Macro that will immediately exit the program and print an error message.
```
panic!("Crash and burn.")
```
>💡 `RUST_BACKTRACE=1` env variable can be useful if a function is called in multiple places, we can determine where the function was called from. 

## The Result Enum
Used to handle errors gracefully. Defined as:
```
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```
>💡 `Ok(T)` represents the success case where `T` holds some generic data. `Err(E)` represents the error case where `E` holds the error information.

## match Statement
In error handling, widely useful to match for `Ok(T)` and `Err(E)` variants. For example:
```
let f = File::open("hello.txt");

let f = match f {
    Ok(file) => file,
    Err(error) => panic!("Problem opening the file {:?}", error),
};
```

## Handling Errors Gracefully
To match on specific error types, we need to use the following crate:
```
use std::io::ErrorKind;
```

To match on specific errors:
```
let f = match f {
    Ok(file) => file,
    Err(error) => match error.kind() {
        ErrorKind::NotFound => match File::create("hello.txt") { //If the error is of "NotFound", attempt to create the file
            Ok(fc) => fc,
            Err(e) => panic!("Problem creating the file {:?}", e), //If creating the file failed, panic!
        }
    }
};
```

To match on other errors:
```
Err(error) => match error.kind() {
        ErrorKind::NotFound => match File::create("hello.txt") { //If the error is of "NotFound", attempt to create the file
            Ok(fc) => fc,
            Err(e) => panic!("Problem creating the file {:?}", e), //If creating the file failed, panic!
        }
        other_error => { //Passes the other errors to other_error
            panic!("Problem opening the file: {:?}", other_error)
        }
    }
```

So together we have:
```
let f = match f {
    Ok(file) => file,
    Err(error) => match error.kind() {
        ErrorKind::NotFound => match File::create("hello.txt") { //If the error is of "NotFound", attempt to create the file
            Ok(fc) => fc,
            Err(e) => panic!("Problem creating the file {:?}", e), //If creating the file failed, panic!
        }
        other_error => { //Passes the other errors to other_error
            panic!("Problem opening the file: {:?}", other_error)
        }
    }
};
```

## Using Closures
The equivalent code using closures looks like: (more on this later)
```
let f = File::open("hello.txt").unwrap_or_else(|error| {
    if error.kind() == ErrorKind::NotFound {
        File::create("hello.txt").unwrap_or_else(|error| {
            panic!("Problem creating the file: {:?}", error);
        })
    } else {
        panic!("Problem opening the file: {:?}", error);
    }
});
```

## Useful Functions on Result Enum
`.unwrap()` - Performs same function as matching on Ok(T) and Err(E). Will panic if Err.

`.expect()` - Allows us to specify the error message that gets passed to panic!().

## Error Propagation
Usually, it is best to return errors to the caller function, rather than handle panics directly in the running function. This gives more control to the caller to decide what to do with that error. 
```
let f = File::open("hello.txt");

let mut f = match f {
    Ok(file) => file,
    Err(e) => return Err(e),
};
```

### The ? Operator
`?` can be used in place of the above match statement. 
```
let f = File::open("hello.txt")?;
```

Another example is when using methods that return Result types:
```
match f.read_to_string(&mut s) {
    Ok(_) => Ok(s),
    Err(e) => Err(e),
}
```
Can be shortened to:
```
f.read_to_string(&mut s)?;
Ok(s)
```
>💡 Need to declare f as mutable

You can only use it on functions that return `Result` or `Option`. To use ? in main, set it to return Result or Option.

## Use Cases
In general, use the Result enum with error propagation.

Only use `panic!()` in exceptional circumstances. Circumstances where recovering from the error is not possible, and the program cannot continue because it is in a bad state.

`.unwrap()` and `.expect()` can be used in prototyping and example code. Also useful for test code. Finally, they can be used where a function call will ALWAYS succeed.

## Creating Custom Types for Validation
Can create a custom type that handles data validation. This can be useful instead of implementing checks throughout the code, you can organize it into one location.

```
pub struct Guess {
    value: i32,
}
``` 
```
impl Guess {
    pub fn new(value: i32) -> Guess {
        if value < 1 || value > 100 {
            panic!("Guess value not valid, got {}", value);
        }

        Guess { value }
    }

    pub fn value(&self) -> i32 {
        self.value
    }
}
```
