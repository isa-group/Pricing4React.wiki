# Webpack configuration

## Entry
An **entry point** indicates which module webpack should use to begin building out its internal [dependency graph](https://webpack.js.org/concepts/dependency-graph/). Webpack will figure out which other modules and libraries that entry point depends on (directly and indirectly).

By default its value is `./src/index.js`, but you can specify a different (or multiple) entry points by setting an [entry property in the webpack configuration](https://webpack.js.org/configuration/entry-context/#entry).

For example:

**webpack.config.js:**

```javascript
module.exports = {
  entry: './path/to/my/entry/file.js',
};
```
