# Welcome Maths-Sci Calculator
This project's aim is to be able to solve simple and complex mathematical functions and equations, and allows you to commit answers to a memory file. It includes a physics equation solver, calculus (`differentiate` and `integrate` `f(x)`)

# Files

The whole repository includes the files listed above. This will give you full functionality, as well as:

 - The ability to edit or add any formulae
 - Add your own calculator pages or calculations
 - The ability to alter current calculator behavior

## The Command Line

Use all of the commands in the commands table to navigate to different parts of the calculator. Find the full list [here](https://github.com/Choc-a-Block/MathsSciCalculator/wiki#currently-supported-commands). 

## Currently supported commands


|                |Command                          |What it does                         |
|----------------|-------------------------------|-----------------------------|
|Equation Solver		 |`eqsolve`            |'Use any physics or chemistry equation with a search algorithm to find the correct formula and auto-solves missing value'            |
|basic maths           |`basicmaths`            |Allows the user to enter basic `int` or `float` values with operators like `+`  `-` `/` `*` and even has bracket support. If a user enters `5 + (7*3)`, the output will be `26` as an int. (uses `eval()`) - Allows support to commit to main memory       |
|Constants          |`const`|Allows the user to gain access to constants such as `pi` (to n digits),  `e`, and `tau` as well as `inf` or `nan`values. |
Integration |`integrate`|Allows the user to enter `f(x)` and solve for the integral. Allows support to commit to main memory. Use `^` or `**` for power, `sqrt()` for square root and `sin() cos() tan()` for sine, cosine and tangent respectively.
Differentiation| `differentiate`|Allows the user to differentiate `f(x)` `dy/dx`. Has support for main memory . Similar convention with powers, `sqrt()` and `sin() cos() tan()`
Averages | `average`|Average a list of input numbers, supports `mean`, `median`, `mode`, `range` of any size list, enter anything other than an `int` or `float` to begin averaging.
Currency Converter | `currency` | Allows the user to convert from any currency like `GBP` to `EUR` or `USD` to `SEK`. Allows support for commit to main memory, User specifies the input value, currency and the target currency