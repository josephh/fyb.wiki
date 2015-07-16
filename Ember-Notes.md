## Commands 
MVC.  Ember doesn't provide a 'model' layer, although Ember Data will eventually be the _de facto_ standard.  No persistence layer (yet).  
Get the thing installed:
1. Get Node.js
2. Install the CLI tools: `npm install -g ember-cli`
### Modules
Ember CLI uses esperanto which allows us to use the module definition syntax of the next version of JavaScript, ECMAScript 6 (ES6, for short). These modules are transpiled to ES5 so they can be run in browsers of today that do not yet support ES6.
### Creating the app
1. Start a new application: `ember new myapp`
2. Create a controller (_wired up_ by a route): `ember generate controller mycontroller`.  This will create unit tests as well.

