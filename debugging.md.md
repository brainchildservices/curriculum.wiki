## Slide 1

# Debug JavaScript
  
## Step 1: Reproduce the bug
     
 Finding a series of actions that consistently reproduces a bug is always the first step to debugging.

 1. Save the Demo file to your local drive [Demo.html](https://github.com/VishnuKulakkattu/VishnuKulakkattu/blob/main/jsdebug.html) and run it.

 1. Enter 5 in the Number 1 text box.

 1. Enter 1 in the Number 2 text box.

 1. Click Add Number `1` and Number `2`. The label below the button says `5 + 1 = 51`. The result should be `6`. This is the bug you're going to fix.

![image](https://user-images.githubusercontent.com/67912894/118928715-3eb5cc00-b961-11eb-9fdf-5003854af63a.png)

Figure 1. The result of 5 + 1 is 51. It should be 6.

***

## Slide 2

**Step 2: Get familiar with the Sources panel UI**

DevTools provides a lot of different tools for different tasks, such as changing CSS, profiling page load performance, and monitoring network requests. The Sources panel is where you debug JavaScript.

 * Open DevTools by pressing F12 or Control+Shift+I (Windows, Linux). This shortcut opens the Console panel. Command+Option+I on Mac

![image](https://user-images.githubusercontent.com/67912894/118929048-a1a76300-b961-11eb-9e9a-5f23a3647074.png)

 Figure 2. The Console panel

## Slide 3

 * Click the Sources tab.

![image](https://user-images.githubusercontent.com/67912894/118929348-06fb5400-b962-11eb-8e25-bfe0758494c2.png)

Figure 3. The Sources panel

## Slide 3 Downwards

 The Sources panel UI has 3 parts:

 ![image](https://user-images.githubusercontent.com/67912894/118929815-a02a6a80-b962-11eb-9c1d-3bbf740a98d6.png)

  Figure 4. The 3 parts of the Sources panel UI

      * The File Navigator pane. Every file that the page requests is listed here.
      * The Code Editor pane. After selecting a file in the File Navigator pane, the contents of that file are displayed here.
      * The JavaScript Debugging pane. Various tools for inspecting the page's JavaScript. If your DevTools window is wide, this pane is displayed to the 
      right of the Code Editor pane.

***

## Slide 4

  **Step 3: Pause the code with a breakpoint**

   A common method for debugging a problem like this is to insert a lot of console.log() statements into the code, in order to inspect values as the 
   script executes. For example:


      function updateLabel() {
        var addend1 = getNumber1();
        console.log('addend1:', addend1);
        var addend2 = getNumber2();
        console.log('addend2:', addend2);
        var sum = addend1 + addend2;
        console.log('sum:', sum);
        label.textContent = addend1 + ' + ' + addend2 + ' = ' + sum;
      }

## Slide 4 DownWards

  The `console.log()` method may get the job done, but breakpoints can get it done faster. A breakpoint lets you pause your code in the middle of its 
  execution, and examine all values at that moment in time. Breakpoints have a few advantages over the `console.log()` method:

  * With `console.log()`, you need to manually open the source code, find the relevant code, insert the `console.log()` statements, and then reload the 
    page in order to see the messages in the Console. With breakpoints, you can pause on the relevant code without even knowing how the code is 
    structured.
  * In your `console.log()` statements you need to explicitly specify each value that you want to inspect. With breakpoints, DevTools shows you the 
    values of all variables at that moment in time. Sometimes there are variables affecting your code that you're not even aware of.

## Slide 4 DownWards

  In short, breakpoints can help you find and fix bugs faster than the `console.log()` method.

  If you take a step back and think about how the app works, you can make an educated guess that the incorrect sum `(5 + 1 = 51)` gets computed in the 
  click event listener that's associated to the `Add Number 1 and Number 2` button. Therefore, you probably want to pause the code around the time that 
  the click listener executes. Event Listener Breakpoints let you do exactly that:
  
  * In the **JavaScript Debugging** pane, click **Event Listener Breakpoints** to expand the section. DevTools reveals a list of expandable event 
    categories, such as **Animation** and **Clipboard**.

  * Next to the **Mouse** event category, click **Expand** ![image](https://user-images.githubusercontent.com/67912894/118932938-3f049600-b966-11eb-8c64-c03a763c0282.png). DevTools reveals a list of mouse events, such as **click** and **mousedown**. Each event has a checkbox next to it.

  * Check the **click** checkbox. DevTools is now set up to automatically pause when `any click` event listener executes.

     ![image](https://user-images.githubusercontent.com/67912894/118931929-1c25b200-b965-11eb-86c6-85a24da454cc.png)

     Figure 5. The click checkbox is enabled

  * Back on the demo, click Add Number 1 and Number 2 again. DevTools pauses the demo and highlights a line of code in the Sources panel. DevTools should 
    be paused on this line of code:

        function onClick() {

      If you're paused on a different line of code, press Resume Script Execution ![image](https://user-images.githubusercontent.com/67912894/118933221-9276e400-b966-11eb-81fd-bf0ba9c4118b.png) until you're paused on the correct line.

***

## Slide 5

  **Step 4: Step through the code**

  One common cause of bugs is when a script executes in the wrong order. Stepping through your code enables you to walk through your code's execution, 
  one line at a time, and figure out exactly where it's executing in a different order than you expected. Try it now:

  * On the Sources panel of DevTools, click Step into next function call ![image](https://user-images.githubusercontent.com/67912894/118932814-154b6f00-b966-11eb-8523-8cce0edf84b4.png) to step through the execution of the onClick() function, one line at a time. DevTools highlights the following line of 
   code:

        if (inputsAreEmpty()) {

  * Click Step over next function call ![image](https://user-images.githubusercontent.com/67912894/118932633-df0def80-b965-11eb-9a44-fbd10b21acbd.png). 
    DevTools executes inputsAreEmpty() without stepping into it. Notice how DevTools skips a few lines of code. This is because inputsAreEmpty() 
    evaluated to false, so the if statement's block of code didn't execute.

***

## Slide 6

  **Step 5: Set a line-of-code breakpoint**

  Line-of-code breakpoints are the most common type of breakpoint. When you've got a specific line of code that you want to pause on, use a line-of-code 
  breakpoint:

  * Look at the last line of code in updateLabel():

       label.textContent = addend1 + ' + ' + addend2 + ' = ' + sum;

  * To the left of the code you can see the line number of this particular line of code, which is 32. Click on 32. DevTools puts a blue icon on top of 
    32. This means that there is a line-of-code breakpoint on this line. DevTools now always pauses before this line of code is executed.

  * Click Resume script execution Resume Script Execution. The script continues executing until it reaches line 32. On lines 29, 30, and 31, DevTools 
    prints out the values of addend1, addend2, and sum to the right of each line's semi-colon.

    ![image](https://user-images.githubusercontent.com/67912894/118933823-4a0bf600-b967-11eb-8652-c17610634d4e.png)

    Figure 6. DevTools pauses on the line-of-code breakpoint on line 32


For more Visit :- https://developer.chrome.com/docs/devtools/workspaces/
