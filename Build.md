## Build and Dependency management
`bower.json` specifies front-end dependencies (back-end equivalent is npm's package.json) required by the application - these will be built into vendor.js.  Note bower.json and package.json don't strictly work the same, in terms of folder structure.
`blueprint/appName/index.js` specifies 3rd-party dependencies, transient dependencies are resolved automatically by the framework.
`/index.js` is where the dependencies that should be loaded for use by that app are specified. 
 