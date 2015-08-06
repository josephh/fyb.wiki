## General 
### Model Layer
MVC.  Ember doesn't provide a 'model' layer, although Ember Data will eventually be the _de facto_ standard.  No persistence layer (yet).  
### Modules
Ember CLI uses esperanto which allows us to use the module definition syntax of the next version of JavaScript, ECMAScript 6 (ES6, for short). These modules are transpiled to ES5 so they can be run in browsers of today that do not yet support ES6.
## Getting Started
### Development tooling - ember-cli
Get the ember-cli (the 'EDK'!) installed:
1. Get Node.js
2. Install the ember-cli tool: `npm install -g ember-cli`

### Create a new app
1. Generate skeleton for a new application: `ember new myapp`
2. Create a controller (_wired up_ by a route): `ember generate controller mycontroller`.  This will create unit tests as well.

## Ember build
Ember bundles all js and css and names it after the project, e.g. fyb.js.  Vendor.js and vendor.css bundle up 3rd party scripts and style sheets.
## ~~Broccoli~~ **ember-cli-build.js** 
~~Broccoli is the build tool, its config lives in Brocfile.js~~

To include a dependency, either,

1. ~~Explicitly import the needed dependency via brocfile.js~~
    - add (and fetch) the required dependency: client-side dependencies go in bower.json (npm is used for server-side).
    - `bower install --save bootstrap` (the --save switch fetches/installs the dependency, copies it into /myapp/bower_components and also adds it to bower.json).  Bower expects the pwd to contain the bower.json file for the update.  `Note`, the bootstrap css ended up at path `/Users/joe/bgas/emberjs/fyb_gui/bower_components/bootstrap/dist/css.`
    - add entry to Brocfile.js.   E.g. app.import('bower_components/path/to/some/css');
    - server needs restart (i.e. `ember serve`)
    - then edit the template markup
1. ~~Use an ember add-on~~ **The ember-cli-bootstrap add-on didn't work.  It produces error messages (seen with the ember inspector browser plugin) such as**
```html
 "Cannot call 'compile' without the template compiler loaded"
```
1. **Include Bootstrap by**
    - adding the asset into the bower front end dependencies, e.g. `bower install bootstrap --save
    - before then editing ember-cli-build.js toadd `app.import('bower_components/bootstrap/dist/css/bootstrap.css');
### Ember addons are **npm** packages that, when installed, create an Ember CLI generator. Generators can then be run by ember generate <name>.  That's how the (ember generate controller...) command works.

## Routes
Routes are defined in **app/router.js**  Router.js references (via the module spec) **config/environment.js**, which has a `locationType` property.  `locationType` may be" `history`, `hash`, `none` and `auto`.  These different types drive how the current route will be used by browser navigation.  `history` uses history.pushState and replaceState etc.  `hash` uses the hashchange event in the browser and the '#' part of a URL.  `none` does nothing and is useful for testing as well as updating a URL during user interaction with an app is unwanted.  `auto` tries the strategies in order to see if the browser supports them: history, hash, then none. 

### Generate a route
```js
ember generate route cars
 ``` 
Running the route command (and invoking an ember add-on) will result in 
1. Entries in the Router.map(...) function in **router.js**.
1. A new empty route module for each route.
1. A new template for each route.
 
### How the router works
1. The router starts by entering the application template first (in our case currently application.hbs).  The application route is therefore the appropriate place to put application-wide logic, such as choice of language, or loading site wide common data. 
1. A subroute renders its content into the main outlet defined by their parent template.
1. The **link-to** helper is the way ember controls routing.