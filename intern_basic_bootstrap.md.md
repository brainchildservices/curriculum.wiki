# Bootstrap


Bootstrap is a free and open-source CSS framework directed at responsive, mobile-first front-end web development. It contains CSS- and JavaScript-based design templates for typography, forms, buttons, navigation, and other interface components.

There are multiple ways to customize Bootstrap. Your best path can depend on your project, the complexity of your build tools, the version of Bootstrap you’re using, browser support, and more.

### Precompiled Bootstrap

Once downloaded, unzip the compressed folder and you’ll see something like this:

	bootstrap/
	├── css/
	│   ├── bootstrap-grid.css
	│   ├── bootstrap-grid.css.map
	│   ├── bootstrap-grid.min.css
	│   ├── bootstrap-grid.min.css.map
	│   ├── bootstrap-grid.rtl.css
	│   ├── bootstrap-grid.rtl.css.map
	│   ├── bootstrap-grid.rtl.min.css
	│   ├── bootstrap-grid.rtl.min.css.map
	│   ├── bootstrap-reboot.css
	│   ├── bootstrap-reboot.css.map
	│   ├── bootstrap-reboot.min.css
	│   ├── bootstrap-reboot.min.css.map
	│   ├── bootstrap-reboot.rtl.css
	│   ├── bootstrap-reboot.rtl.css.map
	│   ├── bootstrap-reboot.rtl.min.css
	│   ├── bootstrap-reboot.rtl.min.css.map
	│   ├── bootstrap-utilities.css
	│   ├── bootstrap-utilities.css.map
	│   ├── bootstrap-utilities.min.css
	│   ├── bootstrap-utilities.min.css.map
	│   ├── bootstrap-utilities.rtl.css
	│   ├── bootstrap-utilities.rtl.css.map
	│   ├── bootstrap-utilities.rtl.min.css
	│   ├── bootstrap-utilities.rtl.min.css.map
	│   ├── bootstrap.css
	│   ├── bootstrap.css.map
	│   ├── bootstrap.min.css
	│   ├── bootstrap.min.css.map
	│   ├── bootstrap.rtl.css
	│   ├── bootstrap.rtl.css.map
	│   ├── bootstrap.rtl.min.css
	│   └── bootstrap.rtl.min.css.map
	└── js/
	    ├── bootstrap.bundle.js
	    ├── bootstrap.bundle.js.map
	    ├── bootstrap.bundle.min.js
	    ├── bootstrap.bundle.min.js.map
	    ├── bootstrap.esm.js
	    ├── bootstrap.esm.js.map
	    ├── bootstrap.esm.min.js
	    ├── bootstrap.esm.min.js.map
	    ├── bootstrap.js
	    ├── bootstrap.js.map
	    ├── bootstrap.min.js
	    └── bootstrap.min.js.map

## Colors
Bootstrap is supported by an extensive color system that themes our styles and components. This enables more comprehensive customization and extension for any project.

Form More Check [Check Bootstrap Colors](https://getbootstrap.com/docs/5.0/customize/color/)

## Breakpoints
Breakpoints are customizable widths that determine how your responsive layout behaves across device or viewport sizes in Bootstrap

### Core concepts

* **Breakpoints are the building blocks of responsive design.** Use them to control when your layout can be adapted at a particular viewport or device size.
* **Use media queries to architect your CSS by breakpoint.** Media queries are a feature of CSS that allow you to conditionally apply styles based on a set of browser and operating system parameters. We most commonly use `min-width` in our media queries.
* **Mobile first, responsive design is the goal.** Bootstrap’s CSS aims to apply the bare minimum of styles to make a layout work at the smallest breakpoint, and then layers on styles to adjust that design for larger devices. This optimizes your CSS, improves rendering time, and provides a great experience for your visitors.

Find More Available breakpoints at [Bootstrap Breakpoints](https://getbootstrap.com/docs/5.0/layout/breakpoints/#available-breakpoints)

## Containers

Containers are a fundamental building block of Bootstrap that contain, pad, and align your content within a given device or viewport.

### How they work

Containers are the most basic layout element in Bootstrap and are required when using our default grid system. Containers are used to contain, pad, and (sometimes) center the content within them. While containers can be nested, most layouts do not require a nested container.

Bootstrap comes with three different containers:

* `.container,` which sets a `max-width` at each responsive breakpoint
* `.container-fluid`, which is `width: 100%` at all breakpoints
* `.container-{breakpoint}`, which is `width: 100%` until the specified breakpoint

The table below illustrates how each container’s max-width compares to the original .container and .container-fluid across each breakpoint.

See them in action and compare them in our [Grid Example](https://getbootstrap.com/docs/5.0/examples/grid/#containers).

To know more about `.Container` Visit:- [Bootstrap Container](https://getbootstrap.com/docs/5.0/layout/containers/)

## Grid system

Bootstrap’s grid system uses a series of containers, rows, and columns to layout and align content. It’s built with flexbox and is fully responsive. Below is an example and an in-depth explanation for how the grid system comes together.

![image](https://user-images.githubusercontent.com/67912894/121673476-88ac5080-cace-11eb-9799-a59468eee1c5.png)

     <div class="container">
       <div class="row">
         <div class="col">
           Column
         </div>
         <div class="col">
           Column
         </div>
         <div class="col">
           Column
         </div>
       </div>
     </div>

The above example creates three equal-width columns across all devices and viewports using our predefined grid classes. Those columns are centered in the page with the parent .container.

### How it works

Breaking it down, here’s how the grid system comes together:

* **Our grid supports six responsive breakpoints.** Breakpoints are based on `min-width` media queries, meaning they affect that breakpoint and all those above it (e.g., `.col-sm-4` applies to `sm, md, lg, xl`, and `xxl`). This means you can control container and column sizing and behavior by each breakpoint.
* **Containers center and horizontally pad your content.** Use `.container` for a responsive pixel width, `.container-fluid` for `width: 100%` across all viewports and devices, or a responsive container (e.g., `.container-md`) for a combination of fluid and pixel widths.
* **Rows are wrappers for columns.** Each column has horizontal padding (called a gutter) for controlling the space between them. This padding is then counteracted on the rows with negative margins to ensure the content in your columns is visually aligned down the left side. Rows also support modifier classes to uniformly apply column sizing and gutter classes to change the spacing of your content.
* **Columns are incredibly flexible.** There are 12 template columns available per row, allowing you to create different combinations of elements that span any number of columns. Column classes indicate the number of template columns to span (e.g., `col-4` spans four). `widths` are set in percentages so you always have the same relative sizing.
* **Gutters are also responsive and customizable.** Gutter classes are available across all breakpoints, with all the same sizes as our margin and padding spacing. Change horizontal gutters with `.gx-*` classes, vertical gutters with `.gy-*`, or all gutters with `.g-*` classes. `.g-0` is also available to remove gutters.
* Sass variables, maps, and mixins power the grid. If you don’t want to use the predefined grid classes in Bootstrap, you can use our grid’s source Sass to create your own with more semantic markup. We also include some CSS custom properties to consume these Sass variables for even greater flexibility for you.

### Grid options
Bootstrap’s grid system can adapt across all six default breakpoints, and any breakpoints you customize. The six default grid tiers are as follow:

Extra small (xs)
Small (sm)
Medium (md)
Large (lg)
Extra large (xl)
Extra extra large (xxl)
As noted above, each of these breakpoints have their own container, unique class prefix, and modifiers. Here’s how the grid changes across these breakpoints:

![image](https://user-images.githubusercontent.com/67912894/121674211-61a24e80-cacf-11eb-86e9-6a2a04bbac65.png)

For More Visit:- [Bootstrap Grid System](https://getbootstrap.com/docs/5.0/layout/grid/#auto-layout-columns)
