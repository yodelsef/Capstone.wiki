This is my reference page for coding in Rust. I used this [YouTube video](https://www.youtube.com/watch?v=ygL_xcavzQ4) by Derek Banas and the official [Rust book](https://doc.rust-lang.org/book/title-page.html). Also used videos by Code to the Moon on YouTube.

Stopped at 1:58:10 on the video.



# Crate Libraries
* Crates - Modules that produce a library or executable
* Modules - Organize and handle privacy
* Packages - Build, test, and share crates
* Paths - A way of naming an item such as a struct, function[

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

## Splitting Code into Multiple Files
1. Create a new folder in `src`
2. Create a new rust file in the folder
>💡 Packages can contain 0 or 1 library crates, can create as many binary crates. Would need to create a bin folder.
3. To define a module:
```
mod pizza_order{
    pub strcut Pizza{
        pub dough: String,
        pub cheese: String,
        pub topping: String,
    }
    impl Pizza {
        pub fn lunch(topping: &str) -> Pizza{
            Pizza {
                dough: String:from("regular dough"),
                cheese: String:from("mozzarella"),
                dough: String:from(topping),
            }
        } 
    }
    pub mod help_customer{
        fn seat_at_table(){
            println!("Customer seated at table");
        }
        pub fn take_order(){
            seat_at_table();
            let cust_pizza: super::Pizza =
                super::Pizza::lunch("veggies");
            serve_customer(cust_pizza);
        }
        fn serve_customer(cust_pizza: super::Pizza){
            println!("The customer is served a regular pizza with {}", cust_pizza.topping);
        }
    }
}
# Need to provide a public function that allows other files to use the above functions
pub fn order_food(){ 
    crate::restauraunt::pizza_order::help_customer::take_order(); # crate (if both in src directory)::directory::module::submodule::function();
}
```
>💡 We define public code with `pub`. All code is private by default

To use the above code in another file like main.rs:
```
mod restauraunt; #this is the directory that was created

use crate::restauraunt::order_food; #this references the specific function that is needed
```
>💡 Both of these lines are needed.


# Data Types
Rust is statically typed, which means all types MUST be defined. Rust will attempt to insert the data type declaration for you. For example, if you are defining a variable and start typing double quotes, it will automatically insert the code needed to specify the data type. 

## Enum
`enum` - A custom type that can be defined. Sometimes this is also used by functions to return values.
### Defining
```
enum Days {
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday,
    Sunday
}
```
### impl
`impl` can be used to create methods for your custom data types. For example:
```
impl Day {
    fn is_weekend(&self) -> bool {
        match self {
            Day::Saturday | Day::Sunday => true,
            _ => false
        }
    }
}
```
>💡 `&self` allows the method to read the type, which is required. 
<br>💡 `->` specifies the return type (boolean in this case)
<br>💡 The match loop reads like 'check the value of self, if it is "Saturday" of the type "Day" or "Sunday" of the type "Day" then return true, if anything else, return false'

### Utilizing
Method 1: 
```
let today:Day = Day::Monday;
match today {
    Day::Monday => println!("Example text"),
    Day::Tuesday => println!("Example text"),
    Day::Wednesday => println!("Example text"),
    Day::Thursday => println!("Example text"),
    Day::Friday => println!("Example text"),
    Day::Saturday => println!("Example text"),
    Day::Sunday => println!("Example text")
}
```
Method 2:
```
let today:Day = Day::Monday;
println!("Is today the weekend : {}", today.is_weekend());
```
>💡 Output: Is today the weekend : false


### Result
Result is a common enum type for error handling in Rust. Result has 2 variants: `Ok` and `Err`. Result is defined as follows:
```
enum Result<T, E> {
    Ok(T),
    Err(E), }
```
>💡 Where `T` represents the data type of the value returned and `E` represents the type of error.


## Integers (Unsigned)
`Unsigned integers` - Integers that can be zero or positive. Defined as "u" followed by a number of bits such as 8, 16, 32, 64, 128 or just "size", which takes the bit number of your operating system (likely 64). 

## Integers (Signed)
`Signed integers` - Integers that can be negative, zero, or positive. Defined as "i" followed by a number of bits such as 8, 16, 32, 64, 128, or just "size", which takes the bit number of your operating system (likely 64). 

## Floats
`Float` - Used for decimal values. Defined as a "f" followed by a number of bits such as 8, 16, 32, 64, 128, or just "size" which takes the bit number of your operating system (likely 64). 
    * A 32 bit float will have 6 digits of percision, while a 64 bit float will have 14 digits of percision.

## String
`String` - Defined by double quotes. There are two types of strings:
* `String` - is a vector of bytes that can be changed
* `&str` - a pointer to the string that simply will reference the `String`
### Defining
A string of random characters (create and assign in the same line):
```
let st3 = String::from("x r t b h k k a m c");
```
### Getting Slices
```
let st6 = &st5[0..6];
```
### Combining Strings
Can utilize the `+` operator to combine strings. For example:
```
let st8 = st6 + &st7;
```
>💡 In this case, st6 will not exist after this line. This is because it is now part of st8. Because we only referenced st7, it still exists.

## Character
* Character - Defined with single quotes. 

## Boolean
* Boolean - Defined as `true` or `false`. 
>💡 To get the maximum value of a signed or unsigned integer, follow this syntax: `=i32::MAX`. Can be used in a range like `65..=i32::MAX`

## Array
See [Array](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Coding#arrays)

## Vector
See [Vector](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Coding#vector-1)

## Tuple
See [Tuple](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Coding#tuple-1)

## LinkedList
See [LinkedList](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Coding#linkedlist-1)

## Collection Types
### Hashmap
Stores key-value pairs. This type is great for fast lookup. It also is dynamically sized, and abides by Rust ownership principles. Using references to this data is ideal. 

To use:
`use std::collections::HashMap;`

To define and insert key-value pairs:
```
let mut heroes = HashMap::new();
heroes.insert("Superman", "Clark Kent");
heroes.insert("Batman", "Bruce Wayne"); 
heroes.insert("The Flash", "Barry Allen");
```

To iterate over:
```
for(k, v) in heroes.iter(){
    println!("{} = {}", k, v)
}
```

To get length:
```
heroes.len();
```

Check for a key in a specific HashMap:
```
if heroes.contains_key(&"Batman"){
    let the_batman = heroes.get(&"Batman");
    match the_batman {
        Some(x) => println!("Batman is a hero"),
        None => println!("Batman is not a hero"),
    }
}
```

## struct
A custom data type that can store mutliple different types of data. 

To define:
```
struct Customer{
    name: String,
    address: String,
    balance: f32,
}
```

To add a value:
```
let mut sam = Customer{
    name: String::from("Sam Smith"),
    address: String::from("555 Main St"),
    balance: 234.50
};
```

To change a value (must be defined mutable above):
```
bob.address = String::from("333 Main St")
```

Can accept multiple data types using generics:
```
struct Rectangle<T, U> {
    length: T,
    height: U,
}
let rec = Rectangle {
    length: 4
    height: 10.5
};
```

## Traits
Can tie struct properties to functions using traits. Functions within a trait can be used by any struct that uses the correct trait.

To define:
```
trait Shape { 
    fn new(length: f32, width: f32) -> Self: # This is called a constructor
    fn area(&self) -> f32;
}
```
>💡 Defines the things that anyone who utilizes "Shape" must do

To utilize with a struct (using implement):
```
struct Rectangle {length f32, width: f32};
struct Circle {length: f32, width: f32};

impl Shape for Rectangle{
    fn new(length: f32, width: f32) -> Rectangle {
         return Rectangle{length, width};
    }
    fn area(&self) -> f32 {
         return self.length * self.width;
    }
}

impl Shape for Circle{
    fn new(length: f32, width: f32) -> Circle{
         return Circle{length, width};
    }
    fn area(&self) -> f32 {
         return (self.length / 2.0).powf(2.0) * PI; # PI is defined as a constant at the top of program "const PI: f32 = 3.141592"
    }
}

let rec: Rectangle = Shape::new(10.0, 10.0);
let cir: Circle = Shape::new(10.0, 10.0)
println!("Rec Area : {}", rec.area());
println!("Cir Area : {}", cir.area());
```




# Variables
Variables are defined with the `let` keyword
## Mutable 
By default, all varaiables in Rust are immutable (they cannot be changed). You can get around this by defining a mutable variable as follows:
```
let mut name = String::new();
```
>💡It is much easier to tell when a variable is changing when using immutable variables. This aids in debugging.

## Immutable
Defining a mutable variable:
```
let greeting = "Nice to meet you";
```

## Constants
Defined as follows:
```
const ONE_MIL = 1_000_000;
```
>💡 Constant variables are usually defined in all caps. Also, `_` can be used in place of commas, and they will not be displayed when printed.

Can define the data type as follows:
```
const ONE_MIL: u32 = 1_000_000;
const PI: f32 = 3.141592;
```

## Placeholders/Ignore Unused Variable
Can be defined starting with an `_`. 

## Generics
Mainly used when we want to create functions that can work wit multiple different types of data. Can be used with many data types like enums, traits, etc. 

### Defining
```
fn get_sum_gen<T>(x: T, y: T) -> T {
    return x + y;
}
```
>💡 This will not work alone. We must change the form of the generics before working with it. This would be an "add" trait for our generic. It specifies the functionality of the addition operator for different data types.
<br>💡 Also, this does not have to be "T", it can be most letters. It is just a stand-in generic type

To allow us to perform addition with our generics we must make a few addtions:
```
use std::ops::Add;

fn get_sum_gen<T:Add<Output = T>>(x: T, y: T) -> T {
    return x + y;
}

# Then print in main
```
>💡 More resources [here](https://doc.rust-lang.org/book/ch10-00-generics.html)


## Ownership/Memory Management
In Rust, memory is managed through a system of ownership with rules that are checked at compile time. To understand this, you must understand two parts of memory:
* Stack
    * Stores values in a 'last in, first out' format
    * Data on the stack must have a defined size
* Heap
    * When putting data on the heap, you request a certain amount of space
    * The OS will find space available, and return an address for that space (this is called a pointer)

What is especially important to note when it comes to ownership is that, when a variable is passed to a function, the ownership of the memory holding the variable is transferred to the function. 

Alongside these ownership rules, we also have a concept called borrowing. 


### Rules
1. Each value has a varaible that's called its owner
2. There is only one owner at a time
3. When the owner goes out of scope, the value disappears
>💡 Rust will free resources by default, which can potentially cause issues if the programmer is not aware of this. For example, if you copy something (pointer to the original) then delete the original, both the copied string and the original string will be deleted.

### Borrowing/Referencing
Referencing variables goes hand-in-hand with memory management. It is important to properly reference variables to preserve ownership, prevent modification, and prevent race conditions. Here are some rules:

`&` is used to create an immutable reference. This can be used on both mutable and immutable variables.
`&mut (variable)` is used to create a mutable reference. This can only be used on mutable variables. You can only create 1 mutable reference inside of a function.
>💡 Creating a reference is perfect when part of your code needs to access some data. You can use a reference that will not transfer ownership of the data, will not edit the original data, and it can be easily deallocated after use. 

### Smart Pointers
A pointer is an address to a location in memory. Used anytime we use `&` (reference operator) to reference a varaible in memory, rather than taking out of memory.

Strings and vectors are also smart pointers because they own the data and they have functions for manipulating that data. Smart pointers provide functionality beyond just referencing a point in memory. 

Smart pointers can also be used to track the ownership of data.

**Box<T>**

Use cases: 
* When we have a variable with a trait type that can't be computed at compile time
* Recursive data types. (Struct where one of the fields of that struct is the struct that it is enclosed in)

Stores data on the heap instead of the stack. Normally used when you have a large amount of data stored on the heap, and you need to pass pointers to it on the stack. 
```
let b_int1 = Box::new(10);
println!("b_int1 = {}", b_int1); #Prints "b_int = 10"
```
Example of creating a tree data structure:
```
struct TreeNode<T> {
    pub left: TreeNode<T>, 
    pub right: TreeNode<T>, 
    pub key: T,
}
```
>💡 This will create a lot of errors, as Rust does not like Null values.

To fix this with Box, make the following edits:
```
struct TreeNode<T> {
    pub left: Option<Box<TreeNode<T>>>, 
    pub right: Option<Box<TreeNode<T>>>, 
    pub key: T,
}
```
To further extend the example:
```
struct TreeNode<T> {
    pub left: Option<Box<TreeNode<T>>>, 
    pub right: Option<Box<TreeNode<T>>>, 
    pub key: T,
}
impl<T> TreeNode<T> {
    pub fn new(key: T) -> Self {
        TreeNode { left: None, right: None, key, 
        }
    }
    pub fn left(mut self, node: TreeNode<T>) -> Self{
        self.left = Some(Box::new(node));
        self    
    }
    pub fn right(mut self, node: TreeNode<T>) -> Self{
        self.right= Some(Box::new(node));
        self    
    }
}
# Create the root note and assign left and right 
let node1 = TreeNode::new(1)
.left(TreeNode::new(2))
.right(TreeNode::new(3));
```

**Rc<T>** 

Use case:
* Keep memory alive until the last reference to that memory is out of scope (basically allows multiple owners to the same memory)

Stands for reference counting. Counts the number of references to that memory, and will keep that memory alive until the last reference goes out of scope. 

It is especially useful to use `Rc::clone(&some_var)`, as this does not make a copy of the memory (unlike typical `clone()`). It prevents any function from taking ownership of the memory. 

Can use `Rc::strong_count(&some_var)` to get a count on how many references to a certain variable. 

**Arc<T>**

Use cases:
* Same use cases as `Rc<T>` but has additional overhead
* Implements the `Send` trait to send data to another thread

Stands for Atomic Reference Counting. Uses Atomic data types, the compiler knows how to order these types so that the program is thread safe. Does not use locks. 

**Cell<T>**

**RefCell<T>**
Use cases:
* Used on data structures that may need to internally mutate their data, but appear immutable externally. An example could be an immutable struct or enum with a field that may need to be mutable.
* 

The RefCell<T> smart pointer allows us to get around traditional Rust borrowing rules so that we can change the data within an immutable data structure. It also helps us to create circular references. When combined with `Rc<T>`, we can create a graph or tree with nodes that reference each other (although I am not too sure on how this works or if there is a better way to do this).

**RwLock<T>**

**Mutex**

### Concurrency
Concurrent programming invovles executing different blocks of code independently. This is different than parallel programming, which has some issues:
1. Thread accessing data in the wrong order
2. Threads are blocked from executing (for example it needs access to something a different thread is using)

Concurrent programming in Rust handles these issues for us. To use:
```
use std::thread;
use std::time::Duration;
```

Example (and creating threads):
```
thread::spawn(|| {
    for i in 1..25 {
        println!("Spawned thread: {}", i);
        thread::sleep(Duration::from_millis(1))
    }
});

for i in 1..20 {
    println!("Main thread: {}", i);
    thread::sleep(Duration::from_millis(1))
}
```
>💡 In this example, we are having two print statements printing at the same time. However, the spawned thread stops printing at 20 instead of 25.

Quick fix:
```
let thread1 = thread::spawn(|| {
    for i in 1..25 {
        println!("Spawned thread: {}", i);
        thread::sleep(Duration::from_millis(1))
    }
});

for i in 1..20 {
    println!("Main thread: {}", i);
    thread::sleep(Duration::from_millis(1))
}

thread1.join().unwrap();
```
>💡 `join()` ensures that both threads will complete. `unwrap()` handles the result.

Example with simple bank transfers of what NOT to do:
```
pub struct Bank {
    balance: f32
}
fn withdraw(the_bank: &mut Bank, amt: f32){
    the_bank.balance -= amt;
}
let mut bank = Bank(balance: 100.0);
withdraw(&mut bank, 5.00);
println!("Balance: {}", bank.balance);
fn customer(the_bank: &mut Bank){
    withdraw(the_bank, 5.00);
}
thread::spawn(|| {
    customer(&mut bank)
}).join().unwrap();
```
>💡 The issue here is that the closure may outlive the current function. In a situation where the thread can outlive the main function that has the bank, this will cause lots of issues. 

The fix is a smart pointer. It will allow multiple owners and will block access when the different elements are needed. We are specifically looking for a reference smart pointer. 

Import:
```
use std::rc::Rc;
use std::cell::RefCell;
use std::sync::{Arc, Mutex};
```
>💡 Mutex will block threads that are waiting for lock to be available. It ensures only one thread will access some data at any given time. Arc will provide shared ownership over a value.

To implement:
```
pub struct Bank {
    balance: f32
}
fn withdraw(the_bank: &Arc<Mutex<Bank>>, amt: f32){
    let mut bank_ref = the_bank.lock().unwrap();
    if bank_ref.balance < 5.00 {
        println!("Current Balance: {} Withdraw a smaller amount", bank_ref.balance);
    } else {
        bank_ref.balance -= amt;
        println!("Customer withdrew {} Current Balance {}", amt, bank_ref.balance);
    }
}
fn customer(the_bank: &Arc<Mutex<Bank>>){
    withdraw(&the_bank, 5.00)
}
let bank: Arc<Mutex<Bank>> = Arc::new(Mutex::new(Bank {balance: 20.00}));
let handles = (0..10).map(|_| {
    let bank_ref = bank.clone();
    thread::spawn(|| {
        customer(bank_ref)
    })
});
for handle in handles {
    handle.join().unwrap();
}
println!("Total {}", bank.lock().unwrap().balance);
```
>💡 This is the proper way to conduct concurrent programming






# Operators
## Basic Operators
* `+` - addition
* `-` - subraction
* `*` - multiplication
* `/` - division
* `%` - modulus (remainder)

## Assignment Operators
- `=`   - Assign
- `+=`  - Add and assign
- `-=`  - Subtract and assign
- `*=`  - Multiply and assign
- `/=`  - Divide and assign
- `%=`  - Remainder and assign
- `&=`  - Bitwise AND and assign
- `|=`  - Bitwise OR and assign
- `^=`  - Bitwise XOR and assign
- `<<=` - Left shift and assign
- `>>=` - Right shift and assign


### Example
`+=` can be used to reassign a varaible "plus n". For example:
```
let mut num_3: u32 = 5;
num_3 += 1;
```
>💡 This would be the same as `num_3 = num_3 + 1`

This can be done with all other operators:
```
let mut num_3: u32 = 5;
num_3 *= 2
```
>💡 This is the same as `num_3 = num_3 * 2`


## Logical Operators
* `||` - OR
* `&&` - AND
* `!`  - NOT

## Relational Operators
- `==` - Equal to
- `!=` - Not equal to
- `<`  - Less than
- `<=` - Less than or equal to
- `>`  - Greater than
- `>=` - Greater than or equal to

## Bitwise Operators
- `&`  - Bitwise AND
- `|`  - Bitwise OR
- `^`  - Bitwise XOR
- `<<` - Left shift
- `>>` - Right shift


## Unary Operators
- `-`  - Negation (for numbers)
- `!`  - Logical NOT (for booleans, as previously mentioned)

## Ternary Operators
Ternary operators are essentially a one line if-else statement that can set the value of a variable based on the conditional statement. For example:
```
let can_vote = if my_age >= 18{
    true
} else {
    false
};
```
>💡 The value of `can_vote` can be true or false, depending on the value of `my_age`.
<br>💡 Also, true/false does NOT need a semicolon here because we are only providing the boolean value



# Loops/Conditionals
## Iterators
Iterators can help us cycle through values in arrays, vectors or maps.

```
let mut arr_it = [1, 2, 3, 4];
for val in arr_it.iter(){
    println!("{}", val);
}
```
>💡 The iterator will borrow each value without taking the actual collection from memory. The downside is that you cannot change values in this example. 

```
arr_it.into_iter()
```
>💡 This will transfer ownership of the collection, so the original one cannot be referenced again.

```
arr_it.mut_iter()
```
>💡 Will create a mutable reference to each value that will not transfer ownership and will allow you to edit the value. 

### Creating Iterators

```
let mut iter1 = arr_it.iter();
println!("Value: {:?}", iter1.next)
```
>💡 `iter1.next` will call the next value.

## Loop Flow Control Statements
* `break` - Exits the loop prematurely.
* `continue` - Skips the rest of the current iteration.
* `return` - Exits both the loop and the surrounding function.

## If
`If` statement is defined as:
```
if (condition){
    (action)
} else if (condition){
    (action)
} else {
    (action)
}
```
For example:
```
if (age >= 1) && (age <= 18){
    println!("You are a child!");
} else if (age == 21) || (age == 50){
    println!("You are middle-aged!");
} else {
    println!("You are old!");
}
```
## For

## While
```

```

## Match
Example of defining a match loop:
```
let age2 = 8;
match age2 {
    1..=18 => println!("Important Birthday"),
    21 || 50 => println!("Important Birthday"),
    _ => 
};
```
>💡 This is basically formatted as `condition => action`. 
<br>💡The `_` is like an 'else' for the match loop. It is best practice to always use one of these

### Compare (.cmp)
```
let my_age = 18;
let voting_age = 18;
match my_age.cmp(&voting_age){
    Ordering::Less => println!("Can't Vote"),
    Ordering::Greater => println!("Can Vote"),
    Ordering::Equal => println!("You gained the right to vote"),
};
```

## Loop
loop()



# Lists
## Arrays
Elements in an array must be of the same data type. They also have a fixed size. They are defined using square brackets:
```
let arr_1 = [1,2,3,4];
```
To print an index of the list, use the following syntax:
```
println!(1st : {}", arr_1[0]);
```
To get the length of an array, use the `len()` function:
```
println!("Length : {}", arr_1.len());
```
### Looping Through An Array
Using `loop`:
```
let arr_2 = [1,2,3,4,5,6,7,8,9];
let mut loop_idx = 0;
loop {
    if arr_2[loop_idx] % 2 == 0
        loop_idx +=1;
        continue;
    }
    if arr_2[loop_idx] == 9{
        break;
    }
    println!("Val : {}", arr_2[loop_idx]);
    loop_idx +=1;
}
```
Using `while`:
```
let arr_2 = [1,2,3,4,5,6,7,8,9];
let mut loop_idx = 0;
while loop_idx < arr_2.len(){
    println!("Arr : {}", arr_2[loop_idx]);
    loop_idx += 1;
}
```
Using `for`:
```
let arr_2 = [1,2,3,4,5,6,7,8,9];
let mut loop_idx = 0;
for val in arr_2.iter() {
    println!("Val : {}", val);
}
```
## Tuple
When definint a tuple, you must define what data types you are going to store inside of it. 

Defining a tuple type:
```
let my_tuple: (u8, String, f64) = (47, "Derek".to_string(), 50_000.00);
```

To print the first value from a tuple:
```
println!("Name : {}", my_tuple.1);
```

Assign values to multiple tuples at once:
```
let(v1, v2, v3) = my_tuple;
```
>💡 From the above tuple, 47 will be held in `v1`, "Derek" will be held in `v2`, and 50,000 will be held in `v3`.

## Vector
Like arrays because, if mutable, they can grow. Vectors can only store data of one data type.

Defining an empty vector (signed integer type):
```
let mut v1: Vec<i32> = Vec::new();
```
Defining a vector with some data:
```
let mut vec2 = vec![1,2,3,4];
```
Vectors can also be assigned with functions. This this example, we are creating a vector of characters from an already existing string, `st3`:
```
let mut v1: Vec<char> = st3.chars().collect();
```
### Verifying that values exist
```
let second: &i32 = &vec2[1];
match vec2.get(1){
    Some(second) => println!("2nd : {}", second),
    None => println!("No second value"),
}
```
### Changing values via loop
```
for i in &mut vec2 {
    *i *= 2;
}
```
>💡 Multiplies each value in the vector by 2
>💡 You can also use the `len()` function to get the length: `vec2.len()`

## LinkedList
Similar to a vector in that it can grow/shrink dynamically. Is best in use cases where constant-time insertions or deletions from the beginning or end are more common than random access. 

LinkedLists can also only store data of one type.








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
<br>💡`trim_end` will remove any whitespace to the right, as Rust tends to create new blank lines.

## Conversions (Casting)
* `as` - Can be used to convert to different (but must be similar) data types. It is a cheap method of casting. For example:
```
let int3_u32: u32 = (int_u8 as u32) + (in2_u8 as u32);
```
>💡 This casting is required because, if the two integers added are more than 255, it will wrap around and overflow into the wrong number. Converting them to u32 types and then adding prevents this possibility. 

* to_string() - Converts to a String. Used like: `let mut st5: String = st4.to_string();`
* as_bytes() - Convert a string to an array of bytes 

## Built-in Functions for Strings/Characters
* push() - Will insert specified character to the end of a string. Used like `st1.push('A');`
* push_str() - Will insert specified string to the end of a string. Used like `st1.push_str(" word");`
* split_whitespace() - Will split a string into words based on spaces as delimeters. Used like:
```
for word in st1.split_whitespace(){
    println!("{}", word)
}
```
* replace() - Used to replace text from one string with different text. Used like: `let st2 = st1.replace("A", "Another");`
* clear() - IF MUTABLE, can delete values in a string. Used like: `st5.clear();`

* clone() - Can be used to create an identical copy of a varaible. Used like: `str2 = str1.clone();`
>💡 Also applies to arrays, vectors (NOT Tuple).


## Built-in Functions for Lists
* sort() - Used to sort a list. Used like: `v1.sort();`
* dedup() - Used to grab only unique values from a list. Used like: `v1.dedup();`
* push() - Used to add a value to the end of a list


## Functions That Return Iterators
* bytes() - Used to iterate over each byte of a string. Used like: 
```
for char in st8.bytes(){
    println!("{}", char);
}
```






# Utilizing Crates/Modules
## Random Number Example w/ Range
```
let random_num = rand::thread_rnd().gen_range(1..101);
```
>💡 The `gen_range()` above is the same as this: `gen_range(1..=100)`. 







# User-Defined Functions

## Defining
Every functiom starts with `fn` and uses the `()` and `{}`.  An `!` denotes a macro. The function should be defined outside of `main()`. Then, it can be referenced within `main()`.

Functions above the main() function can be called within main()

Basic syntax:
```
fn *name*(*param1_name*: *data type*, *param_n_name*: *data type*) -> *return data type (required if returning a value)* {
    *code*
}
```
Example:
```
fn get_sum_2(x: i32, y:i32) -> i32 {
    x + y
}
```
>💡 Note that no `;` is needed after `x + y`, this is because a statement doesn't evaluate to a function.

To print:
```
fn main() {
    println!("{}", get_sum_2(5,4));
}
```
>💡 NOTE: You can also use the `return` keyword within the function to specify what to return. However, Rust utilizes something called an implicit return, which can be seen in `get_sum_2` above. Sometimes it can be useful to utilize when using an if statement, but it is not necessary. If you use return, you need to use a semicolon.

To return two values, you must define both data types:
```
fn get_2(x: i32) -> (i32, i32) {
    return (x+1, x+2);
}

fn main() {
    let (val_1, val_2) = get_2(3);
    println!("Nums: {} {}", val_1, val_2);
}
```
>💡 Prints both numbers returned from `get_2`

### Using a List as a Parameter
```
fn sum_list(list: &[i32]) -> i32 {
    let mut sum = 0;
    for &val in list.iter(){
        sum += &val;
    }
    sum #Implicit return
}

fn main() {
    let num_list = vec![1,2,3,4,5];
    println!("Sum of list = {}", sum_list(&num_list));
}
```


## Main
The `main` function is defined as follows:
```
fn main() {
    println!("Hello, world!");
}
```

## Closures
Closures are functions that have no name. Usually stored in a variable. Used to pass a function into another function. 

Syntax to define:
```
let var_name = |parameters| -> return_type {
    BODY
}
```

Examples:
```
let can_vote = |age: i32| {
    age >= 18
};
println!("Can vote: {}", can_vote(8)); # returns: Can vote: false
```

Closures can access variables outside of its body.
```
let mut samp1 = 5;
let print_var = || println!("samp1 = {}", samp1);
print_var();
```

You can also change values if you mark a closure as mutable.
```
samp1 = 10
let mut change_var = || samp1 += 1;
change_var();
println!("samp1 = {}", samp1);
```

To pass a closure into a function:
```
fn use_func<T>(a: i32, b: i32, func: T) -> i32 where T: Fn(i32, i32) -> i32 {
    func(a, b)
}
let sum = |a, b| a+b;
let prod = |a, b| a*b;
println!("5 + 4 = {}", use_func(5, 4, sum));
println!("5 * 4 = {}", use_func(5, 4, prod));
```






# Recieving User Input
Can gather user input using `read_line` as follows:
```
io::stdin().read_line(&mut name)
    .expect("Didn't recieve input");
```
>💡`read_line` function recieves name, and the `&` symbol defines that it is a reference to the variable. This means that `read_line` can write to the varaiable. This should be used when working with mutable varaibles.
<br>💡`read_line` returns something called "Result". This is an `enum` type, and can either return `Ok` or `Error`. 









# Error Handling (and working with files example)
Rust does not have exceptions like other languages. There are two types of errors in Rust. 

* Recoverable - Handled by `Result`
* Unrecoverable - Handled by the `panic!` macro

## Utilizing match() and Result
Example with creating a file in main():
```
let path = "lines.txt";
let output = File::create(path);
let mut output = match output {
    Ok(file) => file,
    Err(error) => {
        panic!("Problem creating file : {:?}", error);
    }
};
```
>💡 This method of error handling applies to most other situations in Rust
>💡 See info on [Result](https://github.com/JoeyTaubert/Capstone/wiki/Reference-%E2%80%90-Rust-Coding#result) enum type. Result is an enum type. It is the type for the `match` method
>💡 `{:?}` catches the specific error that is thrown. The `panic!()` macro will terminate the program and write the message to the screen. 

## Expect
Another method of handling errors is with the expect() method. 
```
write!(output, "Just some\nRandom words").expect("Failed to write to file")
```
>💡 If the `write!()` macro results in `None` or `Err` (depending on Option or Result types), triggers a panic and the message specified will be displayed. 

## Unwrap
`unwrap()` will attempt to grab the value inside an Option or Result type, and if the value is None or Err then a panic is thrown. Unwrap will give us the content from the failed operation, rather than a result. 
```
let input = File::open(path).unwrap();
```
>💡 `unwrap()` also ignores the result and will just give us the output that we want to recieve. 

```
let buffered = BufReader::new(input);
for line in buffered.lines() {
    println!("{}", line.unwrap());
}
```
>💡 Unwrap is a quick way of error handling, and I will likely only use it in testing. 

## Catching Specific Errors
```
let output2 = File::create("rand.txt");
let output2 = match output2 {
    Ok(file) => file,
    Err(error) => match error.kind(){
        ErrorKind::NotFound => match File::create("rand.txt"){
            Ok(fc) => fc,
            Err(e) => panic!("Can't create file: {:?}", error),
        },
        _other_error => panic!("Problem opening file: {:?}", error),
    },
};
```
