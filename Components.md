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
The classNames array property is an example of a concatenated property.  The values supplied in this component will be added to the class names already present in the superclass Ember.Component (and in Ember.Component's superclass, Ember.View).

```