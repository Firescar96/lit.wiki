### Lit Browser Actuated Multifunctionality
This is a guide to the structure of Lit-BAMF to aid current and future developers in making contributions.

#### Overall file structure

- _client/_ contains all the source files that need to be processed by webpack before they can be read by the browser
  - _js/_ contains all the javascript source files
  - _sass/_ contains all the styling source files
- _public/_ contains any files that do not need processing by webpack can go here
  - _images/_ every `<image>` in this folder will be accessible at the path `/images/<image>`
  - _js/_ webpack places a single file, `main.js`, in this directory containing all the compiled, minimized, and bundled javascript code
  - _style/_ webpack places a single file, `main.css`, in this directory containing all the minimized css styles
  - _index.html_ imports the bundled js and css files from the local server; it also imports other necessary web frameworks such as Reactjs via cdn
- _.eslintrc_ this is a fairly comprehensive javascript styling guide, most editors that support linting will automatically find and read this file
- _.gitignore_ self explanatory
- _package.json_ this should be familiar to any javascript developer, it includes packages necessary for building Lit-BAMF
- _server.go_ most page routing happens client side so excluding paths prefixed with `ws`, `images`, `js`, and `style` the server simply responds with the index.html
- _webpack.config.js_ this configuration specifies how to build the js and sass files

Although Lit has the capability to support multiple blockchains, Lit-BAMF currently only supports the Bitcoin Testnet4.