Context is often confused with scope. Where scope refers to the visibility of variables, context refers to an object. This is done by using `this` which is often followed by an objects property (see code example). When it is used outside of a function, `this` refers to the `window`. The window is the context in this case. When it is used inside a function but does not have a value, `this` will still refer to the `window`. The context in `this.height` will be the object that holds the property height. 


### Code example context
`const test = {
  prop: 42,
  func: function() {
    return this.prop;
  },
};
console.log(test.func());
// expected output: 42` (MDN Web Docs, 2021)

> ### Sources
> Chisholme. K (n.d.). _What is the Difference Between Scope and Context in JavaScript?_. Consulted on May 18 2021, from https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/. 
>
> MDN Web Docs (May 5, 2021). _this_. Consulted on May 18 2021, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this. 
>
> Ahmed. H. (February 15, 2017). _Understanding Scope in JavaScript_. Consulted on May 18 2021, from https://scotch.io/tutorials/understanding-scope-in-javascript.
