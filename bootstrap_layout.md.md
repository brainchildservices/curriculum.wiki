### Slide 1

# Bootstrap Containers

### Slide 2

## what is containers in BootStrap?
   * In Bootstrap, container is used to set the content's margins dealing with the responsive behaviors of your layout. It contains the row elements and the row elements are the container of columns (known as grid system). The container class is used to create boxed content.


## why using containers?
  * Containers are the most basic layout element in Bootstrap and are required when using our default grid system.
  * Containers are used to contain, pad, and (sometimes) center the content within them.
  * While containers can be nested, most layouts do not require a nested container.

### Slide 3

## How using containers?

There are two container classes in Bootstrap:

  * Container

    The `.container` class provides a responsive fixed width container

  * Container-fluid

    The `.container-fluid` class provides a full width container, spanning the entire width of the viewport

![image](https://user-images.githubusercontent.com/67912894/123629385-ddbbc680-d831-11eb-80d1-40571dfddd05.png)

### Slide 4

## Different ways containers can be used(changes can be done)

* Container Padding

By default, containers have 15px left and right padding, with no top or bottom padding. Therefore, we often use spacing utilities, such as extra padding and margins to make them look even better. For example, .`pt-3` means "add a top `padding` of `16px`":

Example:- 

`<div class="container pt-3"></div>`

![image](https://user-images.githubusercontent.com/67912894/123630324-055f5e80-d833-11eb-9dab-0a01c31a3c3b.png)

### Slide 5

## Syntax(right and wrong syntax with explanation)

### Correct Syntax

      <div class="container pt-3">
        <h1>My First Bootstrap Page</h1>
        <p>This container has a top padding of 16 pixels (.pt-3).</p>
        <p>Try to Add/remove the pt-3 class to see the difference.</p>
      </div>

### Wrong Syntax 

Wrong Syntax-1

      <div "container pt-3">
        <h1>My First Bootstrap Page</h1>
        <p>This container has a top padding of 16 pixels (.pt-3).</p>
        <p>Try to Add/remove the pt-3 class to see the difference.</p>
      </div>

Wrong Syntax-2

      <div class=container pt-3>
        <h1>My First Bootstrap Page</h1>
        <p>This container has a top padding of 16 pixels (.pt-3).</p>
        <p>Try to Add/remove the pt-3 class to see the difference.</p>
      </div>

### Slide 6

## Complicated exercises (let trainees solve it)

* Create a simple webpage using container.
* Create a simple webpage using container-fluid.
      
### Slide 7
     
## Bootstrap GridSystem
 
## what is Grid System in BootStrap?

  * Bootstrap's grid system allows up to 12 columns across the page.

## why using Grid System?
  * The Bootstrap Grid System is used for layout, specifically Responsive Layouts.
  * how it works is vital to understanding Bootstrap.
  * The Grid is made up of groupings of Rows & Columns inside 1 or more Containers.
  * The Bootstrap Grid can be used alone, without the Bootstrap JavaScript and other CSS Components.

### Slide 8

## How using Grid System?
* If you do not want to use all 12 columns individually, you can group the columns together to create wider columns.
* The grid system is responsive, and the columns will re-arrange automatically depending on the screen size.
* Make sure that the sum adds up to 12 or fewer (it is not required that you use all 12 available columns).

## Different Grid System(with example)
   * Bootstrap Grid has five classes :
     * .`col`- (extra small devices - screen width less than 576px)
     * .`col-sm`- (small devices - screen width equal to or greater than 576px)
     * .`col-md`- (medium devices - screen width equal to or greater than 768px)
     * .`col-lg`- (large devices - screen width equal to or greater than 992px)
     * .`col-xl`- (xlarge devices - screen width equal to or greater than 1200px)

### Slide 9

## syntax(right and wrong syntax with explanation)

### Right Syntax 1

    <div class="row">
      <div class="col-sm-6" style="background-color:yellow;">50%</div>
      <div class="col-sm-6" style="background-color:orange;">50%</div>
    </div>

### Right Syntax 2

    <div class="row">
      <div class="col-sm-4" style="background-color:yellow;">33.33%</div>
      <div class="col-sm-4" style="background-color:orange;">33.33%</div>
      <div class="col-sm-4" style="background-color:yellow;">33.33%</div>
    </div>

### Slide 9 - Downwards

### Wrong Syntax 1

    <div class="row">
      <div class="col-sm-6" style="background-color:yellow;">33.33%</div>
      <div class="col-sm-6" style="background-color:orange;">33.33%</div>
      <div class="col-sm-6" style="background-color:yellow;">33.33%</div>
    </div>

### Wrong Syntax 2

    <div class="row">
      <div class=col-sm-4 style="background-color:yellow;">33.33%</div>
      <div class=col-sm-4 style="background-color:orange;">33.33%</div>
      <div class=col-sm-4 style="background-color:yellow;">33.33%</div>
    </div>

## Grid options

While Bootstrap uses ems or rems for defining most sizes, pxs are used for grid breakpoints and container widths. This is because the viewport width is in pixels and does not change with the font size.

See how aspects of the Bootstrap grid system work across multiple devices with a handy table.

![image](https://user-images.githubusercontent.com/67912894/123631552-81a67180-d834-11eb-858a-7394143ad1b0.png)

## complicated excercises(let trainess solve it)

* Create a 3*3 grid webpage
* Use all grid classes
* Use a background image 
* Use container or container-fluid