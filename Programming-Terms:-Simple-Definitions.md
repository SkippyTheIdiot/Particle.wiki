*Here's a neat resource with some helpful programming terms to know for Particle.*

***
**To Be Added**
* C++
  * `setup();`
  * `loop();`
* Particle
  * Mesh
  * Map
* Neopixels
  * Pixel Type 
***

# Basics

*A few things to keep in mind.*

* Each statement should end in a semicolon. `example();`
* Anything in `{ }` is treated as a single statement.
* Anything after `//` in the same line is a comment, and won't be treated as code.
    * Anything between `/*` and `*/` is also comment

## Data Types

*Different ways of storing and reading data for variables.*

**int** is an integer from -2147483648 to 2147483647. `int x = 72417;`

**float** is a number that can include decimal places. `float x = 71.1801;`

**byte** is an unsigned single character and is assigned a value from 0 to 255. `byte x = 16;`

**String** is a string of text. `String x = "Ok then"; // Note the double quotation marks`

**bool** is a boolean value and is either true or false. `bool x = true;`

**void** is an empty value. This is used as a function call. `void x();`

### Arrays

*Arrays allow storing multiple values of the same data type in the same variable with an integer index number*

`int array[size] = { value0, value1, value2};`  
* `size` is the integer number of elements in the array; In this case, three.
* (array[0] == value0), (array[1] == value1), ext.
* Note that the array index starts at 0 for the first element, meaning the last element's index will be (size - 1).

## Control Structures

*Some of the building blocks for coding in C++.*

### if

*One of the most basic methods of using data to control flow.*

`if (expression) statement // This statement runs if the expression is true`  
* `expression` can be a boolean variable, or a function or statement that returns a bool value.
* Multiple statements can be used by enclosing them in `{ }`.

`if (expression) statement1 else statement2 // statement1 runs if the expression is true, otherwise runs statement2`

* `else statement2` runs when `expression` is false, so you don't need to check the expression again.

```
if (expression1)
{
statement1
} // statement1 runs if the expression1 is true
else if (expression2)
{
statement2
} // statement2 runs if expression1 is false, but expressions is true
else
{
statement3
} // statement3 runs if expression1 and expression2 are both false
```

* `else` can be combined with more `if` expressions, allowing for multiple variable checks.

### switch case

*A way to simply run different statements, depending on a single variable.*

```
switch (variable)
{
    case 1:
        // Runs if variable is 1
        break;
    case 2:
        // Runs if variable is 2
        break;
}
```

* `variable` should be an integer variable.

## C++ & Particle Structure

*Elements of the code you need to know.*

**`void setup()`**  
Setup is quite simply where you run the code to prime your device for it's functions.  
This is usually where you set pin modes, Cloud and Mesh, as well as code you only want to run once.

**`void loop()`**  
Loop is where you usually put your application code. It runs through to the end then starts again, infinitely.

**`map(int value, int fromStart, int fromEnd, int toStart, int toEnd);`**  
  
*Refer to the [Particle Reference Documentation](https://docs.particle.io/reference/device-os/firmware/xenon/#map-).*

**`Mesh.subscribe(const char *name, function);` & `Mesh.publish(const char *name, const char *data)`**  
Used to send and receive messages through the local mesh network.  
*Refer to the [Particle Reference Documentation](https://docs.particle.io/reference/device-os/firmware/xenon/#publish-).*