This is my reference page for coding in Rust. I used this [YouTube video](https://www.youtube.com/watch?v=ygL_xcavzQ4) by Derek Banas and the official [Rust book](https://doc.rust-lang.org/book/title-page.html).



# Using (Importing) Crate Libraries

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
Rust is statically typed, which means all types MUST be defined. Rust will attempt to insert the data type declaration for you. For example, if you are defining a variable and start typing double quotes, it will automatically insert the code needed to specify the data type. 

* enum - A type that has a fixed number of possible values, sometimes the result of a function
* Unsigned integers - Integers that can be zero or positive. Defined as "u" followed by a number of bits such as 8, 16, 32, 64, 128 or just "size", which takes the bit number of your operating system (likely 64). 
* Signed integers - Integers that can be negative, zero, or positive. Defined as "i" followed by a number of bits such as 8, 16, 32, 64, 128, or just "size", which takes the bit number of your operating system (likely 64). 
* Float - Used for decimal values. Defined as a "f" followed by a number of bits such as 8, 16, 32, 64, 128, or just "size" which takes the bit number of your operating system (likely 64). 
    * A 32 bit float will have 6 digits of percision, while a 64 bit float will have 14 digits of percision.
* String - Defined by double quotes 
* Character - Defined with single quotes. 
* Boolean - Defined as `true` or `false`. 

>💡 To get the maximum value of a signed or unsigned integer, follow this syntax: `=i32::MAX`. Can be used in a range like `65..=i32::MAX`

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



# Utilizing Crates/Modules
## Random Number Example w/ Range
```
let random_num = rand::thread_rnd().gen_range(1..101);
```
>💡 The `gen_range()` above is the same as this: `gen_range(1..=100)`. 



# Loops/Conditionals
### Loop Flow Control Statements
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


# Arrays/Lists/Vectors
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

## Vector

## LinkedList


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
<br>💡`read_line` returns something called "Result". This is an `enum` type, and can either return `Ok` or `Error`. 