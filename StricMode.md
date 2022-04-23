<!-- @format -->

# Strict Mode

Strict prevents you from unspeceted behaviour in the browser whehn you not declare a variable.

Using ESLint will flag the code if its not declaring a variable.

Add to your eslintr.js file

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
