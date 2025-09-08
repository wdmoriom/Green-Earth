#### 1) What is the difference between var, let, and const?
ver--->
If declared inside a function, it will only work in that function, but the block { } means it can be accessed from outside the if loop as well.It can be declared again with the same name.The value can be changed.

let--->
It can be declared again with the same name.let only works inside its block { }. It cannot be accessed from outside.But there is no problem if you do it in a separate block.

const--->
You can also declare a variable with const. Once the value is set, it cannot be changed later. const means that the entire variable is constant — meaning you cannot change the reference (address of the object/array).
But the data inside the object/array can be changed.


#### 2) What is the difference between map(), forEach(), and filter()? 

map() ---->
It operates on each element and returns a new array.
It is mainly used to transform data.

forEach()--->
Just loops over each element of the array.Doesn't return anything (always returns undefined).

filter()--->
Checks the condition.Returns a new array with the elements that meet the condition.

#### 3) What are arrow functions in ES6?
Arrow function is a short & cleaner syntax for writing functions.
If there is only one parameter, () can be omitted.
No {} or return is required for a single line.
This keyword works according to lexical scope.

#### 4) How does destructuring assignment work in ES6?
Destructuring is a convenient way to extract values from arrays or properties from objects into distinct variables.

#### 5) Explain template literals in ES6. How are they different from string concatenation?
Template literals use backtick (` `).
Variables or any expression can be placed with ${expression}.
Multi-line strings can be written easily.
The code is much cleaner and readable compared to concatenation.
