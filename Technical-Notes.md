Here we talk about technical notes which we considered meanwhile developing `Phizog`.

***

### [Using Named Exports as the Default Export](https://medium.com/@timoxley/named-exports-as-the-default-export-api-670b1b554f65)
One of the important notes of Electron application is the size of the build package. We're using `Webpack` as a module bundler which has great concepts like `tree-shaking` to decrease the size of the bundle but tree-shaking needs to the export method of modules were named exports.

As you aware of this note, consider your modules named exports before anything.
