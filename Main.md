Convention is to name files that export a class in uppercase and other files in lowercase. Each of the exported classes are detailed via the links in the sidebar. Each page has it's own class as well as components of Lit-BAMF that need to be accessed by multiple pages.

It's important to note that a feature of webpack is recursive file loading. Even though only main.js is included in the webpack config, all the files in the js folder eventually get bundled as they are ultimately imported by main.js.

As specified in the webpack.config.js file the entry to Lit-BAMF is the file `main.js` so this is the first file that's loaded when a user opens Lit-BAMF. Depending on the url path the user is redirected to the appropriate page. Unless they specifically request the [Legacy](https://github.com/Firescar96/lit/wiki/Legacy) or [Channels](https://github.com/Firescar96/lit/wiki/Channels) page, they are by default sent to the [Overview](https://github.com/Firescar96/lit/wiki/Overview) page.
