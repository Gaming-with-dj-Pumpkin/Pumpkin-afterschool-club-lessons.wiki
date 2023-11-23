# CSS Tutorial

CSS is the language we use to style an HTML document.

CSS describes how HTML elements should be displayed.

This tutorial will teach you CSS from basic to advanced.

## Examples in Each Chapter

This CSS tutorial contains hundreds of CSS examples.

With our online editor, you can edit the CSS, and click on a button to view the result.

CSS Example
body {
  background-color: lightblue;
}

h1 {
  color: white;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 20px;
}

Click on the "Try it Yourself" button to see how it works.

## CSS Examples

Learn from over 300 examples! With our editor, you can edit the CSS, and click on a button to view the result.


## Use the Menu

We recommend reading this tutorial, in the sequence listed in the menu.

If you have a large screen, the menu will always be present on the left.

If you have a small screen, open the menu by clicking the top menu sign ☰.

## CSS Templates

We have created some responsive W3.CSS templates for you to use.

You are free to modify, save, share, and use them in all your projects.

[Free CSS Templates!](https://www.w3schools.com/css/css_rwd_templates.asp)

# CSS Introduction

CSS is the language we use to style a Web page.

## What is CSS?

* CSS stands for Cascading Style Sheets
* CSS describes how HTML elements are to be displayed on screen, paper, or in other media
* CSS saves a lot of work. It can control the layout of multiple web pages all at once
* External stylesheets are stored in CSS files

## CSS Demo - One HTML Page - Multiple Styles!

Here we will show one HTML page displayed with four different stylesheets. Click on the "Stylesheet 1", "Stylesheet 2", "Stylesheet 3", "Stylesheet 4" links below to see the different styles:

Welcome to My Homepage

Use the menu to select different Stylesheets

Stylesheet 1
Stylesheet 2
Stylesheet 3
Stylesheet 4
No Stylesheet

## Same Page Different Stylesheets

This is a demonstration of how different stylesheets can change the layout of your HTML page. You can change the layout of this page by selecting different stylesheets in the menu, or by selecting one of the following links:
[Stylesheet1](https://www.w3schools.com/css/demo_default.htm#), [Stylesheet2](https://www.w3schools.com/css/demo_default.htm#), [Stylesheet3](https://www.w3schools.com/css/demo_default.htm#), [Stylesheet4](https://www.w3schools.com/css/demo_default.htm#).

## No Styles

This page uses DIV elements to group different sections of the HTML page. Click here to see how the page looks like with no stylesheet:
[No Stylesheet](https://www.w3schools.com/css/demo_default.htm#).

## Side-Bar
Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat.

Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat. Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis at vero eros et accumsan et iusto odio dignissim qui blandit praesent luptatum zzril delenit augue duis dolore te feugait nulla facilisi.


## Why Use CSS?

CSS is used to define styles for your web pages, including the design, layout and variations in display for different devices and screen sizes.

CSS Example
body {
  background-color: lightblue;
}

h1 {
  color: white;
  text-align: center;
}

p {
  font-family: verdana;
  font-size: 20px;
}


## CSS Solved a Big Problem

* HTML was NEVER intended to contain tags for formatting a web page!

* HTML was created to describe the content of a web page, like:

* <h1>This is a heading</h1>

* <p>This is a paragraph.</p>

When tags like <font>, and color attributes were added to the HTML 3.2 specification, it started a nightmare for web developers. Development of large websites, where fonts and color information were added to every single page, became a long and expensive process.

To solve this problem, the World Wide Web Consortium (W3C) created CSS.

CSS removed the style formatting from the HTML page!

If you don't know what HTML is, we suggest that you read our [HTML Tutorial](https://www.w3schools.com/html/default.asp).

## CSS Saves a Lot of Work!

The style definitions are normally saved in external .css files.

With an external stylesheet file, you can change the look of an entire website by changing just one file!

 # CSS Syntax
A CSS rule consists of a selector and a declaration block.

## CSS Syntax

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/63efefde-7feb-4f8e-966a-e95fea7f30e3)


The selector points to the HTML element you want to style.

The declaration block contains one or more declarations separated by semicolons.

Each declaration includes a CSS property name and a value, separated by a colon.

Multiple CSS declarations are separated with semicolons, and declaration blocks are surrounded by curly braces.

Example

In this example all <p> elements will be center-aligned, with a red text color:

p {
  color: red;
  text-align: center;
}

Example Explained

* p is a selector in CSS (it points to the HTML element you want to style: <p>).
* color is a property, and red is the property value
* text-align is a property, and center is the property value

You will learn much more about CSS selectors and CSS properties in the next chapters!

# CSS Selectors

A CSS selector selects the HTML element(s) you want to style.

## CSS Selectors

CSS selectors are used to "find" (or select) the HTML elements you want to style.

We can divide CSS selectors into five categories:

* Simple selectors (select elements based on name, id, class)
* [Combinator selectors](https://www.w3schools.com/css/css_combinators.asp) (select elements based on a specific relationship between them)
* [Pseudo-class selectors](https://www.w3schools.com/css/css_pseudo_classes.asp) (select elements based on a certain state)
* [Pseudo-elements selectors](https://www.w3schools.com/css/css_pseudo_elements.asp) (select and style a part of an element)
* [Attribute selectors](https://www.w3schools.com/css/css_attribute_selectors.asp) (select elements based on an attribute or attribute value)
* This page will explain the most basic CSS selectors.

## The CSS element Selector

The element selector selects HTML elements based on the element name.

Example

Here, all <p> elements on the page will be center-aligned, with a red text color: 

p {
  text-align: center;
  color: red;
}

## The CSS id Selector

The id selector uses the id attribute of an HTML element to select a specific element.

The id of an element is unique within a page, so the id selector is used to select one unique element!

To select an element with a specific id, write a hash (#) character, followed by the id of the element.

Example
The CSS rule below will be applied to the HTML element with id="para1": 

#para1 {
  text-align: center;
  color: red;
}

Note: An id name cannot start with a number!


## The CSS class Selector

The class selector selects HTML elements with a specific class attribute.

To select elements with a specific class, write a period (.) character, followed by the class name.

Example

In this example all HTML elements with class="center" will be red and center-aligned: 

.center {
  text-align: center;
  color: red;
}

You can also specify that only specific HTML elements should be affected by a class.

Example

In this example only <p> elements with class="center" will be red and center-aligned: 

p.center {
  text-align: center;
  color: red;
}

HTML elements can also refer to more than one class.

Example

In this example the <p> element will be styled according to class="center" and to class="large": 

<p class="center large">This paragraph refers to two classes.</p>
Note: A class name cannot start with a number!

## The CSS Universal Selector

The universal selector (*) selects all HTML elements on the page.

Example

The CSS rule below will affect every HTML element on the page: 

* {
  text-align: center;
  color: blue;
}

## The CSS Grouping Selector

The grouping selector selects all the HTML elements with the same style definitions.

Look at the following CSS code (the h1, h2, and p elements have the same style definitions):

h1 {
  text-align: center;
  color: red;
}

h2 {
  text-align: center;
  color: red;
}

p {
  text-align: center;
  color: red;
}

It will be better to group the selectors, to minimize the code.

To group selectors, separate each selector with a comma.

Example

In this example we have grouped the selectors from the code above: 

h1, h2, p {
  text-align: center;
  color: red;
}

## All CSS Simple Selectors

<html>
<body>
<!--StartFragment-->
Selector | Example | Example description
-- | -- | --
#id | #firstname | Selects the element with id="firstname"
.class | .intro | Selects all elements with class="intro"
element.class | p.intro | Selects only <p> elements with class="intro"
* | * | Selects all elements
element | p | Selects all <p> elements
element,element,.. | div, p | Selects all <div> elements and all <p> elements

<!--EndFragment-->
</body>
</html>Selector	Example	Example description
[#id](https://www.w3schools.com/cssref/sel_id.asp)	#firstname	Selects the element with id="firstname"
[.class](https://www.w3schools.com/cssref/sel_class.asp)	.intro	Selects all elements with class="intro"
[element.class](https://www.w3schools.com/cssref/sel_element_class.asp)	p.intro	Selects only <p> elements with class="intro"
[*](https://www.w3schools.com/cssref/sel_all.asp)	*	Selects all elements
[element](https://www.w3schools.com/cssref/sel_element.asp)	p	Selects all <p> elements
[element,element,..](https://www.w3schools.com/cssref/sel_element_comma.asp)	div, p	Selects all <div> elements and all <p> elements

# How To Add CSS

When a browser reads a style sheet, it will format the HTML document according to the information in the style sheet.

## Three Ways to Insert CSS

There are three ways of inserting a style sheet:

* External CSS
* Internal CSS
* Inline CSS
##  External CSS

With an external style sheet, you can change the look of an entire website by changing just one file!

Each HTML page must include a reference to the external style sheet file inside the <link> element, inside the head section.

Example

External styles are defined within the <link> element, inside the <head> section of an HTML page:

`<!DOCTYPE html>`
`<html>`
`<head>`
`<link rel="stylesheet" href="mystyle.css">`
`</head>`
`<body>`

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>

An external style sheet can be written in any text editor, and must be saved with a .css extension.

The external .css file should not contain any HTML tags.

Here is how the "mystyle.css" file looks:

"mystyle.css"

body {
  background-color: lightblue;
}

h1 {
  color: navy;
  margin-left: 20px;
}

Note: Do not add a space between the property value (20) and the unit (px):
Incorrect (space): margin-left: 20 px;
Correct (no space): margin-left: 20px;

## Internal CSS

An internal style sheet may be used if one single HTML page has a unique style.

The internal style is defined inside the <style> element, inside the head section.

Example

Internal styles are defined within the <style> element, inside the <head> section of an HTML page:

`<!DOCTYPE html>`
`<html>`
`<head>`
`<style>`
`body {`
  `background-color: linen;`
`}`

`h1 {`
  `color: maroon;`
  `margin-left: 40px;`
`}`
`</style>`
`</head>`
`<body>`

`<h1>This is a heading</h1>`
`<p>This is a paragraph.</p>`

`</body>`
`</html>`

## Inline CSS

An inline style may be used to apply a unique style for a single element.

To use inline styles, add the style attribute to the relevant element. The style attribute can contain any CSS property.

Example

Inline styles are defined within the "style" attribute of the relevant element:

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1 style="color:blue;text-align:center;">This is a heading</h1>`
`<p style="color:red;">This is a paragraph.</p>`

`</body>`
`</html>`

Tip: An inline style loses many of the advantages of a style sheet (by mixing content with presentation). Use this method sparingly.

## Multiple Style Sheets

If some properties have been defined for the same selector (element) in different style sheets, the value from the last read style sheet will be used. 

Assume that an external style sheet has the following style for the <h1> element:

h1 {
  color: navy;
}

Then, assume that an internal style sheet also has the following style for the <h1> element:

h1 {
  color: orange;   
}

Example

If the internal style is defined after the link to the external style sheet, the <h1> elements will be "orange":

`<head>`
`<link rel="stylesheet" type="text/css" href="mystyle.css">`
`<style>`
`h1 {`
  `color: orange;`
`}`
`</style>`
`</head>`


Example

However, if the internal style is defined before the link to the external style sheet, the <h1> elements will be "navy": 

`<head>`
`<style>`
`h1 {`
  `color: orange;`
`}`
`</style>`
`<link rel="stylesheet" type="text/css" href="mystyle.css">`
`</head>`

## Cascading Order
What style will be used when there is more than one style specified for an HTML element?

All the styles in a page will "cascade" into a new "virtual" style sheet by the following rules, where number one has the highest priority:

1. Inline style (inside an HTML element)
1. External and internal style sheets (in the head section)
1. Browser default

So, an inline style has the highest priority, and will override external and internal styles and browser defaults.

Ever heard about W3Schools Spaces? Here you can create your own website, or save code snippets for later use, for free.

 # CSS Comments
CSS comments are not displayed in the browser, but they can help document your source code.

## CSS Comments
Comments are used to explain the code, and may help when you edit the source code at a later date.

Comments are ignored by browsers.

A CSS comment is placed inside the <style> element, and starts with /* and ends with */:

Example

/* This is a single-line comment */
p {
  color: red;
}

You can add comments wherever you want in the code:

Example

p {
  color: red;  /* Set text color to red */
}

Comments can also span multiple lines: 

Example

/* This is
a multi-line
comment */

p {
  color: red;
}


## HTML and CSS Comments

From the HTML tutorial, you learned that you can add comments to your HTML source by using the <!--...--> syntax.

In the following example, we use a combination of HTML and CSS comments:

Example

`<!DOCTYPE html>`
`<html>`
`<head>`
`<style>`
`p {`
  `color: red; /* Set text color to red */`
`}`
`</style>`
`</head>`
`<body>`

`<h2>My Heading</h2>`

`<!-- These paragraphs will be red -->`
`<p>Hello World!</p>`
`<p>This paragraph is styled with CSS.</p>`
`<p>CSS comments are not shown in the output.</p>`

`</body>`
`</html>`

# CSS Colors

Colors are specified using predefined color names, or RGB, HEX, HSL, RGBA, HSLA values.

## CSS Color Names

In CSS, a color can be specified by using a predefined color name:

1. Tomato
1. Orange
1. DodgerBlue
1. MediumSeaGreen
1. Gray
1. SlateBlue
1. Violet
1. LightGray

CSS/HTML support [140 standard color names](https://www.w3schools.com/colors/colors_names.asp).

## CSS Background Color

You can set the background color for HTML elements:

Hello World


Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat.
 Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

Example

`<h1 style="background-color:DodgerBlue;">Hello World</h1>`
`<p style="background-color:Tomato;">Lorem ipsum...</p>`

## CSS Text Color

You can set the color of text:

Hello World

Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat.

Ut wisi enim ad minim veniam, quis nostrud exerci tation ullamcorper suscipit lobortis nisl ut aliquip ex ea commodo consequat.

Example

`<h1 style="color:Tomato;">Hello World</h1>`
`<p style="color:DodgerBlue;">Lorem ipsum...</p>`
`<p style="color:MediumSeaGreen;">Ut wisi enim...</p>`

## CSS Border Color

You can set the color of borders:

Hello World
Hello World
Hello World

Example

`<h1 style="border:2px solid Tomato;">Hello World</h1>`
`<h1 style="border:2px solid DodgerBlue;">Hello World</h1>`
`<h1 style="border:2px solid Violet;">Hello World</h1>`

## CSS Color Values

In CSS, colors can also be specified using RGB values, HEX values, HSL values, RGBA values, and HSLA values:

Same as color name "Tomato":

rgb(255, 99, 71)
#ff6347
hsl(9, 100%, 64%)
Same as color name "Tomato", but 50% transparent:

rgba(255, 99, 71, 0.5)
hsla(9, 100%, 64%, 0.5)

Example

`<h1 style="background-color:rgb(255, 99, 71);">...</h1>`
`<h1 style="background-color:#ff6347;">...</h1>`
`<h1 style="background-color:hsl(9, 100%, 64%);">...</h1>`

`<h1 style="background-color:rgba(255, 99, 71, 0.5);">...</h1>`
`<h1 style="background-color:hsla(9, 100%, 64%, 0.5);">...</h1>`
Learn more about Color Values
You will learn more about [RGB](https://www.w3schools.com/css/css_colors_rgb.asp), [HEX](https://www.w3schools.com/css/css_colors_hex.asp) and [HSL](https://www.w3schools.com/css/css_colors_hsl.asp) in the next chapters.

