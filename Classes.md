<!-- @format -->

# Naming Standars

Two standars ways to naming things.

camelCase - revisedNetTotal

By convention naming in javascript does not start with a capital latter

But there is an exeption when naming Classes

PascalCase - User

That capital letter does not have a syntactical meaning in the language
But this convention make your code easy to read. In terms to create new objects

```js
rules: {
  'new-cap': 'error',
}
```

# Using This ony in classes or constructor

this **Context**

| **Invocation** | **this Reference**         |
| -------------- | -------------------------- |
| function call  | global object or undefined |
| event handler  | element that fired evemt   |
| arrow function | context of caller          |
| constructor    | new object                 |
| method         | parent object              |

You can limit their use of this to:

| **Invocation** | **this Reference** |
| -------------- | ------------------ |
| constructor    | new object         |
| method         | parent object      |

The use of this in a constructor or class is straighforward, and the syntaxed of both classes and constructors incorporate the use of this to make code for basic operations easier to write.

ESLint:

```js
rules: {
  "no-invalid-this": "error",
}
```

# Good Approach of Using this in Classes - return this

Returning 'this' from each methods enhance my Class, the advantages of this approach is that i can chain methods together because each method passes the result to the next method. And It allows to write more compact code easier to understand. Organizing code in this way is knows as fluent inteerface
