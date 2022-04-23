<!-- @format -->

The Stargazers are members of the _Intergalactic Alliance_ paving the way for peace and benevolence among all species. They are known for their enthusiasm for science, for their love of fun, and their dedication to education.

# Style Guide

Is a coding agreemnt betwwen developers who are working in a code base project (repo, etc.).

How to build
How to orgnize

Some best practices can be taken as universal practices.

Manager, project leaders should take the decicion of which aproaach to take becasue each one come with a trade-off.

For example Javascript come with and abroad aproach of how to write function.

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

- Keeps your coding rather tan needing to break you flow
- Ensure the code you write interacts with th rest of the code base in a practicular way

For example: Defining a function using const , protect, enseure that your function can not be redifined.

It's important to understand while you keeping writing your style guide, there is not right answers, each one has a trade-off, it will dependes of the specific team, architecture or goal.

You will fin a explained guide for JavaScript in the Airbnb JavaScript Style Guide, and it's
<a href="https://github.com/airbnb/javascript/"> public </a>

Stargazers are fluent in **JavaScript**, so once you connect to their network, simply type in a message into their console.

```js
console.log("Take me to your leader");
```
