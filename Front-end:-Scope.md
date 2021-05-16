There are three different ways to declare a variable. This done by using `var`, `let` or `const`. The last two are more recently added and are stricter, but less vulnerable to errors. The location of this variable controls the scope of it. In JavaScript there are global and local scopes. Local variables are declared inside a function or a code block. These are the local scope. Variables are only accessible in the function or code block and are therefore local. Code blocks can use `let` and `const` but not `var`, which is only allowed in a function. Within the local scope child functions can use the variables from their parents, but not the other way around. This is the lexical scope. Global variables are in the global scope and their acces is not just limited to the function or block code. They can be accessed anywhere in the document. This is the global scope. Declaring variables in the global scope is not recommended as they can be overwritten by local scopes. This is called shadowing. So scopes are not giving a value to a variable, but do control the visibility of them. 

### Example of variable in the global scope. 
`var name = "Jamero";`

### Example of variable in the local scope. 
`function (){
   var name = "Jamero";
}`

> ### Sources
> Gerchev, I. (February 1, 2021). _Demystifying JavaScript Variable Scope and Hoisting_. Consulted on May 16 2021, from https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/.
>
> Ahmed. H. (February 15, 2017). _Understanding Scope in JavaScript_. Consulted on May 16 2021, from https://scotch.io/tutorials/understanding-scope-in-javascript. 