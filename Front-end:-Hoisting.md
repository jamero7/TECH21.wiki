The code below Declaring and assigning consist of a declaration and an assignment. In this case `var d` is the declaration of a variable and `"I"` is the assignment. This is done in one single line of code while they are two different tasks that JavaScript has to manage. What hoisting does is move the declaration of the variable to the top of the document (not in the real document but in the JavaScript engine). This means you will not get any errors if you use variable d before typing `var d = "i";`. When you log variable `d` before this piece of code, the console will say `undefined`. This is because the variable does exist, thanks to hoisting, bus has not gotten an assignment yet. This only the case when using `var` to declare the variable. A `let` or `const` variable needs to be declared and designed. The same goes for classes. 

Hoisting also applies on function decelerations. When function is used the first word, it is a function declaration. If this is not the case, when a functions sits inside of a variable for example, it is a function expression. In this case only the variable is moved to the top and the function is the variable assignment, so it will stay put. With a function declaration the full function is moved to the top and can be called before declaration.  

### Declaring and assigning
`var d = "i";`

### Code example of hoisting
`var d;`

`console.log() // Undefined` 

`d = "i";` 

> ### Sources
> Ahmed. H. (February 15, 2017). _Understanding Scope in JavaScript_. Consulted on May 18 2021, from https://scotch.io/tutorials/understanding-scope-in-javascript.
>
> Gerchev, I. (February 1, 2021). _Demystifying JavaScript Variable Scope and Hoisting_. Consulted on May 18 2021, from https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/.