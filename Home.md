<!-- @format -->

This is a wiki part of a series of Good Practices in JavaScript behind the name of Project's Driving Behaviour.  

The project's Driving Behaviour aims to define the Developer's behavior, avoiding the fact that each Developer has his own way of code and leaving his footprint on the Project. In the end, we have a Project that is difficult to identify, fix and make complex their evolution with new features, 'cause it turns on in a Frankenstein. In this time where every 6 months there is one developer leaving the company and another getting in, we need to write the Guide Lines that will allow our Project to manage the behavior that will stand the test of time in our project. 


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
<a href="https://github.com/airbnb/javascript/"> public </a> as same as the <a href=""> Google Style Guide </a>

Stargazers are fluent in **JavaScript**, so once you connect to their network, simply type in a message into their console.

```js
console.log("Take me to your leader");
```

# Transpiler

Using a transpiler is a utility, that allows developers to use the latest new features in code without worrying if it works or their performance in the old browser version that doesn't support the latest features. It

# Polyfill

It is a library you can include in your code at deployment because the Transpiler can not rebuild some code for older browsers. What Polyfill does is add the functionality to the older browsers. Promises and fetch are examples of features that need backward compatibility

# ESlint

It is a utility that allows writing code to flag deviations from selected best practices. It uses to correct issues before testing and deploying.

You have to configure Esling, good news is it supports rules written using JavaScript itself as well as YAML or JSON.

We going to write a file .eslintrc.js to use:
It contains a module with a couple of keys, one is the env key 'which specified the environment we are using', We are using es6 syntax.

The other key is rules and it has an object literal has his value, ad I can add rules names and values using double coded strings, you can find the specification in the <a href=""> ESling documentation </a>.

To start using .eslintrc, you can install it globally or locally in your project

```js
npm install -g eslint

or

npm install --dev-save eslint
```

Then you have to create the .eslintrc file in the root directory of the files you want it to apply to.

```js
module.export = {
  env: {
    es6: true,
  },
  rules: {},
};
```

You can read the offical getting started <a href="https://eslint.org/docs/user-guide/getting-started"> here </a>.
