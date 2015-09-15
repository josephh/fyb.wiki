Are modular and reusable; things like configuration must be part of initialisation, including specifying the name of actions that should be invoked on use of the component.
A generator is available in ember-cli for use, e.g. `ember generate component star-rating`.
## Component styling
Using the following code example for illustration,
```js
import Ember from 'ember';

export default Ember.Component.extend({
 tagName: 'div',
 classNames: ['rating-panel'],
 rating: 0,
 maxRating: 5,
 item: null,
 setAction: ''
});
```
The classNames array property is an example of a concatenated property.  The values supplied in this component will be added to the class names already present in the superclass Ember.Component (and in Ember.Component's superclass, Ember.View).
## Component look-up
Using the following code snippet as an example
```html
<!-- app/templates/components/star-rating.hbs -->
{{#each star in stars}}
  <span {{bind-attr class=":star-rating :glyphicon star.full:glyphicon-
star:glyphicon-star-empty"}}
    {{action "set" star.rating}}>
</span>
{{/each}}
```
By convention, a `star-rating` used in a template will be looked up as component:star-rating. Having the code of the component in app/components/star-rating.js creates a module that will be found by that name, so no further wiring up is necessary. Component names *must* have a dash in their name to prevent possible future clashes with HTML tag names.

It is also important to know that passed-in values that are unquoted will establish a binding between the property from the context and the property of the component. Above, the rating of the component is assigned song.rating (which is the rating of the song) and a two-way binding is created between the two. 

In Ember templates, only properties can be rendered; results of function calls can not. In the preceding chapters, we rendered
properties of the model objects backing the templates, like the name of the band, or the title of the song.
e.g.

stars: function() {
 ...
 return fullStars.concat(emptyStars);
  }.property('rating', 'maxRating')
  ...

## Actions (don't use the controller!)
An action launched from inside a component acts differently: it looks up that action on the component itself, instead of the "controller, then current route, then active routes" path we saw in the previous chapter.
To avoid limiting a component's reusability, rather than handling an action in the component itself, and, for example, using property names directly, we instead send the information to the application, so that it can process the event as it sees fit.
```js
...
}  
 }
  actions: {
  set: function(newRating) { this.sendAction('setAction', {
    item: this.get('item'),
    rating: newRating
  });```   