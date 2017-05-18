A detailed description of how webpack works and how to write a config is outside the scope of this wiki, but the following resources may be helpful:
- https://medium.com/@housecor/browserify-vs-webpack-b3d7ca08a0a9
- https://webpack.js.org/concepts/

Lit-BAMF uses webpack for building JavaScript and Sass files. Additionally there are two ways to run webpack to speed up development.

#### 1. updating the git repository

`webpack` will build and minimize files and place them into the local public folder. It is recommended you do this before making a git commit.

#### 2. local development 

when the `NODE_ENV` environment variable is set to `debug` webpack will build files and place them directly in the '$HOME/.lit/litbamf' data directory. These files will also not be minimized to make debugging easier. Additionally when `webpack` or `webpack --watch` is first run (not on rebuilds!) it will initialize the data directory by copying the entire public folder over. This is useful for updating images or the index.html file.

It is recommended to run the command `NODE_ENV=debug webpack --watch` to automatically rebuild files when they change and place them in the production directory.