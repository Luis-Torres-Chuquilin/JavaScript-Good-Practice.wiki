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

| **Name**       | **Value**                  |
| -------------- | -------------------------- |
| function call  | global object or undefined |
| event handler  | element that fired evemt   |
| arrow function | context of caller          |
| constructor    | new object                 |
| method         | parent object              |
