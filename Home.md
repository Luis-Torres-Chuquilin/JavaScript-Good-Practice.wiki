<!-- @format -->

This is a wiki part of a series of Good Practices in JavaScript behind the name of Project's Driving Behaviour.

The project's Driving Behaviour aims to define the Developer's behavior, avoiding the fact that each Developer has his own way of code and leaving his footprint on the Project. In the end, we have a Project that is difficult to identify, fix and make complex their evolution with new features, 'cause it turns on in a Frankenstein. In this time where every 6 months there is one developer leaving the company and another getting in, we need to write the Guide Lines that will allow our Project to manage the behavior that will stand the test of time in our project.

May seme statements you will find repetetive or obious, but it has been writting with the purpose of give you a mindset and to make yourself make question about why I use this or why not ...

# Style Guide

Is a coding agreement between developers who are working on a codebase project (repo, etc.).

How to build
How to organize

Some best practices can be taken as universal practices.

Manager and project leaders should take the decision of which approach to take because each one come with a trade-off.

For example, Javascript comes with an abroad approach to how to write functions.

```js
function order(x, y) {
  return x > y;
}

let order = function (x, y) {
  return x > y;
};

const order = function (x, y) {
  return x > y;
};

const order = function setOrder(x, y) => {
  return x > y;
};

let order = (x, y) => {
  return x > y;
};

const order = function (x, y) x > y;
;

let order = (x, y) => x > y;
;
```

A Style guide based on best practices does:

- Keeps your coding rather than needing to break your flow
- Ensure the code you write interacts with the rest of the codebase in a particular way

For example: Define a function using const, protect, and ensure that your function can not be redefined.

It is important to understand while you keep writing your style guide, that there are no right answers, each one has a trade-off, and it will depend on the specific team, architecture, or goal.

You will fin a explained guide for JavaScript in the Airbnb JavaScript Style Guide, and it's
<a href="https://github.com/airbnb/javascript/"> public </a> as same as the <a href="https://google.github.io/styleguide/jsguide.html"> Google Style Guide </a>

This is Focus in ESLINT but I will give you a short description of Transpilaer and Polyfill that will be treated in future wikis.

# Transpiler

Using a transpiler is a utility, that allows developers to use the latest new features in code without worrying if it works or their performance in the old browser version that doesn't support the latest features. It

# Polyfill

It is a library you can include in your code at deployment because the Transpiler can not rebuild some code for older browsers. What Polyfill does is add the functionality to the older browsers. Promises and fetch are examples of features that need backward compatibility

# ESlint

It is a utility that allows writing code to flag deviations from selected best practices. It uses to correct issues before testing and deploying.

You need to write a config file to use it, not worries, you can find all in the
<a href="https://eslint.org/docs/user-guide/getting-started"> ESlint official documentation </a>. The file could be written in js, yml or json, it have to be in the root of your project [.eslintrc.{js,yml,json}]

This fille has to keys [env] and [rules]. [env] indicate we are using es6. [rules] has the the rule that will direct the behaviour of our best practices.

It contains a module with a couple of keys, one is the [env] key 'which specified the environment we are using', We are using es6 syntax.

```js Fale
module.export = {
  env: {
    es6: true,
  },
  rules: {},
};
```

To start using .eslintrc, you can install it globally or locally in your project

```js
npm install -g eslint

or

npm install --dev-save eslint
```

# Strict Mode

Strict prevents you from unspeceted behaviour in the browser when you not declare a variable.

```js
noStrict = "Not the best";

console.log("noStrict");
```

Using ESLint will flag the code if it doest have a declaring variable [let,const,var].

eslintr.js file

```js
module.export = {
  env: {
    es6: true,
  },
  rules: {
    strict: ["error", "global"],
  },
};
```

# Best Practices for Function

## Use Function expressions instead of declarations

It has to primarly approach:

- Function Declarations
- Function Expressions

## Function Declaration

It makes clear from the the start that the statement create a function.

```js
function functionName() {
  // function statements
}
```

## Function Expression

It containts the same parts as Function delcarations but in differet order and with some differences underthe hood.

It start with a key to craete a variable. We use const to create all our functions because We dont plan to change them in the code.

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

## Not use new to create functions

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

## Leave Parameter Values Untouched

One a parameter is declared I want to keep his original value, make it untouchable. One way is using pure functions (this will be in anothere wiki of this series). This is a good practice 'cause allow me to track the original data and make the code less confuse when we interact with functions allowing us to see what a function is doing to it.

```js
const bonusResult = (input) => {
  let result;
  if (input <= 100) {
    result = 100;
  }
  if (input > 100 && input < 500) {
    result = input * 1.5;
  } else if (input >= 500) {
    result = input * 2;
  }
  const difference = result - input;

  return [result, difference];
};

console.log(bonusResult(50));
```

```js
rules: {
  'no-param-reassign': 'error',
}
```

## Arrow functions for Callbacks

ESLint throw an error if you are not using arrow functions for a callback. It makes easier to read and understand.

Not:

```js
const wrontCase = cases.map(function(case) {
  return ( case*2 ...)
})
```

Best:

```js
const bestCase = cases.map((case)=> {
  return ( ...)
})
```

```js
rules: {
  'arrow-parens': ['error', 'always'],
}
```

## Arrow Function Syntax

```js
const order = (x, y) => {
  return (x > y);
};

let order = (x, y) => return (x > y);

let order = (x, y) => (x > y);

let order = x, y => (x > y);

```

There os different ways to use arrow functions, but its good to keed an standart on it, to make your code more understandable, (to discuss, we can use always return even when is just one statement to return):

- We ue parens with parameters.
- We use curly brakets as need.

```js
let bad = x, y => return (x > y);

let best = (x, y) => (x > y);
```

```js
rules: {
  'arrow-parens': ['error', 'always'],
  'arrow-body-style': ['error', 'as-needed'],
}
```

# Classes

## Naming Standards

By convention we use PascalCase for naming Classes.

PascalCase - NameClass
camelCase - by convention

```js
rules: {
  'new-cap': 'error',
}
```

## Using This ony in classes or constructor

this **Context**

| **Invocation** | **this Reference**         |
| -------------- | -------------------------- |
| function call  | global object or undefined |
| event handler  | element that fired evemt   |
| arrow function | context of caller          |
| constructor    | new object                 |
| method         | parent object              |

You can use this in many context, but some times makes difficult to understand, so we can reduce their use just for Classes:

| **Invocation** | **this Reference** |
| -------------- | ------------------ |
| constructor    | new object         |
| method         | parent object      |

ESLint:

```js
rules: {
  "no-invalid-this": "error",
}
```

# Good Approach of Using this in Classes - return this

Returning 'this' from each methods enhance my Class, the advantages of this approach is that i can chain methods together because each method passes the result to the next method. And It allows to write more compact code easier to understand. Organizing code in this way is knows as fluent inteerface.

```js
class Cart {
  constructor(options) {
    this.user = options.user;
  }
  calcTax(rate) {
    this.tax = this.total * rate;
    return this;
  }
  calcShipping() {
    if (this.total > 50) {
      this.shipping = 5;
    } else {
      this.shipping = 10;
    }
    return this;
  }
  calcGrandTotal() {
    if (this.tax && this.shipping) {
      this.grandTotal = this.total + this.tax + this.shipping;
    }
    return this;
  }
}

const currentCart = new Cart({
  user: loggedInUser,
});

currentCart.total = 100;
// currentCart.calcTax(taxRate);
// currentCart.calcShipping();
// currentCart.calcGrandTotal();
currentCart.calcTax(taxRate).calcShipping().calcGrandTotal();
console.log(currentCart);
```

### Using call

This is an extra, using the parameter call to expecified the context. This will be explain in a better way with usefull examples in futures wikis.

```js
"use strict";

const loggedInUser = "sashavodnik";
const taxRate = 0.075;

class Cart {
  constructor(options) {
    this.user = options.user;
  }
  calcTax(rate) {
    this.tax = this.total * rate;
    return this;
  }
  calcShipping() {
    if (this.total > 50) {
      this.shipping = 5;
    } else {
      this.shipping = 10;
    }
    return this;
  }
  calcGrandTotal() {
    if (this.tax && this.shipping) {
      this.grandTotal = this.total + this.tax + this.shipping;
    }
    return this;
  }
  logCart() {
    console.log(this);
    // const that = this;
    // return function() {
    //   console.log(that);
    // };
  }
}

const currentCart = new Cart({
  user: loggedInUser,
});

currentCart.total = 100;
currentCart.calcTax(taxRate).calcShipping().calcGrandTotal();

window.addEventListener("load", currentCart.logCart.call(currentCart));
```

# Modules

## Using Constanst

Use const for naming modules, this could sound very obvious but is good to know why ... a module should me consistently reusable, it should be not mutable, not allowing to change, to avoud unexpected results.

## Default Export Modules

It's a good practice 'cause allow to only export one thing per module (function, class, object), making it more clear for the developers, and the module is focused just in one functionality.

The next will flag if there is not a const variable to declare a module.

```js
rules: {
  "prefer-const": "error",
}
```

Use export default

```js
export default distanceTo;
```

## Module Name - Modle File Name - Export Tipe by name

Use the follow to name the file modules, using the same as the export default

- camelCase: functions and variables
- PascaCase: constructors and classes

# Objects

## Objects destructuring

```js
rules: {
 'prefer-destructuring': [
      'error',
      { 'array': true, 'object': true },
      { enforceForRenamedProperties: true }
    ],
}
```

It will flag variables in the next:

```js
const template = (session) => {
  const session_title = session.session_title;
  const session_day = session.session_day;
  const session_start = session.session_start;
  const session_end = session.session_end;
  const session_presenter = session.session_presenter;
  const session_summary = session.session_summary;
  return `<div class='session'>
      <p class='title'>${session_title}</p>
      <p><span class='label'>Time: </span>${session_day} ${session_start} - ${session_end}</p>
      <p><span class='label'>Presenter: </span>${session_presenter}</p>
      <p>${session_summary}</p>
    </div>`;
};
```

The correct form:

```js
const template = ({
  session_title: title,
  session_presenter: presenter,
  session_day: day,
  session_start: start,
  session_end: end,
  session_summary: summary,
}) =>
  `<div class='session'>
      <p class='title'>${title}</p>
      <p><span class='label'>Time: </span>${day} ${start} - ${end}</p>
      <p><span class='label'>Presenter: </span>${presenter}</p>
      <p>${summary}</p>
    </div>`;
```

## Array destructuring

```js
const distanceTo = ([lat1, lon1, lat2, lon2, unit]) => {
  // const lat1 = values[0];
  // const lon1 = values[1];
  // const lat2 = values[2];
  // const lon2 = values[3];
  // const unit = values[4];
  //const [lat1, lon1, lat2, lon2, unit] = values;
  const rlat1 = (Math.PI * lat1) / 180;
  const rlat2 = (Math.PI * lat2) / 180;
  const theta = lon1 - lon2;
  const rtheta = (Math.PI * theta) / 180;
  let dist = Math.sin(rlat1);
};
```

```js
rules: {
 'prefer-destructuring': [
      'error',
      { 'array': true, 'object': true },
      { enforceForRenamedProperties: true }
    ],
}
```

# More Rules

## Avoid == and != ; use === , !==

This comparison approximate comparisons between values that may be are diffreent data types.

```js
rules: {
 'eqeqeq': 'error',
}
```

## Avoid using ++ or -- unitary increment

It looks minimalist, but its better if we use in a way that explicit explain what it is doing.

```js
//  number++
//  number --

let number = 5;
number += 1;
number -= 1;
```

```js
rules: {
 'no-plusplus': 'error',
}
```

## Declarin Variables

We use let to variables that will be reasigned and const for values that maintain inmutable

```js
rules: {
 'no-var': 'error',
 'prefer-const': 'error'
}
```

## Use individual statements to create variables

```js
// will be flag
let value1, value2, value3;

// correct way

let value1;
let value2;
let value3;
```

```js
rules: {
 'one-var': ['error','never'],
}

```

## Name variables

See the next example using camelCase:

```js
const a = ["apple", "banana", "guava", "kiwi", "mango", "pear", "pineapple"];

const fruits = [
  "apple",
  "banana",
  "guava",
  "kiwi",
  "mango",
  "pear",
  "pineapple",
];
const b = ["beet", "carrot", "parsnip", "potato", "sunchoke", "turnip", "yam"];

const veggies = [
  "beet",
  "carrot",
  "parsnip",
  "potato",
  "sunchoke",
  "turnip",
  "yam",
];

const x = 1.29;
const inventoryRatio = 1.29;

const y = 1.33;
const previousYearRatio = 1.33;
```

```js
rules: {
 'camelcase': 'error',
}
```

## Standardize acronym case

COGS: cost of goods sold
YTD: year to date
NOP: net operating profit

```js
const cogs = 12.7;
const YtdSales = 15.3;
const NOP = YtdSales - cogs;

// Correct
const COGS = 12.7;
const YTDSales = 15.3;
const NOP = YTDSales - COGS;
```

## Removed unused variables

Have variables that are not used can be confused

```js
rules: {
 'no-unused-vars': 'error',
}
```

## Not assign values in Chain

```js
let subTotal;
let shipping;
let netTotal;
subTotal = shipping = netTotal = 0;

// correct
subTotal = 0;
shipping = 0;
netTotal = 0;
```

```js
rules: {
  'no-multi-assign': 'error',
}

```

## Create arrays and objects using literals

Not use constructor as new Array or new Object ...

```js
// use

const days = ["Sunday", "Monday", "Tuesday"];
const appointments = {};
```

```js
rules: {
  'no-array-constructor': 'error',
  'no-new-object': 'error',
}
```

## Use quote in keys ( property names) when it is needed

The first key does not need quotes, the others yes because use -

```js
const sessions = {
  plenary: "The latest buzz in beekeeping",
  "morning-beginner": "Hive management 101",
  "morning-expert": "Advances in mite control",
};
```

```js
rules: {
  'quote-props': ['error','always'],
}

```

## Use type cast strings with the string wrapper

Use the follow method. String(value) , not new String(value) or value.toString()

```js
const formData = [55, undefined];

formData.forEach((el) => {
  console.log(`\n${el}:`);
  console.table({
    // 'new String()': {
    //   result: `${new String(el)}`,
    //   'data type': `${typeof new String(el)}`,
    // },
    // toString: {
    //   result: `${el.toString()}`,
    //   'data type': `${typeof el.toString()}`,
    // },
    "String()": {
      result: `${String(el)}`,
      "data type": `${typeof String(el)}`,
    },
  });
});
```

The same for numbers

```js
const formData = ["55", true, undefined];

formData.forEach((el) => {
  console.log(`\n${el}:`);
  console.table({
    // 'new Number()': {
    //   result: `${new Number(el)}`,
    //   'data type': `${typeof new Number(el)}`,
    // },
    "Number()": {
      result: `${Number(el)}`,
      "data type": `${typeof Number(el)}`,
    },
  });
});
```

```js
rules: {
   'no-new-wrappers': 'error',
}

```

The same for booleans

```js
const formData = ["flower", 0, undefined];

formData.forEach((el) => {
  console.log(`\n${el}:`);
  console.table({
    // 'new Boolean()': {
    //   result: `${new Boolean(el)}`,
    //   'data type': `${typeof new Boolean(el)}`,
    // },
    // 'Boolean()': {
    //   result: `${Boolean(el)}`,
    //   'data type': `${typeof Boolean(el)}`,
    // },
    "!!": {
      result: `${!!el}`,
      "data type": `${typeof !!el}`,
    },
  });
});
```

## Use compare appropriately for the data type

No much information in the comparison

```js
const data = {
  warning: true,
  warningText: "Solar flare may disrupt communications",
  notes: "",
  alert: 2,
};

if (data.warning) {
  console.log(data.warningText);
}
if (data.notes) {
  console.log(data.notes);
}
if (data.alert) {
  if (data.alert === 1) {
    console.log("Winter storm");
  } else if (data.alert === 2) {
    console.log("High wind");
  } else if (data.alert === 3) {
    console.log("Hurricane");
  } else if (data.alert === 4) {
    console.log("Heat advisory");
  }
}
```

A better use, more descriptive

```js
const data = {
  warning: true,
  warningText: "Solar flare may disrupt communications",
  notes: "",
  alert: 2,
};

if (data.warning) {
  console.log(data.warningText);
}
if (data.notes !== "") {
  console.log(data.notes);
}
if (data.alert > 0) {
  if (data.alert === 1) {
    console.log("Winter storm");
  } else if (data.alert === 2) {
    console.log("High wind");
  } else if (data.alert === 3) {
    console.log("Hurricane");
  } else if (data.alert === 4) {
    console.log("Heat advisory");
  }
}
```
