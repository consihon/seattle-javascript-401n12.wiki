# webpack concepts
- Webpack is a static module bundler for modern javascript applications
- it creates bundles based on dependencies, starting with index.js
- we tell the bundle what to be named and where to be saved with a portion of code that looks like this:

const path = require('path');

module.exports = {
  entry: './path/to/my/entry/file.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'my-first-webpack.bundle.js'
  }
};

- webpacks require loaders to read files other than JS and JSON 
- plugins can be leveraged to perform a wider range of tasks like bundle optimization, asset management and injection of environment variables.
- By setting the mode parameter to either development, production or none, you can enable webpack's built-in optimizations that correspond to each environment. The default value is production.


# configuration
- to change settings about where your webpack makes an entry point, a webpack.config.js file may be necessary
- you can create a config with npx webpack-cli init

