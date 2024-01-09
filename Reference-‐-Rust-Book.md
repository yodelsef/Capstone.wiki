Used Let's Get Rusty's video series found here: (www.youtube.com)[https://www.youtube.com/playlist?list=PLai5B987bZ9CoVR-QEIN9foz4QCJ0H2Y8]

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
        self.width * self.height // Implicit return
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

# Module Structure


