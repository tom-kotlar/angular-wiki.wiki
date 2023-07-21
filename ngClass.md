ngClass, by Angular documentation is a built-in attribute directive that listens to and modifies other HTML element's behaviour.
This directive is quite powerful, allowing us to style our HTML elements dynamically. Usually, we use ngClass for our conditional logic. 
Under the hood is using class global attribute and class-name for an HTML element, where we can apply our logic. 

Object Literal:
You can pass an object literal to ngClass, where the keys represent the CSS class names, and the values are expressions that determine whether the class should be applied. For example:
html
Copy code
<div [ngClass]="{ 'active': isActive, 'disabled': isDisabled, 'highlight': shouldHighlight }">Content goes here</div>
Array of Class Names:
ngClass also allows you to pass an array of class names as a parameter. This is useful when you need to apply multiple classes based on different conditions or dynamic data. For example:
html
Copy code
<div [ngClass]="[isActive ? 'active' : 'inactive', isLarge ? 'big' : 'small']">Content goes here</div>
Expression Evaluation:
The directive evaluates expressions that return either a string representing a single class name or an array of class names. This flexibility enables you to craft complex styling logic without sacrificing readability.

### Common user scenarios
**Conditional Styling:**
We can dynamically apply different CSS classes based on our conditional logic. 
A good example is changing the colour of the button element whether is disabled or active, commonly we can use it for the form, where we want the form to be sent by the user just once. The conditional styling gives your application responsive touch.

```
<button  (click)="toggleDisabled()"
         [ngClass]="{ 'active-btn': isActive, 'disabled-btn': isDisabled }"
         [disabled]="isDisabled">
        Sent
</button>
```

Now, whenever the button is clicked, the toggleDisabled() function will be executed, toggling the value of isDisabled.

As a result, the button will become enabled or disabled based on the updated value of isDisabled, and the corresponding styles (active or disabled) will be applied, thanks to the ngClass directive and the CSS styles


**Iterating Over Object Properties:**

ngClass goes beyond just toggling classes. It also enables you to iterate over object properties to conditionally apply your styles. This can be very handy when you are working with data-driven apps or displaying dynamic content

```
marvelHeroes = [
{ id: 1, name: 'Spider-Man', type: 'hero', strength: 80, canFly: false },
    { id: 2, name: 'Black Widow', type: 'hero', strength: 85, canFly: false },
    { id: 3, name: 'Captain Marvel', type: 'hero', strength: 95, canFly: true },
    { id: 4, name: 'Thor', type: 'hero', strength: 90, canFly: true },
    { id: 5, name: 'Loki', type: 'villain', strength: 70, canFly: false },
  ];

```

```
<div class="container">
  <div *ngFor="let hero of marvelHeroes" [ngClass]="['hero_card', 'highlight_' + hero.type]" [ngSwitch]="hero.type">
    <span>{{ hero.name }}</span>
    <span>Strength: {{ hero.strength }}</span>
  </div>
</div>
```
```
.highlight-hero {
  background-color: #4caf50;
  color: #ffffff;
}

.highlight-villain {
  background-color: #ff4d4d;
  color: #ffffff;
}

```

We use the [ngSwitch] directive to evaluate the hero.type property. Based on the type ('hero' or 'villain'), the ngSwitch directive will apply the correct highlight class to the hero card.


**Combining Classes:**
ngClass allows you to combine multiple classes with ease. You can use it to toggle classes individually or combine them to create powerful compound styles. This consolidation of classes results in cleaner and more maintainable HTML templates.



```
<div class="container">
  <div *ngFor="let hero of marvelHeroes" [ngClass]="['hero_card', 'highlight_' + hero.type, hero.canFly ? 'fly' : 'no-fly']">
    <span>{{ hero.name }}</span>
    <span>Strength: {{ hero.strength }}</span>
  </div>
</div>
```

```
.fly {
  background-color: #4caf50;
  color: #ffffff;
}

.no-fly {
  background-color: #ff4d4d;
  color: #ffffff;
}
```

The hero cards will be highlighted with green for heroes who can fly and red for heroes who cannot, based on the canFly property.

You've unlocked the true potential of the ngClass directive, allowing you to wield the power of dynamic styling like never before. From conditional styling and object iteration, ngClass empowers you to create visually stunning and highly interactive web applications




