Where a (handlebars) template uses something like the following input helper,
```html
 <div class="list-group-item">
      {{input type="text" class="new-band" placeholder="New band"
value=name}}
      <button class="new-band-button" {{action
"createBand"}}>Add</button>
    </div>
```
then the template will create a text field whose value is bound to properties defined in the controller.  In the above example *value=name* specifies that it is the *name* property, that is to be used (for a two-way binding).  

## Action Handlers
When an event fires (e.g. a user clicks on a button on the web page) the action will be triggered,

1. first on the corresponding controller, 
1. then on the current route,
1. and finally bubble up the active routes, ending in the application route. 

Action handlers reside in an actions hash and the name of the method has to match the name used in the template. 