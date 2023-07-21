ngClass, by Angular documentation is a built-in attribute directive that listens to and modifies other HTML element's behaviour.
This directive is quite powerful, allowing us to style our HTML elements dynamically. Usually, we use ngClass for our conditional logic. 
Under the hood is using class global attribute and class-name for an HTML element, where we can apply our logic. 

Common user scenarios
Conditional Styling:
We can dynamically apply different CSS classes based on our conditional logic. A good example is changing the colour of the button element whether is disabled or active, which gives your application responsive touch.

`<button [ngClass]="{ 'active-btn': isActive, 'disabled-btn': isDisabled }" 
         [disabled]="isDisabled">
         Click Me
</button>
`