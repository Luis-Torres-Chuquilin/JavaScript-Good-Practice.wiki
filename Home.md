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

It is important to understand while you keeping writing your style guide, there is not right answers, each one has a trade-off, it will dependes of the specific team, architecture or goal.

You will fin a explained guide for JavaScript in the Airbnb JavaScript Style Guide, and it's
<a href="https://github.com/airbnb/javascript/"> public </a> as same as the <a href=""> Google Style Guide </a>

Stargazers are fluent in **JavaScript**, so once you connect to their network, simply type in a message into their console.

```js
console.log("Take me to your leader");
```

# Transpiler

Use transpiler is a utilitie, allow developers to use the latest new features in code without worried if it works or their performance in old browser version that doesnt suport the lates features. It

# Polyfill

Is a library you can include in your code at deployment, 'cause the Transpiler can not rebuild some code for older brownsers. What Polyfill does is add the functionalityto older browser. Promises and fecth are examples features that need backward compatibility

# ESlint

It a utility that allows to write code to flags deviations from selected best practices. It use to crrect issues before testing and deploying.

You have to configure Esling, good news it support rules written using JavaScript iteslef as well YAML or JSON.

We going write a file .eslintrc.js to use:
It containts a module with a couple keys, one is the env key 'which especified the enviroment we are using', We are using es6 sintax.

The other key is rules and it has a object literal has his value, ad I can add rules name and values using dobule coded strings, you can find the expecification in the <a href=""> ESling documentation </a>.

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

You can rad the offical getting started <a href="https://eslint.org/docs/user-guide/getting-started"> here </a>.
