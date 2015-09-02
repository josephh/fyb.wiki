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