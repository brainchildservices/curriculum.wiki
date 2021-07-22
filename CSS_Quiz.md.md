## Browser Developer Toolbar introduction

1. _**what is developer toolbar?**_
   * A: Developer Tools is a set of web developer tools built into the browser. You can use them to examine, edit, and debug HTML, CSS, and JavaScript.

1. **_is it possible to use Developer toolbar in Every browser?_**
   * A: Yes

2. **_Explain how to Access Developer Toolbar?_**
   * A: There are 3 ways to access developer toolbar
        1. by clicking F12

        2. ctrl+ shift + I

        3. right-click on the web page and click on the Inspect option.

3. **_How to Use Developer toolbar for Website Diagnosis?_**
   * A: DevTools offer several ways to tweak and troubleshoot a webpage.
        1. you can see how your website look in Mobile view, also you can change the CSS properties, without affecting the original file. Developer toolbar will allow you to Access the Source Files of a Webpage.

4. **_Explain how to Perform Live Edits to a Webpage?_**
   * A: Once you switch to the developer tools, you can edit a website's HTML content by clicking on the Elements option. Then, right-click on any point you want to apply changes to within the code editor and select Edit as HTML.

5. **_What is Devtools Console?_**
   * A: By default, the console reports any JavaScript issues on your website. You can find the console at the lower part of the DevTools or access it by clicking on the Console option at the top of the Chrome DevTools window.

7. **_How to Audit Your Website with DevTools Console?_** 
   * A: Chrome DevTools has a feature that lets you check the overall performance of your website based on specific parameters. To access that feature, select the Lighthouse option at the top of the DevTools window. 

## CSS Revision

1. **_What is `CSS Selector`? Why use it? _**
   * A: CSS selectors are used to "find" (or select) the HTML elements you want to style.

1. **_How to use `CSS Element selector` with an example?_**
   * The id selector uses the id attribute of an HTML element to select a specific element.

1. **_How to use `CSS ID Selector`?_**
   * A: The id of an element is unique within a page, so the id selector is used to select one unique element!, To select an element with a specific id, write a hash (#) character, followed by the id of the element.

1. **_what is the use of `CSS CLASS SELECTOR`? _**
   * A: The class selector selects HTML elements with a specific class attribute. To select elements with a specific class, write a period (.) character, followed by the class name.

1. **_is it possible to refer more than one class in a single element?_**
   * A: HTML elements can also refer to more than one class, Example `<p class="center large">`

1. **_What is `CSS UNIVERSAL SELECTOR`?_**
   * A: The universal selector (*) selects all HTML elements on the page.

1. **_what is the use of `CSS COLOR`?_**
   * A: The `color CSS` data type represents a color in the sRGB color space.

1. **_how to use CSS Color?_**
   * A: Using a keyword (such as blue or transparent), The color keywords all represent plain, solid colors, without transparency. The RGB color model defines a given color according to its red, green, and blue components.

1. **_which component represents the color's transparency ?_**
   * A: An optional alpha component 

1. **_The HSL color model defines a given color according to, which components?_**
   * A: it defines a given color according to its hue, saturation, and lightness components. An optional alpha component represents the color's transparency.

1. **_Explain CSS POSITION?_**
   * A: The position property can help you manipulate the location of an element

1. **_how many values for a position property?_**
   * A: There are six values for the position property: `static, relative, absolute, fixed, sticky (experimental), inherit`

1. **_What is CSS Fonts?_**
   * A: The font-family property should hold several font names as a "fallback" system, to ensure maximum compatibility between browsers/operating systems. The font names should be separated with comma.

1. **_What is CSS ALIGNMENT?_**
   * A: The text-align property is used to set the horizontal alignment of a text. A text can be left or right aligned, centered, or justified.

1. **_what is vertical-align?_**
   * A: The vertical-align property sets the vertical alignment of an element.

## CSS Images

1. **_What is `border-radius` Property in CSS?_**
   * A: `border-radius` help us to set a border. we can create rounded borders using border-radius property. This property allows you to add rounded corners to elements! 

1. **_This property can have from one to four values, which are they?_**
   * A: 15px 50px 30px 5px; (first value applies to top-left corner, second value applies to top-right corner, third value applies to bottom-right corner, and fourth value applies to bottom-left corner)

## Float

1. **_What is `float` Property?_**
   * A: The float property is used for positioning and formatting content e.g. let an image float left to the text in a container.

1. **_The float property can have one of the following values, which are they?_**
   * A: `left`, `right`, `none`, `inherit`

1. **_What is the use of Float Next To Each Other?_**
   * A: Normally div elements will be displayed on top of each other. However, if we use float: left we can let elements float next to each other:

## CSS BOX MODEL

1. **_What is a CSS box model?_**
   * A: CSS box model is a container which contains multiple properties including borders, margin, padding and the content itself. The web browser renders every element as a rectangular box according to the CSS box model.

1. **_What is Border Area?_**
   * A: It is the area between the box’s padding and margin. Its dimensions are given by the width and height of border.

1. **_What is Margin Area?_**
   * This area consists of space between border and margin. The dimensions of Margin area are the margin-box width and the margin-box height. Margins are used to create space around elements, outside of any defined borders.

1. **_What is Padding Area?_**
   * A: It includes the element’s padding. This area is actually the space around the content area and within the border box. Its dimensions are given by the width of the padding-box and the height of the padding-box.

1. **_What are the 4 Different Padding Properties?_**
   * A: `padding-top`, `padding-right`, `padding-bottom`, `padding-left`.
