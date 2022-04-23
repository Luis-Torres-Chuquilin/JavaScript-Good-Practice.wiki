<!-- @format -->

# Best Practices for Function

## Use Function expressions instead of declarations

It has to primarly approach:

- Function Declarations
- Function Expressions

### Function Declaration

Start with the word function followed by the functionName, parens and then braces, it makes clear from the the start that the statement create a function.

```js
function functionName() {
  // function statements
}
```

### Function Expression

It containts the same parts as Function delcarations but in differet order and with some differences underthe hood.
It start with a key to craete a variable. We use const to create all our functions because We dont plan to change them in the code.

After the variable keyword comes the function name, an equal sign, then the function keyword, parens and braces

```js
const functionName = function () {
  // function statements
};
```

## Hoisted issue

The main difference in functionality is Funcion Expression does not support Hoisted.

Hoisted make difficult to your team members to understand what has been written and what is the statements orders, you see this when you have 800 lines of code in one file, Restrict Hoisted is a big thing and makes a big different when new developers will read your code.

Check the example hoisted.js

Add to your eslintrc.js file:

```js
  ...
  rules: {
    'func-style': ["error", "expression"],
  },
  ...
```

# Not use new to create functions

It's not create a constructor to create new functions..

Not use the next statement to create a function:

```js
const abFactpr = new Function("value", "return ( value * abRatio )");
```

To flag this thing you cann add the next rule:

```js
rules: {
  'no-new-func': 'error',
}
```

## Syntax for Creating Functions

Functions declarations
Functions expression
Arrow functions
Functions constructor

# Leave Parameter Values Untouched

One one reason is to keep the originale value of the paremeter untouchable 'cause i want to keep the original value distinct from wahtever I do to it inside my function.

```js
rules: {
  'no-param-reassign': 'error',
}
```

# Arrow functions for Callbacks

ESLint throw an error if you are not using arrow functions for a callback

# Arrow Function Syntax

```js
const order = (x, y) => {
  return (x > y);
};

let order = (x, y) => return (x > y);

let order = (x, y) => (x > y);

let order = x, y => (x > y);

```

There os different ways to use arrow functions, but its good to keed an standart on it, to make your code more understandable, enve when you are using just one parameter

```js
(a) => {};
(a) => {};
```

```js
rules: {
  'arrow-parens': ['error', 'always'],
}
```

Also is a good idea to keep the brace to clarify that you are have a set of follow statement, but if it is just the returning value, is a good idea to only use arrow function, just to make easier and undertandable the flow

```js
rules: {
  'arrow-body-style': ['error', 'as-needed'],
}
```
