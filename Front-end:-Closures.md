A function has access to its own scope, acces to global variables and acces to variables in a parent function. This last one is important for closures. Usually a variable inside a function is gone after the function was completed. In the example we see `makeFunc()`. This function returns another function `displayName` which is stored in a `var MyFunc`. The child function is not executed because it is missing `()`. It can be executed by using the same brackets after the name of the variable. In this case this would result in `myFunc()`. Like mentioned before, a variable is non existing after the function is executed. Thanks to closures `myFunc()` will still have acces to the variable `name` even tho function `makeFunc()` is already executed. The `name` variable is accessible to the `displayName()` function and will be stored for when this function or `myFunc()` are called. 


### Code example closure
`function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}
var myFunc = makeFunc();
myFunc();`
(MDN Web Docs, 2021)

> ### Sources
> MDN Web Docs (April 27, 2021). _Closures_. Consulted on May 18 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures.
>
> Ram, P. (Januari 16, 2018). _A simple guide to help you understand closures in JavaScript_. Consulted on May 18 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures