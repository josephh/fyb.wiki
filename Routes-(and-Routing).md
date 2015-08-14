
## Routes
Routes are defined in **app/router.js**.  
**Router.js** imports **config/environment.js** and reads its  `locationType` property routing resolver 'strategy'.  `locationType` may be" `history`, `hash`, `none` and `auto`.  These different types drive how the current route will be used by browser navigation.  `history` uses *history.pushState* and *replaceState* etc.  `hash` uses the *hashchange* event in the browser and the '#' part of a URL.  `none` does nothing and is useful for testing as well as updating a URL during user interaction with an app is unwanted.  `auto` tries the strategies in order to see if the browser supports them: `history`, `hash`, then `none`. 

### Generate a route
```js
ember generate route cars
 ``` 
Running the route command (and invoking an ember add-on) will result in 
1. Entries in the *Router.map* function in **router.js**.
1. A new empty route module for each route.
1. A new template for each route.
 
### How the router works
1. All routes are children of the application route, and consequently the application template (in our case the handlebars file **application.hbs**) defines where dynamic content can be rendered and only specifies markup that is the same, at least structurally, across the whole application.  As such, the application route is the appropriate place to put application-wide logic, such as choice of language, or loading site wide common data. 
1. A **subroute** renders its content into the main outlet defined by their parent template.
1. The **link-to** helper is the way ember controls routing in templates.

The route (which extends the *Ember.Route* class) has a single function called *model*. When the router enters that route, it calls this *model* function and its return value gets set as the model property of the corresponding controller (this happens behind the scenes).

## Nested Routes
Routes can be served through any combination of tree-walking, given the nesting of routes in a route script.  
A dynamic route is created using the ember add-on and including a ':' option, e.g. `ember generate route entry --type=resource --path=':slug'` 

When a route is defined with a function as its second argument, an implicit index route is generated below it (for example, entry.index above) which gets activated when the user navigates to the path of the route. (/entry).
### Routing Mechanics
1. implicit application route is entered
1. Ember.Route object has one method `model`. On entering a route the model method is called, e.g. 
```js
// app/routes/bands.js
export default Ember.Route.extend({ model: function() {
return bands;
}
});
```
1. dynamic route element gets passed as a parameter to the Route object's (overridden) model function
1. the Route object's modelFor('routeName') method allows a previously used route's model to be looked up from the map and used.
1. To use a dynamic part of the url (a slug) we need to define the property and behaviour that models the dynamic value - by adding a property and a slug method that uses that property, to the object extending *Ember.Object*.  We then specify that the property is a computed property by calling the method '.property(~dependent keys~)' on that slug method.  If the value poitned to by a dependent key changes, the CP is considered stale and so subsequent calls to the function that .(property) is a method of (since functions are objects) is run again.