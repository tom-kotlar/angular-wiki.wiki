ngClass, by Angular documentation is a built-in attribute directive that listens to and modifies other HTML element's behaviour.
This directive is quite powerful, allowing us to style our HTML elements dynamically. Usually, we use ngClass for our conditional logic. 
Under the hood is using class global attribute and class-name for an HTML element, where we can apply our logic. 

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
    { id: 1, name: 'Spider-Man', type: 'hero', strength: 80 },
    { id: 2, name: 'Black Widow', type: 'hero', strength: 70 },
    { id: 3, name: 'Captain Marvel', type: 'hero', strength: 95 },
    { id: 4, name: 'Thor', type: 'hero', strength: 90 },
    { id: 5, name: 'Loki', type: 'villain', strength: 70 },
   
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





