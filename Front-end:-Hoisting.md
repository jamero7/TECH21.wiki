The code below Declaring and assigning consist of a declaration and an initialization/assignment. In this case `var d` is the declaration of a variable and `"I"` is the assignment. This is done in one single line of code while they are two different tasks that JavaScript has to manage. What hoisting does is move the declaration of the variable to the top of the document. This means you will not get any errors if you use variable d before typing `var d = "i";`. When you log variable d before this piece of code, the console will say `undefined`. This is because the variable does exist, thanks to hoisting, bus has not gotten an assignment yet.

### Declaring and assigning
`var d = "i";`

### Code example of hoisting
`var d;`

`d = "i";` 