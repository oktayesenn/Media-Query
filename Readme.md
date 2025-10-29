#Prompt

Screen Sizes For the entirety of the directions, this lab will be refer to 4 screen sizes: x-large (default), large, medium, and small. There are more sizes (eg. x-small and xx-large) but only the 4 mentioned will be used here. These are the breakpoint dimensions for the width of screen that you should refer to when writing the @media queries:

Small : 0px - 768px
Medium : 768px - 992px
Large : 992px - 1200px
X-Large : 1200px +
Directions: Your task is, at each level, to apply breakpoints to change the layout of the page so that smaller screen sizes are accommodated for. The instructions below will guide you through this process incrementally until, at level 5, you have a fully adaptable webpage.

There's two things you should prepare before going into these levels. First, get comfortable adjusting your screen size. The best way to do this is to inspect the page (right click anywhere and click inspect) and click the Toggle Device Toolbar button or on keyboard press CTRL+Shift+M (or CMD+Shift+M on Mac). This will allow you to see the screen width dimensions while adjusting the screen width. The second note to be aware of is that all the CSS has already been written for the X-Large screen size by default for all levels 1-5. You will be writing @media queries with the max-width parameter to account for the relatively smaller screen sizes. For example:

@media (max-width: 1200px) {
  .container {
    color: red;
  }
}
For level 1, the photos are arranged using CSS Grid. Peak at the ruleset for .main for the syntax, and use grid-template-columns to change the photos so that they are arranged into 3 columns when the screen is Large and Medium, and 1 column when the screen is Small. Remember, your @media queries should be at the bottom of your CSS code. Use the links to the exemplar to see what your results should look like. If you're stuck, here's the code for the first breakpoint:

/* Insert @Media queries here! */
@media (max-width: 1200px) {
    .main {
        grid-template-columns: repeat(3, 1fr);
    }
}
Now that you have the columns sorted, let's fix the margin a bit. At Medium, change the margin of .main to 20px 50px and for Small, change it to 10px. Try it first before reading on. If you're stuck, here is what the other 2 @media queries should look like in full:

@media (max-width: 992px) {
    .webpage {
        margin: 20px 50px;
    }
}

@media (max-width: 768px) {
    .main {
        grid-template-columns: 1fr;
    }  
    .webpage {
        margin: 10px; 
    }
}
For level 2, scroll to the bottom of the page. We'll be adjusting the footer. If you start playing with dimensions making the page smaller, you'll notice that the cards from level 1 already adjust as per the @media queries you just added. The level_one.css is linked for you already on top of the level_two.html. This pattern will continue as you move through the other levels.

For the footer, use flex-direction in the .footer class, and use justify-content and flex-wrap in the .foot-item class so that it looks like the exemplar below at all sizes other than X-Large. These should all be in a single @media query. Notice that the logo and copyright text are below the other items even though it comes first in the level_two.html. You'll have to use flex-direction: column-reverse; to get the two divs to swap in order.