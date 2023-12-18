JavaScript is the world's most popular programming language.

JavaScript is the programming language of the Web.

JavaScript is easy to learn.

This tutorial will teach you JavaScript from basic to advanced.

### Examples in Each Chapter

With our "Try it Yourself" editor, you can edit the source code and view the result.

Example

My First JavaScript
Click me to display Date and Time

Use the Menu
We recommend reading this tutorial, in the sequence listed in the menu.

If you have a large screen, the menu will always be present on the left.

If you have a small screen, open the menu by clicking the top menu sign ☰.

Learn by Examples

Examples are better than 1000 words. Examples are often easier to understand than text explanations.

This tutorial supplements all explanations with clarifying "Try it Yourself" examples.

If you try all the examples, you will learn a lot about JavaScript, in a very short time!

Why Study JavaScript?
JavaScript is one of the 3 languages all web developers must learn:

   1. [HTML](https://www.w3schools.com/html/default.asp) to define the content of web pages

   2. [CSS](https://www.w3schools.com/css/default.asp) to specify the layout of web pages

   3. JavaScript to program the behavior of web pages

This tutorial covers every version of JavaScript:

* The Original JavaScript ES1 ES2 ES3 (1997-1999)
* The First Main Revision ES5 (2009)
* The Second Revision ES6 (2015)
* All Yearly Additions (2016, 2017, 2018, 2019, 2020)

Learning Speed

In this tutorial, the learning speed is your choice.

Everything is up to you.

If you are struggling, take a break, or re-read the material.

Always make sure you understand all the "Try-it-Yourself" examples.

The only way to become a clever programmer is to: Practice. Practice. Practice. Code. Code. Code !

# JavaScript Introduction

## JavaScript Can Change HTML Content

One of many JavaScript HTML methods is getElementById().

The example below "finds" an HTML element (with id="demo"), and changes the element content (innerHTML) to "Hello JavaScript":

Example

document.getElementById("demo").innerHTML = "Hello JavaScript";
JavaScript accepts both double and single quotes:

Example

document.getElementById('demo').innerHTML = 'Hello JavaScript';

### JavaScript Can Change HTML Attribute Values

In this example JavaScript changes the value of the src (source) attribute of an <img> tag:

the Light Bulb

Turn on the light ![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/082ab25e-58a3-427f-b552-e01346ceea2d)
 Turn off the light

### JavaScript Can Change HTML Styles (CSS)

Changing the style of an HTML element, is a variant of changing an HTML attribute:

Example
document.getElementById("demo").style.fontSize = "35px";


### JavaScript Can Hide HTML Elements

Hiding HTML elements can be done by changing the display style:

Example

document.getElementById("demo").style.display = "none";

### JavaScript Can Show HTML Elements

Showing hidden HTML elements can also be done by changing the display style:

Example

document.getElementById("demo").style.display = "block";


Did You Know?

JavaScript and [Java](https://www.w3schools.com/java/default.asp) are completely different languages, both in concept and design.

JavaScript was invented by Brendan Eich in 1995, and became an ECMA standard in 1997.

ECMA-262 is the official name of the standard. ECMAScript is the official name of the language.

## JavaScript Where To

### The <script> Tag

In HTML, JavaScript code is inserted between <script> and </script> tags.

Example

<script>
document.getElementById("demo").innerHTML = "My First JavaScript";
</script>


Old JavaScript examples may use a type attribute: <script type="text/javascript">.
The type attribute is not required. JavaScript is the default scripting language in HTML.

### JavaScript Functions and Events

A JavaScript function is a block of JavaScript code, that can be executed when "called" for.

For example, a function can be called when an event occurs, like when the user clicks a button.

You will learn much more about functions and events in later chapters.

### JavaScript in <head> or <body>

You can place any number of scripts in an HTML document.

Scripts can be placed in the <body>, or in the <head> section of an HTML page, or in both.

### JavaScript in <head>

In this example, a JavaScript function is placed in the <head> section of an HTML page.

The function is invoked (called) when a button is clicked:

Example

_**`<!DOCTYPE html>`**_
_**`<html>`**_
_**`<head>`**_
_**`<script>`**_
_**`function myFunction() {`**_
  _**`document.getElementById("demo").innerHTML = "Paragraph changed.";`**_
_**`}`**_
_**`</script>`**_
_**`</head>`**_
_**`<body>`**_
_**`<h2>Demo JavaScript in Head</h2>`**_

_**`<p id="demo">A Paragraph</p>`**_
_**`<button type="button" onclick="myFunction()">Try it</button>`**_

_**`</body>`**_
_**`</html>`**_


JavaScript in <body>
In this example, a JavaScript function is placed in the <body> section of an HTML page.

The function is invoked (called) when a button is clicked:

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h2>Demo JavaScript in Body</h2>`

`<p id="demo">A Paragraph</p>`

`<button type="button" onclick="myFunction()">Try it</button>`

`<script>`
`function myFunction() {`
  `document.getElementById("demo").innerHTML = "Paragraph changed.";`
`}`
`</script>`

`</body>`
`</html>`





Placing scripts at the bottom of the <body> element improves the display speed, because script interpretation slows down the display.

### External JavaScript

Scripts can also be placed in external files:

External file: myScript.js
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
External scripts are practical when the same code is used in many different web pages.

JavaScript files have the file extension .js.

To use an external script, put the name of the script file in the src (source) attribute of a <script> tag:

Example

<script src="myScript.js"></script>
You can place an external script reference in <head> or <body> as you like.

The script will behave as if it was located exactly where the <script> tag is located.

External scripts cannot contain <script> tags.


### External JavaScript Advantages

Placing scripts in external files has some advantages:

It separates HTML and code
It makes HTML and JavaScript easier to read and maintain
Cached JavaScript files can speed up page loads
To add several script files to one page  - use several script tags:

Example

<script src="myScript1.js"></script>
<script src="myScript2.js"></script>

External References
An external script can be referenced in 3 different ways:

* With a full URL (a full web address)
* With a file path (like /js/)
* Without any path

This example uses a full URL to link to myScript.js:

Example

`<script src="https://www.w3schools.com/js/myScript.js"></script>`


This example uses a file path to link to myScript.js:

Example

<script src="/js/myScript.js"></script>

This example uses no path to link to myScript.js:

Example

<script src="myScript.js"></script>

You can read more about file paths in the chapter [HTML File Paths](https://www.w3schools.com/html/html_filepaths.asp).

# JavaScript Output

### JavaScript Display Possibilities

JavaScript can "display" data in different ways:

* Writing into an HTML element, using innerHTML.
* Writing into the HTML output using document.write().
* Writing into an alert box, using window.alert().
* Writing into the browser console, using console.log().


# Using innerHTML

To access an HTML element, JavaScript can use the document.getElementById(id) method.

The id attribute defines the HTML element. The innerHTML property defines the HTML content:


Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1>My First Web Page</h1>`
`<p>My First Paragraph</p>`

`<p id="demo"></p>`

`<script>`
`document.getElementById("demo").innerHTML = 5 + 6;`
`</script>`

`</body>`
`</html>`


Changing the innerHTML property of an HTML element is a common way to display data in HTML.

Using document.write()

For testing purposes, it is convenient to use document.write():

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1>My First Web Page</h1>`
`<p>My first paragraph.</p>`

`<script>`
`document.write(5 + 6);`
`</script>`

`</body>`
`</html>`

Using document.write() after an HTML document is loaded, will delete all existing HTML:

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1>My First Web Page</h1>`
`<p>My first paragraph.</p>`

`<button type="button" onclick="document.write(5 + 6)">Try it</button>`

`</body>`
`</html>`

The document.write() method should only be used for testing.

Using window.alert()
You can use an alert box to display data:

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1>My First Web Page</h1>`
`<p>My first paragraph.</p>`

`<script>`
`window.alert(5 + 6);`
`</script>`

`</body>`
`</html>`


You can skip the window keyword.

In JavaScript, the window object is the global scope object. This means that variables, properties, and methods by default belong to the window object. This also means that specifying the window keyword is optional

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<h1>My First Web Page</h1>`
`<p>My first paragraph.</p>`

`<script>`
`alert(5 + 6);`
`</script>`

`</body>`
`</html>`


# Using console.log()

For debugging purposes, you can call the console.log() method in the browser to display data.

You will learn more about debugging in a later chapter.

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<script>`
`console.log(5 + 6);`
`</script>`

`</body>`
`</html>`

# JavaScript Print

JavaScript does not have any print object or print methods.

You cannot access output devices from JavaScript.

The only exception is that you can call the `window.print()` method in the browser to print the content of the current window.

Example

`<!DOCTYPE html>`
`<html>`
`<body>`

`<button onclick="window.print()">Print this page</button>`

`</body>`
`</html>`

### JavaScript Statements

Example

let x, y, z;    // Statement 1
x = 5;          // Statement 2
y = 6;          // Statement 3
z = x + y;      // Statement 4

## JavaScript Programs


* A computer program is a list of "instructions" to be "executed" by a computer.

* In a programming language, these programming instructions are called statements.

* A JavaScript program is a list of programming statements.

In HTML, JavaScript programs are executed by the web browser.

# JavaScript Statements

JavaScript statements are composed of:

Values, Operators, Expressions, Keywords, and Comments.

This statement tells the browser to write "Hello Dolly." inside an HTML element with id="demo":

Example

document.getElementById("demo").innerHTML = "Hello Dolly.";

Most JavaScript programs contain many JavaScript statements.

The statements are executed, one by one, in the same order as they are written.

# Semicolons ;
Semicolons separate JavaScript statements.

Add a semicolon at the end of each executable statement:

Examples

let a, b, c;  // Declare 3 variables
a = 5;        // Assign the value 5 to a
b = 6;        // Assign the value 6 to b
c = a + b;    // Assign the sum of a and b to c

When separated by semicolons, multiple statements on one line are allowed:

a = 5; b = 6; c = a + b;


On the web, you might see examples without semicolons.
Ending statements with semicolon is not required, but highly recommended.

### JavaScript White Space

JavaScript ignores multiple spaces. You can add white space to your script to make it more readable.

The following lines are equivalent:

let person = "Hege";
let person="Hege";

A good practice is to put spaces around operators ( = + - * / ):

let x = y + z;

### JavaScript Line Length and Line Breaks

For best readability, programmers often like to avoid code lines longer than 80 characters.

If a JavaScript statement does not fit on one line, the best place to break it is after an operator:

Example

document.getElementById("demo").innerHTML =
"Hello Dolly!";

## JavaScript Code Blocks

JavaScript statements can be grouped together in code blocks, inside curly brackets {...}.

The purpose of code blocks is to define statements to be executed together.

One place you will find statements grouped together in blocks, is in JavaScript functions:



Example

function myFunction() {
  document.getElementById("demo1").innerHTML = "Hello Dolly!";
  document.getElementById("demo2").innerHTML = "How are you?";
}

In this tutorial we use 2 spaces of indentation for code blocks.
You will learn more about functions later in this tutorial.

# JavaScript Keywords

JavaScript statements often start with a keyword to identify the JavaScript action to be performed.

Our [Reserved Words Reference](https://www.w3schools.com/js/js_reserved.asp) lists all JavaScript keywords.

Here is a list of some of the keywords you will learn about in this tutorial:


<html>
<body>
<!--StartFragment-->
Keyword | Description
-- | --
var | Declares a variable
let | Declares a block variable
const | Declares a block constant
if | Marks a block of statements to be executed on a condition
switch | Marks a block of statements to be executed in different cases
for | Marks a block of statements to be executed in a loop
function | Declares a function
return | Exits a function
try | Implements error handling to a block of statements

<!--EndFragment-->
</body>
</html>

JavaScript keywords are reserved words. Reserved words cannot be used as names for variables.

# JavaScript Syntax

JavaScript syntax is the set of rules, how JavaScript programs are constructed:

// How to create variables:
var x;
let y;

// How to use variables:
x = 5;
y = 6;
let z = x + y;

## JavaScript Values

The JavaScript syntax defines two types of values:

Fixed values
Variable values
Fixed values are called Literals.

Variable values are called Variables.

JavaScript Literals
The two most important syntax rules for fixed values are:

1. Numbers are written with or without decimals:

`10.50`

`1001`

2 **Strings** are text, written within double or single quotes:

`"John Doe"`

`'John Doe'`

# JavaScript Variables

In a programming language, variables are used to store data values.

JavaScript uses the keywords var, let and const to declare variables.

An equal sign is used to assign values to variables.

In this example, x is defined as a variable. Then, x is assigned (given) the value 6:

let x;
x = 6;


### JavaScript Operators

JavaScript uses arithmetic operators `( + - * / )` to compute values:

`(5 + 6) * 10`



JavaScript uses an assignment operator ( `=` ) to assign values to variables:

`let x, y;`
`x = 5;`
`y = 6;`

### JavaScript Expressions

An expression is a combination of values, variables, and operators, which computes to a value.

The computation is called an evaluation.

For example, 5 * 10 evaluates to 50:

`5 * 10`

Expressions can also contain variable values:

x * 10

The values can be of various types, such as numbers and strings.

For example, "John" + " " + "Doe", evaluates to "John Doe":

"John" + " " + "Doe"

### JavaScript Keywords

JavaScript keywords are used to identify actions to be performed.

The let keyword tells the browser to create variables:

let x, y;
x = 5 + 6;
y = x * 10;

The var keyword also tells the browser to create variables:

var x, y;
x = 5 + 6;
y = x * 10;


In these examples, using var or let will produce the same result.

You will learn more about var and let later in this tutorial.

## JavaScript Comments

Not all JavaScript statements are "executed".

Code after double slashes // or between /* and */ is treated as a comment.

Comments are ignored, and will not be executed:

let x = 5;   // I will be executed

// x = 6;   I will NOT be executed

You will learn more about comments in a later chapter.

JavaScript Identifiers / Names
Identifiers are JavaScript names.

Identifiers are used to name variables and keywords, and functions.

The rules for legal names are the same in most programming languages.

A JavaScript name must begin with:

A letter (A-Z or a-z)
A dollar sign ($)
Or an underscore (_)
Subsequent characters may be letters, digits, underscores, or dollar signs.

## Note
Numbers are not allowed as the first character in names.

This way JavaScript can easily distinguish identifiers from numbers.

## JavaScript is Case Sensitive

All JavaScript identifiers are case sensitive. 

The variables lastName and lastname, are two different variables:

`let lastname, lastName;`
`lastName = "Doe";`
`lastname = "Peterson";`

JavaScript does not interpret LET or Let as the keyword let.

## JavaScript and Camel Case

Historically, programmers have used different ways of joining multiple words into one variable name:

**Hyphens:**

first-name, last-name, master-card, inter-city.

Hyphens are not allowed in JavaScript. They are reserved for subtractions.

**Underscore:**

first_name, last_name, master_card, inter_city.

Upper Camel Case (Pascal Case):

FirstName, LastName, MasterCard, InterCity.

**Lower Camel Case:**

JavaScript programmers tend to use camel case that starts with a lowercase letter:

firstName, lastName, masterCard, interCity.

### JavaScript Character Set

JavaScript uses the Unicode character set.

Unicode covers (almost) all the characters, punctuations, and symbols in the world.

For a closer look, please study our [Complete Unicode Reference](https://www.w3schools.com/charsets/ref_html_utf8.asp).

# JavaScript Comments

JavaScript comments can be used to explain JavaScript code, and to make it more readable.

JavaScript comments can also be used to prevent execution, when testing alternative code.

## Single Line Comments

Single line comments start with `//`

Any text between `//` and the end of the line will be ignored by JavaScript (will not be executed).

This example uses a single-line comment before each code line:

Example

// Change heading:
document.getElementById("myH").innerHTML = "My First Page";

// Change paragraph:
document.getElementById("myP").innerHTML = "My first paragraph.";


This example uses a single line comment at the end of each line to explain the code:

Example


let x = 5;      // Declare x, give it the value of 5
let y = x + 2;  // Declare y, give it the value of x + 2



## Multi-line Comments

Multi-line comments start with `/* `and end with `*/`.

Any text between `/*` and `*/` will be ignored by JavaScript.

This example uses a multi-line comment (a comment block) to explain the code:

Example

/*
The code below will change
the heading with id = "myH"
and the paragraph with id = "myP"
in my web page:
*/
document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";


It is most common to use single line comments.
Block comments are often used for formal documentation.

### Using Comments to Prevent Execution

Using comments to prevent execution of code is suitable for code testing.

Adding // in front of a code line changes the code lines from an executable line to a comment.

This example uses // to prevent execution of one of the code lines:

Example

//document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";

This example uses a comment block to prevent execution of multiple lines:

Example

/*
document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";
*/


# JavaScript Variables

Variables are Containers for Storing Data
JavaScript Variables can be declared in 4 ways:

* Automatically
* Using var
* Using let
* Using const

In this first example, x, y, and z are undeclared variables.

They are automatically declared when first used:

Example

x = 5;
y = 6;
z = x + y;

Note

It is considered good programming practice to always declare variables before use.

From the examples you can guess:

* x stores the value 5
* y stores the value 6
* z stores the value 11

Example using var

var x = 5;
var y = 6;
var z = x + y;

Note

The var keyword was used in all JavaScript code from 1995 to 2015.

The let and const keywords were added to JavaScript in 2015.

The var keyword should only be used in code written for older browsers.

Example using let

let x = 5;
let y = 6;
let z = x + y;

Example using const

const x = 5;
const y = 6;
const z = x + y;

Mixed Example

const price1 = 5;
const price2 = 6;
let total = price1 + price2;

The two variables price1 and price2 are declared with the const keyword.

These are constant values and cannot be changed.

The variable total is declared with the let keyword.

The value total can be changed.


When to Use var, let, or const?

1. Always declare variables

2. Always use const if the value should not be changed

3. Always use const if the type should not be changed (Arrays and Objects)

4. Only use let if you can't use const

5. Only use var if you MUST support old browsers.




### Just Like Algebra

Just like in algebra, variables hold values:

let x = 5;
let y = 6;
Just like in algebra, variables are used in expressions:

let z = x + y;
From the example above, you can guess that the total is calculated to be 11.

## Note

Variables are containers for storing values

### JavaScript Identifiers

All JavaScript variables must be identified with unique names.

These unique names are called identifiers.

Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume).

The general rules for constructing names for variables (unique identifiers) are:

* Names can contain letters, digits, underscores, and dollar signs.
* Names must begin with a letter.
* Names can also begin with $ and _ (but we will not use it in this tutorial).
* Names are case sensitive (y and Y are different variables).
* Reserved words (like JavaScript keywords) cannot be used as names.

## Note

JavaScript identifiers are case-sensitive.

### The Assignment Operator

In JavaScript, the equal sign (=) is an "assignment" operator, not an "equal to" operator.

This is different from algebra. The following does not make sense in algebra:

`x = x + 5`

In JavaScript, however, it makes perfect sense: it assigns the value of x + 5 to x.

(It calculates the value of x + 5 and puts the result into x. The value of x is incremented by 5.)

## Note

The "equal to" operator is written like == in JavaScript.

### JavaScript Data Types

JavaScript variables can hold numbers like 100 and text values like "John Doe".

In programming, text values are called text strings.

JavaScript can handle many types of data, but for now, just think of numbers and strings.

Strings are written inside double or single quotes. Numbers are written without quotes.

If you put a number in quotes, it will be treated as a text string.

Example

const pi = 3.14;
let person = "John Doe";
let answer = 'Yes I am!';

### Declaring a JavaScript Variable

Creating a variable in JavaScript is called "declaring" a variable.

You declare a JavaScript variable with the var or the let keyword:

`var carName;`

or:

`let carName;`
After the declaration, the variable has no value (technically it is undefined).

To assign a value to the variable, use the equal sign:

`carName = "Volvo";`

You can also assign a value to the variable when you declare it:

`let carName = "Volvo";`

In the example below, we create a variable called carName and assign the value "Volvo" to it.

Then we "output" the value inside an HTML paragraph with id="demo":

Example

<p id="demo"></p>

<script>
let carName = "Volvo";
document.getElementById("demo").innerHTML = carName;
</script>

Note
It's a good programming practice to declare all variables at the beginning of a script.

# One Statement, Many Variables

You can declare many variables in one statement.

Start the statement with let and separate the variables by comma:

Example

`let person = "John Doe", carName = "Volvo", price = 200;`

A declaration can span multiple lines:

Example

`let person = "John Doe",`
`carName = "Volvo",`
`price = 200;`

### Value = undefined

In computer programs, variables are often declared without a value. The value can be something that has to be calculated, or something that will be provided later, like user input.

A variable declared without a value will have the value undefined.

The variable carName will have the value undefined after the execution of this statement:

Example

`let carName;`

### Re-Declaring JavaScript Variables

If you re-declare a JavaScript variable declared with var, it will not lose its value.

The variable carName will still have the value "Volvo" after the execution of these statements:

Example

`var carName = "Volvo";`
`var carName;`


**Note**

You cannot re-declare a variable declared with let or const.

This will not work:

`let carName = "Volvo";`
`let carName;`

### JavaScript Arithmetic

As with algebra, you can do arithmetic with JavaScript variables, using operators like `=` and `+`:

Example

`let x = 5 + 2 + 3;`

You can also add strings, but strings will be concatenated:

Example

`let x = "John" + " " + "Doe";`


Also try this:

Example

`let x = "5" + 2 + 3;`


**Note**

If you put a number in quotes, the rest of the numbers will be treated as strings, and concatenated.

Now try this:

Example

let x = 2 + 3 + "5";

### JavaScript Dollar Sign $

Since JavaScript treats a dollar sign as a letter, identifiers containing $ are valid variable names:

Example

`let $ = "Hello World";`
`let $$$ = 2;`
`let $myMoney = 5;`


Using the dollar sign is not very common in JavaScript, but professional programmers often use it as an alias for the main function in a JavaScript library.

In the JavaScript library jQuery, for instance, the main function $ is used to select HTML elements. In jQuery $("p"); means "select all p elements".

### JavaScript Underscore (_)

Since JavaScript treats underscore as a letter, identifiers containing _ are valid variable names:

Example

`let _lastName = "Johnson";`
`let _x = 2;`
`let _100 = 5;`


Using the underscore is not very common in JavaScript, but a convention among professional programmers is to use it as an alias for "private (hidden)" variables.

# JavaScript Let

The let keyword was introduced in [ES6 (2015)](https://www.w3schools.com/js/js_es6.asp)

Variables defined with let cannot be **Redeclared**

Variables defined with let must be **Declared before use**

Variables defined with let have **Block Scope**

### Cannot be Redeclared

Variables defined with let can not be redeclared.

You can not accidentally redeclare a variable declared with let.

With let you can not do this:

let x = "John Doe";

let x = 0;

With var you can:

var x = "John Doe";

var x = 0;

## Block Scope

Before ES6 (2015), JavaScript had Global Scope and Function Scope.

ES6 introduced two important new JavaScript keywords: let and const.

These two keywords provide Block Scope in JavaScript.

Variables declared inside a { } block cannot be accessed from outside the block:

Example

{
  let x = 2;
}
// x can NOT be used here

Variables declared with the var keyword can NOT have block scope.

Variables declared inside a { } block can be accessed from outside the block.

Example

{
  var x = 2;
}
// x CAN be used here


### Redeclaring Variables

Redeclaring a variable using the var keyword can impose problems.

Redeclaring a variable inside a block will also redeclare the variable outside the block:

Example

var x = 10;
// Here x is 10

{
var x = 2;
// Here x is 2
}

// Here x is 2

Redeclaring a variable using the let keyword can solve this problem.

Redeclaring a variable inside a block will not redeclare the variable outside the block:

Example

let x = 10;
// Here x is 10

{
let x = 2;
// Here x is 2
}

// Here x is 10

## Difference Between var, let and const

<html>
<body>
<!--StartFragment-->


  | Scope | Redeclare | Reassign | Hoisted | Binds this
var | No | Yes | Yes | Yes | Yes
let | Yes | No | Yes | No | No
const | Yes | No | No | No | No

<!--EndFragment-->
</body>
</html>

What is Good?
let and const have block scope.

let and const can not be redeclared.

let and const must be declared before use.

let and const does not bind to this.

let and const are not hoisted.

### What is Not Good?

var does not have to be declared.

var is hoisted.

var binds to this.

### Browser Support

The let and const keywords are not supported in Internet Explorer 11 or earlier.

The following table defines the first browser versions with full support:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
  |   |   |  
-- | -- | -- | --
Chrome 49 | Edge 12 | Firefox 36 | Safari 11 | Opera 36
Mar, 2016 | Jul, 2015 | Jan, 2015 | Sep, 2017 | Mar, 2016

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

### Redeclaring

Redeclaring a JavaScript variable with var is allowed anywhere in a program:

Example
var x = 2;
// Now x is 2

var x = 3;
// Now x is 3
With let, redeclaring a variable in the same block is NOT allowed:

Example

var x = 2;   // Allowed
let x = 3;   // Not allowed

{
let x = 2;   // Allowed
let x = 3;   // Not allowed
}

{
let x = 2;   // Allowed
var x = 3;   // Not allowed
}
Redeclaring a variable with let, in another block, IS allowed:

Example

let x = 2;   // Allowed

{
let x = 3;   // Allowed
}

{
let x = 4;    // Allowed
}


### Let Hoisting

Variables defined with var are hoisted to the top and can be initialized at any time.

Meaning: You can use the variable before it is declared:

Example

This is OK:

`carName = "Volvo";`
`var carName;`

If you want to learn more about hoisting, study the chapter [JavaScript Hoisting](https://www.w3schools.com/js/js_hoisting.asp).

Variables defined with let are also hoisted to the top of the block, but not initialized.

Meaning: Using a let variable before it is declared will result in a ReferenceError:

Example

`carName = "Saab";
`let carName = "Volvo";`

# JavaScript Const

The const keyword was introduced in [ES6 (2015)](https://www.w3schools.com/js/js_es6.asp)

Variables defined with const cannot be **Redeclared**

Variables defined with const cannot be **Reassigned**

Variables defined with const have **Block Scope**

## Cannot be Reassigned

A const variable cannot be reassigned:


Example

`const PI = 3.141592653589793;`
`PI = 3.14;      // This will give an error`
`PI = PI + 10;   // This will also give an error`

## Must be Assigned

JavaScript const variables must be assigned a value when they are declared:

Correct

const PI = 3.14159265359;


Incorrect

const PI;
PI = 3.14159265359;

### When to use JavaScript const?

Always declare a variable with const when you know that the value should not be changed.

Use const when you declare:

* A new Array
* A new Object
* A new Function
* A new RegExp

### Constant Objects and Arrays

The keyword const is a little misleading.

It does not define a constant value. It defines a constant reference to a value.

Because of this you can NOT:

* Reassign a constant value
* Reassign a constant array
* Reassign a constant object
But you CAN:

* Change the elements of constant array
* Change the properties of constant object

### Constant Arrays

You can change the elements of a constant array:

Example

// You can create a constant array:
const cars = ["Saab", "Volvo", "BMW"];

// You can change an element:
cars[0] = "Toyota";

// You can add an element:
cars.push("Audi");


But you can NOT reassign the array:

Example

`const cars = ["Saab", "Volvo", "BMW"];`

`cars = ["Toyota", "Volvo", "Audi"];    // ERROR`

### Constant Objects

You can change the properties of a constant object:

Example

// You can create a const object:
const car = {type:"Fiat", model:"500", color:"white"};

// You can change a property:
car.color = "red";

// You can add a property:
car.owner = "Johnson";


But you can NOT reassign the object:

Example

const car = {type:"Fiat", model:"500", color:"white"};

car = {type:"Volvo", model:"EX60", color:"red"};    // ERROR


oops I did the same twice


here is the fix version sorry about the misunderstanding 

# JavaScript Operators

The Addition Operator **+** adds numbers:

The Assignment Operator **=** assigns a value to a variable.

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/7d47a20e-9090-4c10-8396-0f7bcd82f5c6)

### JavaScript Assignment

The Assignment Operator (=) assigns a value to a variable:

Assignment Examples

let x = 10;


// Assign the value 5 to x
let x = 5;
// Assign the value 2 to y
let y = 2;
// Assign the value x + y to z:
let z = x + y;


# JavaScript Addition

The Addition Operator `(+)` adds numbers:

Adding

let x = 5;
let y = 2;
let z = x + y;

### JavaScript Multiplication

The Multiplication Operator `(*)` multiplies numbers:

Multiplying

let x = 5;
let y = 2;
let z = x * y;

### Types of JavaScript Operators

There are different types of JavaScript operators:

* Arithmetic Operators
* Assignment Operators
* Comparison Operators
* String Operators
* Logical Operators
* Bitwise Operators
* Ternary Operators
* Type Operators

### JavaScript Arithmetic Operators

Arithmetic Operators are used to perform arithmetic on numbers:

Arithmetic Operators Example

let a = 3;
let x = (100 + 50) * a;


<html>
<body>
<!--StartFragment-->
Operator | Description
-- | --
+ | Addition
- | Subtraction
* | Multiplication
** | Exponentiation (ES2016)
/ | Division
% | Modulus (Division Remainder)
++ | Increment
-- | Decrement

<!--EndFragment-->
</body>
</html>Operator	Description
+	Addition
-	Subtraction
*	Multiplication
**	Exponentiation ([ES2016](https://www.w3schools.com/js/js_2016.asp))
/	Division
%	Modulus (Division Remainder)
++	Increment
--	Decrement


Note
Arithmetic operators are fully described in the [JS Arithmetic](https://www.w3schools.com/js/js_arithmetic.asp) chapter.


### JavaScript Assignment Operators

Assignment operators assign values to JavaScript variables.

The Addition Assignment Operator `(+=)` adds a value to a variable.

Assignment

let x = 10;
x += 5;


<html>
<body>
<!--StartFragment-->
Operator | Example | Same As
-- | -- | --
= | x = y | x = y
+= | x += y | x = x + y
-= | x -= y | x = x - y
*= | x *= y | x = x * y
/= | x /= y | x = x / y
%= | x %= y | x = x % y
**= | x **= y | x = x ** y

<!--EndFragment-->
</body>
</html>

Note
Assignment operators are fully described in the [JS Assignment](https://www.w3schools.com/js/js_assignment.asp) chapter.

### JavaScript Comparison Operators


<html>
<body>
<!--StartFragment-->
Operator | Description
-- | --
== | equal to
=== | equal value and equal type
!= | not equal
!== | not equal value or not equal type
> | greater than
< | less than
>= | greater than or equal to
<= | less than or equal to
? | ternary operator

<!--EndFragment-->
</body>
</html>

Note
Comparison operators are fully described in the [JS Comparisons](https://www.w3schools.com/js/js_comparisons.asp) chapter.

### JavaScript String Comparison

All the comparison operators above can also be used on strings:

Example

let text1 = "A";
let text2 = "B";
let result = text1 < text2;

Note that strings are compared alphabetically:

Example

let text1 = "20";
let text2 = "5";
let result = text1 < text2;


### JavaScript String Addition
The + can also be used to add (concatenate) strings:

Example

let text1 = "John";
let text2 = "Doe";
let text3 = text1 + " " + text2;

The += assignment operator can also be used to add (concatenate) strings:

Example

let text1 = "What a very ";
text1 += "nice day";
The result of text1 will be:

What a very nice day

Note
When used on strings, the + operator is called the concatenation operator.

### Adding Strings and Numbers

Adding two numbers, will return the sum, but adding a number and a string will return a string:

Example
let x = 5 + 5;
let y = "5" + 5;
let z = "Hello" + 5;

The result of x, y, and z will be:

`10`
`55`
`Hello5`


Note
If you add a number and a string, the result will be a string!


### JavaScript Logical Operators

<html>
<body>
<!--StartFragment-->
Operator | Description
-- | --
&& | logical and
\|\| | logical or
! | logical not

<!--EndFragment-->
</body>
</html>

Note
Logical operators are fully described in the [JS Comparisons](https://www.w3schools.com/js/js_comparisons.asp) chapter.

### JavaScript Type Operators

<html>
<body>
<!--StartFragment-->
Operator | Description
-- | --
typeof | Returns the type of a variable
instanceof | Returns true if an object is an instance of an object type

<!--EndFragment-->
</body>
</html>

Note
Type operators are fully described in the [JS Type Conversion](https://www.w3schools.com/js/js_type_conversion.asp) chapter.

### JavaScript Bitwise Operators

Bit operators work on 32 bits numbers.

Any numeric operand in the operation is converted into a 32 bit number. The result is converted back to a JavaScript number.

<html>
<body>
<!--StartFragment-->
Operator | Description | Example | Same as | Result | Decimal
-- | -- | -- | -- | -- | --
& | AND | 5 & 1 | 0101 & 0001 | 0001 | 1
\| | OR | 5 \| 1 | 0101 \| 0001 | 0101 | 5
~ | NOT | ~ 5 | ~0101 | 1010 | 10
^ | XOR | 5 ^ 1 | 0101 ^ 0001 | 0100 | 4
<< | left shift | 5 << 1 | 0101 << 1 | 1010 | 10
>> | right shift | 5 >> 1 | 0101 >> 1 | 0010 | 2
>>> | unsigned right shift | 5 >>> 1 | 0101 >>> 1 | 0010 | 2

<!--EndFragment-->
</body>
</html>

The examples above uses 4 bits unsigned examples. But JavaScript uses 32-bit signed numbers.
Because of this, in JavaScript, ~ 5 will not return 10. It will return -6.
~00000000000000000000000000000101 will return 11111111111111111111111111111010

Bitwise operators are fully described in the [JS Bitwise](https://www.w3schools.com/js/js_bitwise.asp) chapter.

# JavaScript Arithmetic

### JavaScript Arithmetic Operators

Arithmetic operators perform arithmetic on numbers (literals or variables).

<html>
<body>
<!--StartFragment-->
Operator | Description
-- | --
+ | Addition
- | Subtraction
* | Multiplication
** | Exponentiation (ES2016)
/ | Division
% | Modulus (Remainder)
++ | Increment
-- | Decrement

<!--EndFragment-->
</body>
</html>Operator	Description
+	Addition
-	Subtraction
*	Multiplication
**	Exponentiation ([ES2016](https://www.w3schools.com/js/js_2016.asp))
/	Division
%	Modulus (Remainder)
++	Increment
--	Decrement

### Arithmetic Operations

A typical arithmetic operation operates on two numbers.

The two numbers can be literals:

Example

`let x = 100 + 50;`


or variables:

Example

`let x = a + b;`

or expressions:

Example

`let x = (100 + 50) * a;`


## Operators and Operands

The numbers (in an arithmetic operation) are called operands.

The operation (to be performed between the two operands) is defined by an operator.

<html>
<body>
<!--StartFragment-->
Operand | Operator | Operand
-- | -- | --
100 | + | 50

<!--EndFragment-->
</body>
</html>

### Adding

The addition operator (+) adds numbers:

Example

`let x = 5;`
`let y = 2;`
`let z = x + y;`


### Subtracting

The subtraction operator (-) subtracts numbers.

Example

let x = 5;
let y = 2;
let z = x - y;

### Multiplying

The multiplication operator (*) multiplies numbers.

Example
let x = 5;
let y = 2;
let z = x * y;

### Dividing

The division operator (/) divides numbers.


Example

let x = 5;
let y = 2;
let z = x / y;


### Remainder

The modulus operator (%) returns the division remainder.

Example

let x = 5;
let y = 2;
let z = x % y;

In arithmetic, the division of two integers produces a quotient and a remainder.

In mathematics, the result of a modulo operation is the remainder of an arithmetic division.

## Incrementing

The increment operator (++) increments numbers.

Example
let x = 5;
x++;
let z = x;

### Decrementing

The decrement operator (--) decrements numbers.

Example
let x = 5;
x--;
let z = x;


### Exponentiation

The exponentiation operator (**) raises the first operand to the power of the second operand.

Example
let x = 5;
let z = x ** 2;
x ** y produces the same result as Math.pow(x,y):

Example

let x = 5;
let z = Math.pow(x,2);

### Operator Precedence

Operator precedence describes the order in which operations are performed in an arithmetic expression.

Example

let x = 100 + 50 * 3;

Is the result of example above the same as 150 * 3, or is it the same as 100 + 150?

Is the addition or the multiplication done first?

As in traditional school mathematics, the multiplication is done first.

Multiplication (*) and division (/) have higher precedence than addition (+) and subtraction (-).

And (as in school mathematics) the precedence can be changed by using parentheses.

When using parentheses, the operations inside the parentheses are computed first:

Example
let x = (100 + 50) * 3;


When many operations have the same precedence (like addition and subtraction or multiplication and division), they are computed from left to right:

Examples

let x = 100 + 50 - 3;
let x = 100 / 50 * 3;

Note

For a full list of operator precedence values go to:

[JavaScript Operator Precedence Values](https://www.w3schools.com/js/js_precedence.asp).

# JavaScript Assignment

## JavaScript Assignment Operators

Assignment operators assign values to JavaScript variables.


<html>
<body>
<!--StartFragment-->
Operator | Example | Same As
-- | -- | --
= | x = y | x = y
+= | x += y | x = x + y
-= | x -= y | x = x - y
*= | x *= y | x = x * y
/= | x /= y | x = x / y
%= | x %= y | x = x % y
**= | x **= y | x = x ** y

<!--EndFragment-->
</body>
</html>

## Shift Assignment Operators

<html>
<body>
<!--StartFragment-->
Operator | Example | Same As
-- | -- | --
<<= | x <<= y | x = x << y
>>= | x >>= y | x = x >> y
>>>= | x >>>= y | x = x >>> y

<!--EndFragment-->
</body>
</html>

# Bitwise Assignment Operators

<html>
<body>
<!--StartFragment-->
Operator | Example | Same As
-- | -- | --
&= | x &= y | x = x & y
^= | x ^= y | x = x ^ y
\|= | x \|= y | x = x \| y

<!--EndFragment-->
</body>
</html>

## Logical Assignment Operators

<html>
<body>
<!--StartFragment-->
Operator | Example | Same As
-- | -- | --
&&= | x &&= y | x = x && (x = y)
\|\|= | x \|\|= y | x = x \|\| (x = y)
??= | x ??= y | x = x ?? (x = y)

<!--EndFragment-->
</body>
</html>

Note

The Logical assignment operators are [ES2020](https://www.w3schools.com/js/js_2020.asp).

### The = Operator

The Simple Assignment Operator assigns a value to a variable.

Simple Assignment Examples

let x = 10;

let x = 10 + y;

## The += Operator

The Addition Assignment Operator adds a value to a variable.

Addition Assignment Examples

let x = 10;
x += 5;

let text = "Hello"; text += " World";

### The -= Operator

The Subtraction Assignment Operator subtracts a value from a variable.

Subtraction Assignment Example

let x = 10;
x -= 5;

## The *= Operator

The Multiplication Assignment Operator multiplies a variable.

Multiplication Assignment Example

let x = 10;
x *= 5;

## The **= Operator

The Exponentiation Assignment Operator raises a variable to the power of the operand.

Exponentiation Assignment Example

let x = 10;
x **= 5;

## The /= Operator

The Division Assignment Operator divides a variable.

Division Assignment Example

let x = 10;
x /= 5;

### The %= Operator

The Remainder Assignment Operator assigns a remainder to a variable.

Remainder Assignment Example

let x = 10;
x %= 5;

## The <<= Operator

The Left Shift Assignment Operator left shifts a variable.

Left Shift Assignment Example

let x = -100;
x <<= 5;

## The >>= Operator

The Right Shift Assignment Operator right shifts a variable (signed).

Right Shift Assignment Example

let x = -100;
x >>= 5;

### The >>>= Operator

The Unsigned Right Shift Assignment Operator right shifts a variable (unsigned).

Unsigned Right Shift Assignment Example

let x = -100;
x >>>= 5;

### The &= Operator

The Bitwise AND Assignment Operator does a bitwise AND operation on two operands and assigns the result to the the variable.

Bitwise AND Assignment Example

let x = 10;
x &= 5;

 ### the |= Operator

The Bitwise OR Assignment Operator does a bitwise OR operation on two operands and assigns the result to the variable.

Bitwise OR Assignment Example

let x = 10;
x |= 5;

### The ^= Operator

The Bitwise XOR Assignment Operator does a bitwise XOR operation on two operands and assigns the result to the variable.

Bitwise XOR Assignment Example

let x = 10;
x ^= 5;

### The &&= Operator

The Logical AND assignment operator is used between two values.

If the first value is true, the second value is assigned.

Logical AND Assignment Example

let x = 10;
x &&= 5;


The &&= operator is an [ES2020 feature](https://www.w3schools.com/js/js_2020.asp).

### The ||= Operator

The Logical OR assignment operator is used between two values.

If the first value is false, the second value is assigned.

Logical OR Assignment Example

let x = 10;
x ||= 5;

The ||= operator is an [ES2020 feature](https://www.w3schools.com/js/js_2020.asp).

### The ??= Operator

The Nullish coalescing assignment operator is used between two values.

If the first value is undefined or null, the second value is assigned.

Nullish Coalescing Assignment Example

let x;
x ??= 5;

The ??= operator is an [ES2020 feature](https://www.w3schools.com/js/js_2020.asp).

# JavaScript Data Types

JavaScript has 8 Datatypes

1. String
2. Number
3. Bigint
4. Boolean
5. Undefined
6. Null
7. Symbol
8. Object

# The Object Datatype

The object data type can contain:

1. An object
2. An array
3. A date

Examples

// Numbers:
let length = 16;
let weight = 7.5;

// Strings:
let color = "Yellow";
let lastName = "Johnson";

// Booleans
let x = true;
let y = false;

// Object:
const person = {firstName:"John", lastName:"Doe"};

// Array object:
const cars = ["Saab", "Volvo", "BMW"];

// Date object:
const date = new Date("2022-03-25");

Note

A JavaScript variable can hold any type of data.

### The Concept of Data Types

In programming, data types is an important concept.

To be able to operate on variables, it is important to know something about the type.

Without data types, a computer cannot safely solve this:

let x = 16 + "Volvo";

Does it make any sense to add "Volvo" to sixteen? Will it produce an error or will it produce a result?

JavaScript will treat the example above as:

let x = "16" + "Volvo";

Note
When adding a number and a string, JavaScript will treat the number as a string.

Example

let x = 16 + "Volvo";

Example

let x = "Volvo" + 16;

JavaScript evaluates expressions from left to right. Different sequences can produce different results:

JavaScript:

let x = 16 + 4 + "Volvo";

Result:

`20Volvo`

JavaScript:

let x = "Volvo" + 16 + 4;

Result:

`Volvo164`

In the first example, JavaScript treats 16 and 4 as numbers, until it reaches "Volvo".

In the second example, since the first operand is a string, all operands are treated as strings.


## JavaScript Types are Dynamic

JavaScript has dynamic types. This means that the same variable can be used to hold different data types:

Example

let x;       // Now x is undefined
x = 5;       // Now x is a Number
x = "John";  // Now x is a String

## JavaScript Strings

A string (or a text string) is a series of characters like "John Doe".

Strings are written with quotes. You can use single or double quotes:

Example

// Using double quotes:
let carName1 = "Volvo XC60";

// Using single quotes:
let carName2 = 'Volvo XC60';
You can use quotes inside a string, as long as they don't match the quotes surrounding the string:

Example

// Single quote inside double quotes:
let answer1 = "It's alright";

// Single quotes inside double quotes:
let answer2 = "He is called 'Johnny'";

// Double quotes inside single quotes:
let answer3 = 'He is called "Johnny"';

You will learn more about [strings](https://www.w3schools.com/js/js_strings.asp) later in this tutorial.

### JavaScript Numbers

All JavaScript numbers are stored as decimal numbers (floating point).

Numbers can be written with, or without decimals:

Example

// With decimals:
let x1 = 34.00;

// Without decimals:
let x2 = 34;

### Exponential Notation

Extra large or extra small numbers can be written with scientific (exponential) notation:

Example

let y = 123e5;    // 12300000
let z = 123e-5;   // 0.00123

**Note**

* Most programming languages have many number types:

* Whole numbers (integers):
* byte (8-bit), short (16-bit), int (32-bit), long (64-bit)

* Real numbers (floating-point):
* float (32-bit), double (64-bit).

* Javascript numbers are always one type:
* double (64-bit floating point).

* You will learn more about [numbers](https://www.w3schools.com/js/js_numbers.asp) later in this tutorial.

### JavaScript BigInt

All JavaScript numbers are stored in a a 64-bit floating-point format.

JavaScript BigInt is a new datatype ([ES2020](https://www.w3schools.com/js/js_2020.asp)) that can be used to store integer values that are too big to be represented by a normal JavaScript Number.

Example

let x = BigInt("123456789012345678901234567890");


You will learn more about [BigInt](https://www.w3schools.com/js/js_bigint.asp) later in this tutorial.

### JavaScript Booleans

Booleans can only have two values: true or false.

Example

let x = 5;
let y = 5;
let z = 6;
(x == y)       // Returns true
(x == z)       // Returns false

Booleans are often used in conditional testing.

You will learn more about [booleans](https://www.w3schools.com/js/js_booleans.asp) later in this tutorial.

### JavaScript Arrays

JavaScript arrays are written with square brackets.

Array items are separated by commas.

The following code declares (creates) an array called cars, containing three items (car names):

Example
const cars = ["Saab", "Volvo", "BMW"];


### JavaScript Objects

JavaScript objects are written with curly braces {}.

Object properties are written as name:value pairs, separated by commas.

Example

const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};

You will learn more about objects later in this tutorial.

### The typeof Operator

You can use the JavaScript typeof operator to find the type of a JavaScript variable.

The typeof operator returns the type of a variable or an expression:

Example

`typeof ""             // Returns "string"`
`typeof "John"         // Returns "string"`
`typeof "John Doe"     // Returns "string"`


Example

`typeof 0              // Returns "number"`
`typeof 314            // Returns "number"`
`typeof 3.14           // Returns "number"`
`typeof (3)            // Returns "number"`
`typeof (3 + 4)        // Returns "number"`

You will learn more about typeof later in this tutorial.

### Undefined

In JavaScript, a variable without a value, has the value undefined. The type is also undefined.

Example

let car;    // Value is undefined, type is undefined
Any variable can be emptied, by setting the value to undefined. The type will also be undefined.

Example

car = undefined;    // Value is undefined, type is undefined

### Empty Values

An empty value has nothing to do with undefined.

An empty string has both a legal value and a type.

Example

let car = "";    // The value is "", the typeof is "string"


# JavaScript Functions

A JavaScript function is a block of code designed to perform a particular task.

A JavaScript function is executed when "something" invokes it (calls it).


Example

// Function to compute the product of p1 and p2
function myFunction(p1, p2) {
  return p1 * p2;
}

JavaScript Function Syntax
A JavaScript function is defined with the function keyword, followed by a name, followed by parentheses ().

Function names can contain letters, digits, underscores, and dollar signs (same rules as variables).

The parentheses may include parameter names separated by commas:
(_**parameter1, parameter2**_, ...)

The code to be executed, by the function, is placed inside curly brackets: {}

function name(parameter1, parameter2, parameter3) {
  // code to be executed
}

Function parameters are listed inside the parentheses () in the function definition.

Function arguments are the values received by the function when it is invoked.

Inside the function, the arguments (the parameters) behave as local variables.

## Function Invocation

The code inside the function will execute when "something" invokes (calls) the function:

* When an event occurs (when a user clicks a button)
* When it is invoked (called) from JavaScript code
* Automatically (self invoked)

You will learn a lot more about function invocation later in this tutorial.

## Function Return

When JavaScript reaches a return statement, the function will stop executing.

If the function was invoked from a statement, JavaScript will "return" to execute the code after the invoking statement.

Functions often compute a return value. The return value is "returned" back to the "caller":

Example

Calculate the product of two numbers, and return the result:

// Function is called, the return value will end up in x
let x = myFunction(4, 3);

function myFunction(a, b) {
// Function returns the product of a and b
  return a * b;
}

## Why Functions?

With functions you can reuse code

You can write code that can be used many times.

You can use the same code with different arguments, to produce different results.

## The () Operator

The () operator invokes (calls) the function:

Example

Convert Fahrenheit to Celsius:

function toCelsius(fahrenheit) {
  return (5/9) * (fahrenheit-32);
}

let value = toCelsius(77);

Accessing a function with incorrect parameters can return an incorrect answer:

Example

function toCelsius(fahrenheit) {
  return (5/9) * (fahrenheit-32);
}

let value = toCelsius();
Accessing a function without () returns the function and not the function result:

Example

function toCelsius(fahrenheit) {
  return (5/9) * (fahrenheit-32);
}

let value = toCelsius;

Note

As you see from the examples above, toCelsius refers to the function object, and toCelsius() refers to the function result.

## Functions Used as Variable Values

Functions can be used the same way as you use variables, in all types of formulas, assignments, and calculations.

Example

Instead of using a variable to store the return value of a function:

let x = toCelsius(77);
let text = "The temperature is " + x + " Celsius";

You can use the function directly, as a variable value:

let text = "The temperature is " + toCelsius(77) + " Celsius";

You will learn a lot more about functions later in this tutorial.

## Local Variables

Variables declared within a JavaScript function, become LOCAL to the function.

Local variables can only be accessed from within the function.

Example

// code here can NOT use carName

function myFunction() {
  let carName = "Volvo";
  // code here CAN use carName
}

// code here can NOT use carName
Since local variables are only recognized inside their functions, variables with the same name can be used in different functions.

Local variables are created when a function starts, and deleted when the function is completed.

# JavaScript Objects

Real Life Objects, Properties, and Methods
In real life, a car is an object.

A car has properties like weight and color, and methods like start and stop:

<html>
<body>
<!--StartFragment-->
Properties | Methods
-- | --
  | car.name = Fiatcar.model = 500car.weight = 850kgcar.color = white | car.start()car.drive()car.brake()car.stop()

<!--EndFragment-->
</body>
</html>

All cars have the same properties, but the property values differ from car to car.

All cars have the same methods, but the methods are performed at different times.

## JavaScript Objects

You have already learned that JavaScript variables are containers for data values.

This code assigns a simple value (Fiat) to a variable named car:

`let car = "Fiat";`


Objects are variables too. But objects can contain many values.

This code assigns many values (Fiat, 500, white) to a variable named car:

`const car = {type:"Fiat", model:"500", color:"white"};`

The values are written as name:value pairs (name and value separated by a colon).

It is a common practice to declare objects with the const keyword.

Learn more about using const with objects in the chapter: [JS Const](https://www.w3schools.com/js/js_const.asp).

## Object Definition

You define (and create) a JavaScript object with an object literal:

Example

const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};

Spaces and line breaks are not important. An object definition can span multiple lines:

Example

const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};


## Object Properties

The name:values pairs in JavaScript objects are called properties:

<html>
<body>
<!--StartFragment-->
Property | Property Value
-- | --
firstName | John
lastName | Doe
age | 50
eyeColor | blue

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Accessing Object Properties

You can access object properties in two ways:

objectName.propertyName
or

objectName["propertyName"]

**Example1**

person.lastName;

**Example2**

person["lastName"];

JavaScript objects are containers for named values called properties.

## Object Methods

Objects can also have methods.

Methods are actions that can be performed on objects.

Methods are stored in properties as function definitions.

<html>
<body>
<!--StartFragment-->
Property | Property Value
-- | --
firstName | John
lastName | Doe
age | 50
eyeColor | blue
fullName | function() {return this.firstName + " " + this.lastName;}

<!--EndFragment-->
</body>
</html>

A method is a function stored as a property.

Example

const person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};

In the example above, this refers to the person object.

I.E. this.firstName means the firstName property of this.

I.E. this.firstName means the firstName property of person.

## What is this?

In JavaScript, the this keyword refers to an object.

Which object depends on how this is being invoked (used or called).

The this keyword refers to different objects depending on how it is used:

<html>
<body>
<!--StartFragment-->
In an object method, this refers to the object.
--
Alone, this refers to the global object.
In a function, this refers to the global object.
In a function, in strict mode, this is undefined.
In an event, this refers to the element that received the event.
Methods like call(), apply(), and bind() can refer this to any object.

<!--EndFragment-->
</body>
</html>

Note
this is not a variable. It is a keyword. You cannot change the value of this.

See Also:
 
[The JavaScript this Tutorial](https://www.w3schools.com/js/js_this.asp)

## The **this** Keyword

In a function definition, this refers to the "owner" of the function.

In the example above, this is the person object that "owns" the fullName function.

In other words, this.firstName means the firstName property of this object.

Learn more about this in [The JavaScript this Tutorial](https://www.w3schools.com/js/js_this.asp).

## Accessing Object Methods

You access an object method with the following syntax:

`objectName.methodName()`


Example

name = person.fullName();

If you access a method without the () parentheses, it will return the function definition:

Example

name = person.fullName;

## Do Not Declare Strings, Numbers, and Booleans as Objects!

When a JavaScript variable is declared with the keyword "`new`", the variable is created as an object:

x = new String();        // Declares x as a String object
y = new Number();        // Declares y as a Number object
z = new Boolean();       // Declares z as a Boolean object

Avoid `String`, `Number`, and `Boolean` objects. They complicate your code and slow down execution speed.

You will learn more about objects later in this tutorial.

# JavaScript Events

HTML events are "things" that happen to HTML elements.

When JavaScript is used in HTML pages, JavaScript can "react" on these events.

## HTML Events

An HTML event can be something the browser does, or something a user does.

Here are some examples of HTML events:

* An HTML web page has finished loading
* An HTML input field was changed
* An HTML button was clicked

Often, when events happen, you may want to do something.

JavaScript lets you execute code when events are detected.

HTML allows event handler attributes, with JavaScript code, to be added to HTML elements.

With single quotes:

`<element event='some JavaScript'>`

With double quotes:

`<element event="some JavaScript">`

In the following example, an onclick attribute (with code), is added to a <button> element:

Example

`<button onclick="document.getElementById('demo').innerHTML = Date()">The time is?</button>`

In the example above, the JavaScript code changes the content of the element with id="demo".

In the next example, the code changes the content of its own element (using `this.innerHTML`):

Example

`<button onclick="this.innerHTML = Date()">The time is?</button>`

JavaScript code is often several lines long. It is more common to see event attributes calling functions:

Example

`<button onclick="displayDate()">The time is?</button>`

## Common HTML Events

Here is a list of some common HTML events:

<html>
<body>
<!--StartFragment-->
Event | Description
-- | --
onchange | An HTML element has been changed
onclick | The user clicks an HTML element
onmouseover | The user moves the mouse over an HTML element
onmouseout | The user moves the mouse away from an HTML element
onkeydown | The user pushes a keyboard key
onload | The browser has finished loading the page

<!--EndFragment-->
</body>
</html>

The list is much longer: [W3Schools JavaScript Reference HTML DOM Events](https://www.w3schools.com/jsref/dom_obj_event.asp).

## JavaScript Event Handlers

Event handlers can be used to handle and verify user input, user actions, and browser actions:

* Things that should be done every time a page loads
* Things that should be done when the page is closed
* Action that should be performed when a user clicks a button
* Content that should be verified when a user inputs data
* And more ...

Many different methods can be used to let JavaScript work with events:

* HTML event attributes can execute JavaScript code directly
* HTML event attributes can call JavaScript functions
* You can assign your own event handler functions to HTML elements
* You can prevent events from being sent or being handled
* And more ...

You will learn a lot more about events and event handlers in the HTML DOM chapters.

# JavaScript Strings

JavaScript strings are for storing and manipulating text.

A JavaScript string is zero or more characters written inside quotes.

Example

let text = "John Doe";
You can use single or double quotes:

Example

let carName1 = "Volvo XC60";  // Double quotes
let carName2 = 'Volvo XC60';  // Single quotes
You can use quotes inside a string, as long as they don't match the quotes surrounding the string:

Example

let answer1 = "It's alright";
let answer2 = "He is called 'Johnny'";
let answer3 = 'He is called "Johnny"';


## String Length

To find the length of a string, use the built-in `length `property:

Example

let text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let length = text.length;


## Escape Character

Because strings must be written within quotes, JavaScript will misunderstand this string:

let text = "We are the so-called "Vikings" from the north.";
The string will be chopped to "We are the so-called ".

The solution to avoid this problem, is to use the backslash escape character.

The backslash `(\)` escape character turns special characters into string characters:

<html>
<body>
<!--StartFragment-->
Code | Result | Description
-- | -- | --
\' | ' | Single quote
\" | " | Double quote
\\ | \ | Backslash

<!--EndFragment-->
</body>
</html>

The sequence \"  inserts a double quote in a string:

Example

let text = "We are the so-called \"Vikings\" from the north.";

The sequence \'  inserts a single quote in a string:

Example

let text= 'It\'s alright.';

The sequence \\  inserts a backslash in a string:

Example

let text = "The character \\ is called backslash.";

Six other escape sequences are valid in JavaScript:

<html>
<body>
<!--StartFragment-->
Code | Result
-- | --
\b | Backspace
\f | Form Feed
\n | New Line
\r | Carriage Return
\t | Horizontal Tabulator
\v | Vertical Tabulator

<!--EndFragment-->
</body>
</html>

The 6 escape characters above were originally designed to control typewriters, teletypes, and fax machines. They do not make any sense in HTML.

## Breaking Long Code Lines

For best readability, programmers often like to avoid code lines longer than 80 characters.

If a JavaScript statement does not fit on one line, the best place to break it is after an operator:

Example

`document.getElementById("demo").innerHTML =`
`"Hello Dolly!";`

You can also break up a code line within a text string with a single backslash:

Example

`document.getElementById("demo").innerHTML = "Hello \`
`Dolly!";`

The \ method is not the preferred method. It might not have universal support.
Some browsers do not allow spaces behind the \ character.

A safer way to break up a string, is to use string addition:

Example

`document.getElementById("demo").innerHTML = "Hello " +`
`"Dolly!";`

You cannot break up a code line with a backslash:

Example

`document.getElementById("demo").innerHTML = \`
`"Hello Dolly!";`

## JavaScript Strings as Objects

Normally, JavaScript strings are primitive values, created from literals:

let x = "John";

But strings can also be defined as objects with the keyword new:

let y = new String("John");

Example

let x = "John";
let y = new String("John");

Do not create Strings objects.

The new keyword complicates the code and slows down execution speed.

String objects can produce unexpected results:

When using the == operator, x and y are equal:

let x = "John";
let y = new String("John");

When using the === operator, x and y are not equal:

let x = "John";
let y = new String("John");

Note the difference between (x==y) and (x===y).

(x == y) true or false?

let x = new String("John");
let y = new String("John");

(x === y) true or false?

let x = new String("John");
let y = new String("John");

Comparing two JavaScript objects always returns false.

## Complete String Reference

For a complete String reference, go to our:

[Complete JavaScript String Reference](https://www.w3schools.com/jsref/jsref_obj_string.asp).

The reference contains descriptions and examples of all string properties and methods.

# JavaScript String Methods

<html>
<body>
<!--StartFragment-->
String lengthString slice()String substring()String substr()String replace()String replaceAll()String toUpperCase()String toLowerCase()String concat() | String trim()String trimStart()String trimEnd()String padStart()String padEnd()String charAt()String charCodeAt()String split()
-- | --


<!--EndFragment-->
</body>
</html>

Note
String search methods are covered in the next chapter.

## JavaScript String Length

The length property returns the length of a string:

Example
let text = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
let length = text.length;
Extracting String Parts

There are 3 methods for extracting a part of a string:

* slice(start, end)
* substring(start, end)
* substr(start, length)

## JavaScript String slice()

slice() extracts a part of a string and returns the extracted part in a new string.

The method takes 2 parameters: start position, and end position (end not included).

Example

Slice out a portion of a string from position 7 to position 13:

let text = "Apple, Banana, Kiwi";
let part = text.slice(7, 13);

Note
JavaScript counts positions from zero.

First position is 0.

Second position is 1.

Examples

If you omit the second parameter, the method will slice out the rest of the string:

let text = "Apple, Banana, Kiwi";
let part = text.slice(7);

If a parameter is negative, the position is counted from the end of the string:

let text = "Apple, Banana, Kiwi";
let part = text.slice(-12);

This example slices out a portion of a string from position -12 to position -6:

let text = "Apple, Banana, Kiwi";
let part = text.slice(-12, -6);

## JavaScript String substring()

substring() is similar to slice().

The difference is that start and end values less than 0 are treated as 0 in substring().

Example

let str = "Apple, Banana, Kiwi";
let part = str.substring(7, 13);
If you omit the second parameter, substring() will slice out the rest of the string.

## JavaScript String substr()

substr() is similar to slice().

The difference is that the second parameter specifies the length of the extracted part.

Example

let str = "Apple, Banana, Kiwi";
let part = str.substr(7, 6);

If you omit the second parameter, substr() will slice out the rest of the string.

Example

let str = "Apple, Banana, Kiwi";
let part = str.substr(7);
If the first parameter is negative, the position counts from the end of the string.

Example

let str = "Apple, Banana, Kiwi";
let part = str.substr(-4);

## Replacing String Content
The replace() method replaces a specified value with another value in a string:

Example

let text = "Please visit Microsoft!";
let newText = text.replace("Microsoft", "W3Schools");

**### Note**
The replace() method does not change the string it is called on.

The replace() method returns a new string.

The replace() method replaces only the first match

If you want to replace all matches, use a regular expression with the /g flag set. See examples below.

By default, the replace() method replaces only the first match:

Example

let text = "Please visit Microsoft and Microsoft!";
let newText = text.replace("Microsoft", "W3Schools");

By default, the replace() method is case sensitive. Writing MICROSOFT (with upper-case) will not work:

Example

let text = "Please visit Microsoft!";
let newText = text.replace("MICROSOFT", "W3Schools");

To replace case insensitive, use a regular expression with an /i flag (insensitive):

Example

let text = "Please visit Microsoft!";
let newText = text.replace(/MICROSOFT/i, "W3Schools");

**### Note**

Regular expressions are written without quotes.

To replace all matches, use a regular expression with a /g flag (global match):

Example
let text = "Please visit Microsoft and Microsoft!";
let newText = text.replace(/Microsoft/g, "W3Schools");

**### Note**

You will learn a lot more about regular expressions in the chapter [JavaScript Regular Expressions](https://www.w3schools.com/js/js_regexp.asp).

# JavaScript String ReplaceAll()

In 2021, JavaScript introduced the string method replaceAll():

Example

text = text.replaceAll("Cats","Dogs");
text = text.replaceAll("cats","dogs");
The replaceAll() method allows you to specify a regular expression instead of a string to be replaced.

If the parameter is a regular expression, the global flag (g) must be set, otherwise a TypeError is thrown.

Example

text = text.replaceAll(/Cats/g,"Dogs");
text = text.replaceAll(/cats/g,"dogs");

### **Note**
replaceAll() is an [ES2021](https://www.w3schools.com/js/js_2021.asp) feature.

replaceAll() does not work in Internet Explorer.

## Converting to Upper and Lower Case

A string is converted to upper case with toUpperCase():

A string is converted to lower case with toLowerCase():

## JavaScript String toUpperCase()

Example

let text1 = "Hello World!";
let text2 = text1.toUpperCase();

## JavaScript String toLowerCase()

Example

let text1 = "Hello World!";       // String
let text2 = text1.toLowerCase();  // text2 is text1 converted to lower

## JavaScript String concat()

concat() joins two or more strings:

Example

let text1 = "Hello";
let text2 = "World";
let text3 = text1.concat(" ", text2);
The concat() method can be used instead of the plus operator. These two lines do the same:

Example

text = "Hello" + " " + "World!";
text = "Hello".concat(" ", "World!");
Note
All string methods return a new string. They don't modify the original string.

Formally said:

Strings are immutable: Strings cannot be changed, only replaced.

## JavaScript String trim()

The trim() method removes whitespace from both sides of a string:

Example

let text1 = "      Hello World!      ";
let text2 = text1.trim();

## JavaScript String trimStart()

[ECMAScript 2019](https://www.w3schools.com/js/js_2019.asp) added the String method trimStart() to JavaScript.

The trimStart() method works like trim(), but removes whitespace only from the start of a string.

Example

let text1 = "     Hello World!     ";
let text2 = text1.trimStart();

JavaScript String trimStart() is supported in all modern browsers since January 2020:

<html>
<body>
<!--StartFragment-->
  |   |   |  
-- | -- | -- | --
Chrome 66 | Edge 79 | Firefox 61 | Safari 12 | Opera 50
Apr 2018 | Jan 2020 | Jun 2018 | Sep 2018 | May 2018

<!--EndFragment-->
</body>
</html>

## JavaScript String trimEnd()

[ECMAScript 2019](https://www.w3schools.com/js/js_2019.asp) added the string method trimEnd() to JavaScript.

The trimEnd() method works like trim(), but removes whitespace only from the end of a string.

Example

let text1 = "     Hello World!     ";
let text2 = text1.trimEnd();

JavaScript String trimEnd() is supported in all modern browsers since January 2020:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Chrome 66 | Edge 79 | Firefox 61 | Safari 12 | Opera 50
-- | -- | -- | -- | --
Apr 2018 | Jan 2020 | Jun 2018 | Sep 2018 | May 2018

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## JavaScript String Padding

[ECMAScript 2017](https://www.w3schools.com/js/js_2017.asp) added two new string methods to JavaScript: padStart() and padEnd() to support padding at the beginning and at the end of a string.

## JavaScript String padStart()

The padStart() method pads a string from the start.

It pads a string with another string (multiple times) until it reaches a given length.

Examples

Pad a string with "0" until it reaches the length 4:

let text = "5";
let padded = text.padStart(4,"0");
Pad a string with "x" until it reaches the length 4:

let text = "5";
let padded = text.padStart(4,"x");

Note
The padStart() method is a string method.

To pad a number, convert the number to a string first.

See the example below.

Example

let numb = 5;
let text = numb.toString();
let padded = text.padStart(4,"0");

## Browser Support
padStart() is an [ECMAScript 2017](https://www.w3schools.com/js/js_2017.asp) feature.

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

padStart() is not supported in Internet Explorer.

## JavaScript String padEnd()

The padEnd() method pads a string from the end.

It pads a string with another string (multiple times) until it reaches a given length.

Examples

let text = "5";
let padded = text.padEnd(4,"0");
let text = "5";
let padded = text.padEnd(4,"x");

Note
The padEnd() method is a string method.

To pad a number, convert the number to a string first.

See the example below.

Example

let numb = 5;
let text = numb.toString();
let padded = text.padEnd(4,"0");

## Browser Support

padEnd() is an [ECMAScript 2017](https://www.w3schools.com/js/js_2017.asp) feature.

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

padEnd() is not supported in Internet Explorer.

## Extracting String Characters

There are 3 methods for extracting string characters:

* charAt(position)
* charCodeAt(position)
* Property access [ ]

## JavaScript String charAt()

The charAt() method returns the character at a specified index (position) in a string:

Example

let text = "HELLO WORLD";
let char = text.charAt(0);

## JavaScript String charCodeAt()

The charCodeAt() method returns the unicode of the character at a specified index in a string:

The method returns a UTF-16 code (an integer between 0 and 65535).

Example

let text = "HELLO WORLD";
let char = text.charCodeAt(0);

## Property Access

ECMAScript 5 (2009) allows property access [ ] on strings:

Example

let text = "HELLO WORLD";
let char = text[0];

Note
Property access might be a little unpredictable:

* It makes strings look like arrays (but they are not)
* If no character is found, [ ] returns undefined, while charAt() returns an empty string.
* It is read only. str[0] = "A" gives no error (but does not work!)

Example

let text = "HELLO WORLD";
text[0] = "A";    // Gives no error, but does not work

## Converting a String to an Array

If you want to work with a string as an array, you can convert it to an array.

## JavaScript String split()

A string can be converted to an array with the split() method:

Example

text.split(",")    // Split on commas
text.split(" ")    // Split on spaces
text.split("|")    // Split on pipe

If the separator is omitted, the returned array will contain the whole string in index [0].

If the separator is "", the returned array will be an array of single characters:

Example

text.split("")

## Complete String Reference

For a complete String reference, go to our:

[Complete JavaScript String Reference](https://www.w3schools.com/jsref/jsref_obj_string.asp).

The reference contains descriptions and examples of all string properties and methods.

# JavaScript String Search

## String Search Methods

* String indexOf()
* String lastIndexOf()
* String search()
* String match()
* String matchAll()
* String includes()
* String startsWith()
* String endsWith()

## JavaScript String indexOf()

The indexOf() method returns the index (position) the first occurrence of a string in a string:

Example

let text = "Please locate where 'locate' occurs!";
let index = text.indexOf("locate");

**Note**

JavaScript counts positions from zero.

0 is the first position in a string, 1 is the second, 2 is the third, ...

## JavaScript String lastIndexOf()

The lastIndexOf() method returns the index of the last occurrence of a specified text in a string:

Example

let text = "Please locate where 'locate' occurs!";
let index = text.lastIndexOf("locate");
Both indexOf(), and lastIndexOf() return -1 if the text is not found:

Example

let text = "Please locate where 'locate' occurs!";
let index = text.lastIndexOf("John");
Both methods accept a second parameter as the starting position for the search:

Example

let text = "Please locate where 'locate' occurs!";
let index = text.indexOf("locate", 15);
The lastIndexOf() methods searches backwards (from the end to the beginning), meaning: if the second parameter is 15, the search starts at position 15, and searches to the beginning of the string.

Example

let text = "Please locate where 'locate' occurs!";
text.lastIndexOf("locate", 15);

## JavaScript String search()

The search() method searches a string for a string (or a regular expression) and returns the position of the match:

Examples

let text = "Please locate where 'locate' occurs!";
text.search("locate");
let text = "Please locate where 'locate' occurs!";
text.search(/locate/);

## Did You Notice?

The two methods, indexOf() and search(), are equal?

They accept the same arguments (parameters), and return the same value?

The two methods are NOT equal. These are the differences:

* The search() method cannot take a second start position argument.
* The indexOf() method cannot take powerful search values (regular expressions).

You will learn more about regular expressions in a later chapter.

## JavaScript String match()

The match() method returns an array containing the results of matching a string against a string (or a regular expression).

Examples

Perform a search for "ain":

let text = "The rain in SPAIN stays mainly in the plain";
text.match("ain");

Perform a search for "ain":

let text = "The rain in SPAIN stays mainly in the plain";
text.match(/ain/);

Perform a global search for "ain":

let text = "The rain in SPAIN stays mainly in the plain";
text.match(/ain/g);

Perform a global, case-insensitive search for "ain":

let text = "The rain in SPAIN stays mainly in the plain";
text.match(/ain/gi);

### Note
If a regular expression does not include the g modifier (global search), match() will return only the first match in the string.

Read more about regular expressions in the chapter [JS RegExp](https://www.w3schools.com/js/js_regexp.asp).

## JavaScript String matchAll()

The matchAll() method returns an iterator containing the results of matching a string against a string (or a regular expression).

Example

const iterator = text.matchAll("Cats");

If the parameter is a regular expression, the global flag (g) must be set, otherwise a TypeError is thrown.

Example

const iterator = text.matchAll(/Cats/g);

If you want to search case insensitive, the insensitive flag (i) must be set:

Example

const iterator = text.matchAll(/Cats/gi);

### Notes

matchAll() is an [ES2020](https://www.w3schools.com/js/js_2020.asp) feature.

matchAll() does not work in Internet Explorer.

## JavaScript String includes()

The includes() method returns true if a string contains a specified value.

Otherwise it returns false.

Examples

Check if a string includes "world":

let text = "Hello world, welcome to the universe.";
text.includes("world");

Check if a string includes "world". Start at position 12:

let text = "Hello world, welcome to the universe.";
text.includes("world", 12);

### Notes

includes() is case sensitive.

includes() is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp).

includes() is not supported in Internet Explorer.

## JavaScript String startsWith()

The startsWith() method returns true if a string begins with a specified value.

Otherwise it returns false:

Examples

Returns true:

let text = "Hello world, welcome to the universe.";
text.startsWith("Hello");

Returns false:

let text = "Hello world, welcome to the universe.";
text.startsWith("world")

A start position for the search can be specified:

Returns false:

let text = "Hello world, welcome to the universe.";
text.startsWith("world", 5)

Returns true:

let text = "Hello world, welcome to the universe.";
text.startsWith("world", 6)

Notes

startsWith() is case sensitive.

startsWith() is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp).

startsWith() is not supported in Internet Explorer.

## JavaScript String endsWith()

The endsWith() method returns true if a string ends with a specified value.

Otherwise it returns false:

Examples

Check if a string ends with "Doe":

let text = "John Doe";
text.endsWith("Doe");
Check if the 11 first characters of a string ends with "world":

let text = "Hello world, welcome to the universe.";
text.endsWith("world", 11);

### Notes

endsWith() is case sensitive.

endsWith() is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp).

endsWith() is not supported in Internet Explorer.

### Complete String Reference

For a complete String reference, go to our:

[Complete JavaScript String Reference](https://www.w3schools.com/jsref/jsref_obj_string.asp).

The reference contains descriptions and examples of all string properties and methods.

# JavaScript Template Literals

Synonyms:

* Template Literals
* Template Strings
* String Templates
* Back-Tics Syntax

## Back-Tics Syntax

**Template Literals** use back-ticks (``) rather than the quotes ("") to define a string:

Example

let text = `Hello World!`;


## Quotes Inside Strings

With **template literals**, you can use both single and double quotes inside a string:

Example

let text = `He's often called "Johnny"`;


## Multiline Strings

**Template literals** allows multiline strings:

Example

`let text =`
``The quick`
`brown fox`
`jumps over`
`the lazy dog`;`

## Interpolation

**Template literals** provide an easy way to interpolate variables and expressions into strings.

The method is called string interpolation.

The syntax is:

`${...}`


## Variable Substitutions

**Template literals** allow variables in strings:

Example

`let firstName = "John";`
`let lastName = "Doe";`

`let text = `Welcome ${firstName}, ${lastName}!`;`


Automatic replacing of variables with real values is called **string interpolation**.

## Expression Substitution

**Template literals** allow expressions in strings:

Automatic replacing of variables with real values is called string interpolation.

Example

`let price = 10;`
`let VAT = 0.25;`

`let total = `Total: ${(price * (1 + VAT)).toFixed(2)}`;`

Automatic replacing of expressions with real values is called string interpolation.

## HTML Templates

Example

`let header = "Templates Literals";`
`let tags = ["template literals", "javascript", "es6"];`

`let html = `<h2>${header}</h2><ul>`;`
`for (const x of tags) {`
  `html += `<li>${x}</li>`;`
`}`

`html += `</ul>`;`

## Browser Support

Template Literals is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

Template Literals is not supported in Internet Explorer.

### Complete String Reference

For a complete String reference, go to our:

[Complete JavaScript String Reference](https://www.w3schools.com/jsref/jsref_obj_string.asp).

The reference contains descriptions and examples of all string properties and methods.

## JavaScript Numbers

JavaScript has only one type of number. Numbers can be written with or without decimals.

Example

let x = 3.14;    // A number with decimals
let y = 3;       // A number without decimals

Extra large or extra small numbers can be written with scientific (exponent) notation:

Example

let x = 123e5;    // 12300000
let y = 123e-5;   // 0.00123

## JavaScript Numbers are Always 64-bit Floating Point

Unlike many other programming languages, JavaScript does not define different types of numbers, like integers, short, long, floating-point etc.

JavaScript numbers are always stored as double precision floating point numbers, following the international IEEE 754 standard.

This format stores numbers in 64 bits, where the number (the fraction) is stored in bits 0 to 51, the exponent in bits 52 to 62, and the sign in bit 63:

<html>
<body>
<!--StartFragment-->
Value (aka Fraction/Mantissa) | Exponent | Sign
-- | -- | --
52 bits (0 - 51) | 11 bits (52 - 62) | 1 bit (63)

<!--EndFragment-->
</body>
</html>

## Integer Precision

Integers (numbers without a period or exponent notation) are accurate up to 15 digits.

Example

let x = 999999999999999;   // x will be 999999999999999
let y = 9999999999999999;  // y will be 10000000000000000

The maximum number of decimals is 17.

## Floating Precision

Floating point arithmetic is not always 100% accurate:

let x = 0.2 + 0.1;

To solve the problem above, it helps to multiply and divide:

let x = (0.2 * 10 + 0.1 * 10) / 10;

## Adding Numbers and Strings

WARNING !!

JavaScript uses the + operator for both addition and concatenation.

Numbers are added. Strings are concatenated.

If you add two numbers, the result will be a number:

Example

let x = 10;
let y = 20;
let z = x + y;
If you add two strings, the result will be a string concatenation:

Example

let x = "10";
let y = "20";
let z = x + y;
If you add a number and a string, the result will be a string concatenation:

Example

let x = 10;
let y = "20";
let z = x + y;
If you add a string and a number, the result will be a string concatenation:

Example

let x = "10";
let y = 20;
let z = x + y;
A common mistake is to expect this result to be 30:

Example

let x = 10;
let y = 20;
let z = "The result is: " + x + y;

A common mistake is to expect this result to be 102030:

Example

let x = 10;
let y = 20;
let z = "30";
let result = x + y + z;
The JavaScript interpreter works from left to right.

First 10 + 20 is added because x and y are both numbers.

Then 30 + "30" is concatenated because z is a string.

## Numeric Strings

JavaScript strings can have numeric content:

let x = 100;         // x is a number

let y = "100";       // y is a string

JavaScript will try to convert strings to numbers in all numeric operations:

This will work:

let x = "100";
let y = "10";
let z = x / y;

This will also work:

let x = "100";
let y = "10";
let z = x * y;

And this will work:

let x = "100";
let y = "10";
let z = x - y;

But this will not work:

let x = "100";
let y = "10";
let z = x + y;

In the last example JavaScript uses the + operator to concatenate the strings.

## NaN - Not a Number

NaN is a JavaScript reserved word indicating that a number is not a legal number.

Trying to do arithmetic with a non-numeric string will result in NaN (Not a Number):

Example

let x = 100 / "Apple";

However, if the string is numeric, the result will be a number:

Example

let x = 100 / "10";
You can use the global JavaScript function isNaN() to find out if a value is a not a number:

Example

let x = 100 / "Apple";
isNaN(x);
Watch out for NaN. If you use NaN in a mathematical operation, the result will also be NaN:

Example

let x = NaN;
let y = 5;
let z = x + y;
Or the result might be a concatenation like NaN5:

Example

let x = NaN;
let y = "5";
let z = x + y;
NaN is a number: typeof NaN returns number:

Example

typeof NaN;
Infinity
Infinity (or -Infinity) is the value JavaScript will return if you calculate a number outside the largest possible number.

Example

let myNumber = 2;
// Execute until Infinity
while (myNumber != Infinity) {
  myNumber = myNumber * myNumber;
}
Division by 0 (zero) also generates Infinity:

Example

let x =  2 / 0;
let y = -2 / 0;
Infinity is a number: typeof Infinity returns number.


Example

typeof Infinity;
Hexadecimal
JavaScript interprets numeric constants as hexadecimal if they are preceded by 0x.

Example

let x = 0xFF;
Never write a number with a leading zero (like 07).
Some JavaScript versions interpret numbers as octal if they are written with a leading zero.

By default, JavaScript displays numbers as base 10 decimals.

But you can use the toString() method to output numbers from base 2 to base 36.

Hexadecimal is base 16. Decimal is base 10. Octal is base 8. Binary is base 2.

Example

let myNumber = 32;
myNumber.toString(32);
myNumber.toString(16);
myNumber.toString(12);
myNumber.toString(10);
myNumber.toString(8);
myNumber.toString(2);

## JavaScript Numbers as Objects

Normally JavaScript numbers are primitive values created from literals:

let x = 123;
But numbers can also be defined as objects with the keyword new:

let y = new Number(123);
Example
let x = 123;
let y = new Number(123);
Do not create Number objects.

The new keyword complicates the code and slows down execution speed.

Number Objects can produce unexpected results:

When using the == operator, x and y are equal:

let x = 500;
let y = new Number(500);
When using the === operator, x and y are not equal.

let x = 500;
let y = new Number(500);

Note the difference between (x==y) and (x===y).

(x == y) true or false?

let x = new Number(500);
let y = new Number(500);
(x === y) true or false?

let x = new Number(500);
let y = new Number(500);
Comparing two JavaScript objects always returns false.

## Complete JavaScript Number Reference

For a complete Number reference, visit our:

[Complete JavaScript Number Reference](https://www.w3schools.com/jsref/jsref_obj_number.asp).

The reference contains descriptions and examples of all Number properties and methods.

# JavaScript BigInt

JavaScript BigInt variables are used to store big integer values that are too big to be represented by a normal JavaScript Number.

## JavaScript Integer Accuracy

JavaScript integers are only accurate up to 15 digits:

Integer Precision
let x = 999999999999999;
let y = 9999999999999999;
In JavaScript, all numbers are stored in a 64-bit floating-point format (IEEE 754 standard).

With this standard, large integer cannot be exactly represented and will be rounded.

Because of this, JavaScript can only safely represent integers:

Up to 9007199254740991 +(253-1)

and

Down to -9007199254740991 -(253-1).

Integer values outside this range lose precision.

## How to Create a BigInt

To create a BigInt, append n to the end of an integer or call BigInt():

Examples

let x = 9999999999999999;
let y = 9999999999999999n;
let x = 1234567890123456789012345n;
let y = BigInt(1234567890123456789012345)

BigInt: A new JavaScript Datatype
The JavaScript typeof a BigInt is "bigint":

Example
let x = BigInt(999999999999999);
let type = typeof x;
BigInt is the second numeric data type in JavaScript (after Number).

With BigInt the total number of supported data types in JavaScript is 8:

1. String
1. Number
1. Bigint
1. Boolean
1. Undefined
1.  Null
1.  Symbol
1.  Object

## BigInt Operators
Operators that can be used on a JavaScript Number can also be used on a BigInt.

BigInt Multiplication Example
let x = 9007199254740995n;
let y = 9007199254740995n;
let z = x * y;

Notes
Arithmetic between a BigInt and a Number is not allowed (type conversion lose information).

Unsigned right shift (>>>) can not be done on a BigInt (it does not have a fixed width).

## BigInt Decimals

A BigInt can not have decimals.

BigInt Division Example

let x = 5n;
let y = x / 2;
// Error: Cannot mix BigInt and other types, use explicit conversion.
let x = 5n;
let y = Number(x) / 2;
BigInt Hex, Octal and Binary
BigInt can also be written in hexadecimal, octal, or binary notation:

BigInt Hex Example
let hex = 0x20000000000003n;
let oct = 0o400000000000000003n;
let bin = 0b100000000000000000000000000000000000000000000000000011n;

## Precision Curiosity


Rounding can compromise program security:

MAX_SAFE_INTEGER Example
9007199254740992 === 9007199254740993; // is true !!!

## Browser Support
BigInt is supported in all browsers since September 2020:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Chrome 67 | Edge 79 | Firefox 68 | Safari 14 | Opera 54
-- | -- | -- | -- | --
May 2018 | Jan 2020 | Jul 2019 | Sep 2020 | Jun 2018

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Minimum and Maximum Safe Integers

[ES6](https://www.w3schools.com/js/js_es6.asp) added max and min properties to the Number object:

* MAX_SAFE_INTEGER
* MIN_SAFE_INTEGER

MAX_SAFE_INTEGER Example
let x = Number.MAX_SAFE_INTEGER;
MIN_SAFE_INTEGER Example
let x = Number.MIN_SAFE_INTEGER;

## New Number Methods
[ES6](https://www.w3schools.com/js/js_es6.asp) also added 2 new methods to the Number object:

* Number.isInteger()
* Number.isSafeInteger()

## The Number.isInteger() Method

The Number.isInteger() method returns true if the argument is an integer.

Example: isInteger()
Number.isInteger(10);
Number.isInteger(10.5);
The Number.isSafeInteger() Method
A safe integer is an integer that can be exactly represented as a double precision number.

The Number.isSafeInteger() method returns true if the argument is a safe integer.

Example isSafeInteger()

Number.isSafeInteger(10);
Number.isSafeInteger(12345678901234567890);

Safe integers are all integers from -(253 - 1) to +(253 - 1).
This is safe: 9007199254740991. This is not safe: 9007199254740992.

#  JavaScript Number Methods

## JavaScript Number Methods

These number methods can be used on all JavaScript numbers:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
toString() | Returns a number as a string
toExponential() | Returns a number written in exponential notation
toFixed() | Returns a number written with a number of decimals
toPrecision() | Returns a number written with a specified length
ValueOf() | Returns a number as a number

<!--EndFragment-->
</body>
</html>

## The toString() Method

The toString() method returns a number as a string.

All number methods can be used on any type of numbers (literals, variables, or expressions):

Example

let x = 123;
x.toString();
(123).toString();
(100 + 23).toString();

## The toExponential() Method

toExponential() returns a string, with a number rounded and written using exponential notation.

A parameter defines the number of characters behind the decimal point:

Example

let x = 9.656;
x.toExponential(2);
x.toExponential(4);
x.toExponential(6);

The parameter is optional. If you don't specify it, JavaScript will not round the number.

## The toFixed() Method

toFixed() returns a string, with the number written with a specified number of decimals:

Example

let x = 9.656;
x.toFixed(0);
x.toFixed(2);
x.toFixed(4);
x.toFixed(6);

toFixed(2) is perfect for working with money.

## The toPrecision() Method

toPrecision() returns a string, with a number written with a specified length:

Example

let x = 9.656;
x.toPrecision();
x.toPrecision(2);
x.toPrecision(4);
x.toPrecision(6);

## The valueOf() Method

valueOf() returns a number as a number.

Example

let x = 123;
x.valueOf();
(123).valueOf();
(100 + 23).valueOf();

In JavaScript, a number can be a primitive value (typeof = number) or an object (typeof = object).

The valueOf() method is used internally in JavaScript to convert Number objects to primitive values.

There is no reason to use it in your code.

All JavaScript data types have a `valueOf()` and a `toString()` method.

## Converting Variables to Numbers

There are 3 JavaScript methods that can be used to convert a variable to a number:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
Number() | Returns a number converted from its argument.
parseFloat() | Parses its argument and returns a floating point number
parseInt() | Parses its argument and returns a whole number

<!--EndFragment-->
</body>
</html>

The methods above are not number methods. They are global JavaScript methods.

## The Number() Method

The Number() method can be used to convert JavaScript variables to numbers:

Example

Number(true);
Number(false);
Number("10");
Number("  10");
Number("10  ");
Number(" 10  ");
Number("10.33");
Number("10,33");
Number("10 33");
Number("John");

If the number cannot be converted, NaN (Not a Number) is returned.

## The Number() Method Used on Dates

Number() can also convert a date to a number.

Example

Number(new Date("1970-01-01"))

### Note
The Date() method returns the number of milliseconds since 1.1.1970.

The number of milliseconds between 1970-01-02 and 1970-01-01 is 86400000:

Example

Number(new Date("1970-01-02"))

Example

Number(new Date("2017-09-30"))

## The parseInt() Method

parseInt() parses a string and returns a whole number. Spaces are allowed. Only the first number is returned:

Example

parseInt("-10");
parseInt("-10.33");
parseInt("10");
parseInt("10.33");
parseInt("10 20 30");
parseInt("10 years");
parseInt("years 10");

If the number cannot be converted, NaN (Not a Number) is returned.

## The parseFloat() Method

parseFloat() parses a string and returns a number. Spaces are allowed. Only the first number is returned:

Example

parseFloat("10");
parseFloat("10.33");
parseFloat("10 20 30");
parseFloat("10 years");
parseFloat("years 10");

If the number cannot be converted, NaN (Not a Number) is returned.

## Number Object Methods

These **object methods** belong to the **Number** object:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
Number.isInteger() | Returns true if the argument is an integer
Number.isSafeInteger() | Returns true if the argument is a safe integer
Number.parseFloat() | Converts a string to a number
Number.parseInt() | Converts a string to a whole number

<!--EndFragment-->
</body>
</html>

## Number Methods Cannot be Used on Variables

The number methods above belong to the JavaScript Number Object.

These methods can only be accessed like Number.isInteger().

Using X.isInteger() where X is a variable, will result in an error:

`TypeError X.isInteger is not a function.`

## The Number.isInteger() Method

The `Number.isInteger()` method returns true if the argument is an integer.

Example

Number.isInteger(10);
Number.isInteger(10.5);

## The Number.isSafeInteger() Method

A safe integer is an integer that can be exactly represented as a double precision number.

The Number.isSafeInteger() method returns true if the argument is a safe integer.

Example

Number.isSafeInteger(10);
Number.isSafeInteger(12345678901234567890);

Safe integers are all integers from -(253 - 1) to +(253 - 1).
This is safe: 9007199254740991. This is not safe: 9007199254740992.

## The Number.parseFloat() Method

Number.parseFloat() parses a string and returns a number.

Spaces are allowed. Only the first number is returned:

Example

Number.parseFloat("10");
Number.parseFloat("10.33");
Number.parseFloat("10 20 30");
Number.parseFloat("10 years");
Number.parseFloat("years 10");

If the number cannot be converted, NaN (Not a Number) is returned.

### Note
The Number methods Number.parseInt() and Number.parseFloat()

are the same as the

Global methods parseInt() and parseFloat().

The purpose is modularization of globals (to make it easier to use the same JavaScript code outside the browser).

## The Number.parseInt() Method

Number.parseInt() parses a string and returns a whole number.

Spaces are allowed. Only the first number is returned:

Example

Number.parseInt("-10");
Number.parseInt("-10.33");
Number.parseInt("10");
Number.parseInt("10.33");
Number.parseInt("10 20 30");
Number.parseInt("10 years");
Number.parseInt("years 10");

If the number cannot be converted, `NaN` (Not a Number) is returned.

### Complete JavaScript Number Reference

For a complete Number reference, visit our:

[Complete JavaScript Number Reference](https://www.w3schools.com/jsref/jsref_obj_number.asp).

The reference contains descriptions and examples of all Number properties and methods.

#  JavaScript Number Properties

<html>
<body>
<!--StartFragment-->
Property | Description
-- | --
EPSILON | The difference between 1 and the smallest number > 1.
MAX_VALUE | The largest number possible in JavaScript
MIN_VALUE | The smallest number possible in JavaScript
MAX_SAFE_INTEGER | The maximum safe integer (253 - 1)
MIN_SAFE_INTEGER | The minimum safe integer -(253 - 1)
POSITIVE_INFINITY | Infinity (returned on overflow)
NEGATIVE_INFINITY | Negative infinity (returned on overflow)
NaN | A "Not-a-Number" value

<!--EndFragment-->
</body>
</html>

## JavaScript EPSILON

Number.EPSILON is the difference between the smallest floating point number greater than 1 and 1.

Example

let x = Number.EPSILON;

### Note

Number.EPSILON is an [ES6](https://www.w3schools.com/js/js_es6.asp) feature.

It does not work in Internet Explorer.

## JavaScript MAX_VALUE

Number.MAX_VALUE is a constant representing the largest possible number in JavaScript.

Example

let x = Number.MAX_VALUE;

### Number Properties Cannot be Used on Variables

Number properties belong to the JavaScript Number Object.

These properties can only be accessed as Number.MAX_VALUE.

Using x.MAX_VALUE, where x is a variable or a value, will return undefined:

Example

let x = 6;
x.MAX_VALUE

## JavaScript MIN_VALUE

Number.MIN_VALUE is a constant representing the lowest possible number in JavaScript.

Example

let x = Number.MIN_VALUE;

## JavaScript MAX_SAFE_INTEGER

Number.MAX_SAFE_INTEGER represents the maximum safe integer in JavaScript.

Number.MAX_SAFE_INTEGER is (253 - 1).

Example

let x = Number.MAX_SAFE_INTEGER;

## JavaScript MIN_SAFE_INTEGER

Number.MIN_SAFE_INTEGER represents the minimum safe integer in JavaScript.

Number.MIN_SAFE_INTEGER is -(253 - 1).

Example

let x = Number.MIN_SAFE_INTEGER;

### Note

MAX_SAFE_INTEGER and MIN_SAFE_INTEGER are [ES6](https://www.w3schools.com/js/js_es6.asp) features.

They do not work in Internet Explorer.

## JavaScript POSITIVE_INFINITY

Example

let x = Number.POSITIVE_INFINITY;

POSITIVE_INFINITY is returned on overflow:

let x = 1 / 0;

## JavaScript NEGATIVE_INFINITY

Example

let x = Number.NEGATIVE_INFINITY;

NEGATIVE_INFINITY is returned on overflow:

let x = -1 / 0;

## JavaScript NaN - Not a Number

NaN is a JavaScript reserved word for a number that is not a legal number.

Examples

let x = Number.NaN;

Trying to do arithmetic with a non-numeric string will result in NaN (Not a Number):

let x = 100 / "Apple";

### Complete JavaScript Number Reference

For a complete Number reference, visit our:

[Complete JavaScript Number Reference](https://www.w3schools.com/jsref/jsref_obj_number.asp).

The reference contains descriptions and examples of all Number properties and methods.

# JavaScript Arrays

An array is a special variable, which can hold more than one value:

const cars = ["Saab", "Volvo", "BMW"];

## Why Use Arrays?

If you have a list of items (a list of car names, for example), storing the cars in single variables could look like this:

let car1 = "Saab";
let car2 = "Volvo";
let car3 = "BMW";

However, what if you want to loop through the cars and find a specific one? And what if you had not 3 cars, but 300?

The solution is an array!

An array can hold many values under a single name, and you can access the values by referring to an index number.

## Creating an Array

Using an array literal is the easiest way to create a JavaScript Array.

Syntax:

const array_name = [item1, item2, ...];      

It is a common practice to declare arrays with the const keyword.

Learn more about const with arrays in the chapter: [JS Array Const](https://www.w3schools.com/js/js_array_const.asp).

Example

const cars = ["Saab", "Volvo", "BMW"];

Spaces and line breaks are not important. A declaration can span multiple lines:

Example

const cars = [
  "Saab",
  "Volvo",
  "BMW"
];

You can also create an array, and then provide the elements:

Example

const cars = [];
cars[0]= "Saab";
cars[1]= "Volvo";
cars[2]= "BMW";

## Using the JavaScript Keyword new

The following example also creates an Array, and assigns values to it:

Example

const cars = new Array("Saab", "Volvo", "BMW");

The two examples above do exactly the same.

There is no need to use `new Array().`

For simplicity, readability and execution speed, use the array literal method.

## Accessing Array Elements

You access an array element by referring to the index number:

const cars = ["Saab", "Volvo", "BMW"];
let car = cars[0];

**Note:** Array indexes start with 0.

[0] is the first element. [1] is the second element.

## Changing an Array Element

This statement changes the value of the first element in cars:

cars[0] = "Opel";
Example
const cars = ["Saab", "Volvo", "BMW"];
cars[0] = "Opel";

## Converting an Array to a String

The JavaScript method toString() converts an array to a string of (comma separated) array values.

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
document.getElementById("demo").innerHTML = fruits.toString();

Result:

Banana,Orange,Apple,Mango

## Access the Full Array

With JavaScript, the full array can be accessed by referring to the array name:

Example

const cars = ["Saab", "Volvo", "BMW"];
document.getElementById("demo").innerHTML = cars;

## Arrays are Objects

Arrays are a special type of objects. The typeof operator in JavaScript returns "object" for arrays.

But, JavaScript arrays are best described as arrays.

Arrays use numbers to access its "elements". In this example, person[0] returns John:

Array:

const person = ["John", "Doe", 46];

Objects use names to access its "members". In this example, person.firstName returns John:

Object:

const person = {firstName:"John", lastName:"Doe", age:46};

## Array Elements Can Be Objects

JavaScript variables can be objects. Arrays are special kinds of objects.

Because of this, you can have variables of different types in the same Array.

You can have objects in an Array. You can have functions in an Array. You can have arrays in an Array:

myArray[0] = Date.now;
myArray[1] = myFunction;
myArray[2] = myCars;

## Array Properties and Methods

The real strength of JavaScript arrays are the built-in array properties and methods:

cars.length   // Returns the number of elements
cars.sort()   // Sorts the array
Array methods are covered in the next chapters.

## The length Property

The length property of an array returns the length of an array (the number of array elements).

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let length = fruits.length;

The length property is always one more than the highest array index.

## Accessing the First Array Element

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fruit = fruits[0];

## Accessing the Last Array Element

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fruit = fruits[fruits.length - 1];

## Looping Array Elements

One way to loop through an array, is using a for loop:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fLen = fruits.length;

let text = "<ul>";
for (let i = 0; i < fLen; i++) {
  text += "<li>" + fruits[i] + "</li>";
}
text += "</ul>";

You can also use the Array.forEach() function:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];

let text = "<ul>";
fruits.forEach(myFunction);
text += "</ul>";

function myFunction(value) {
  text += "<li>" + value + "</li>";
}

## Adding Array Elements

The easiest way to add a new element to an array is using the push() method:

Example

const fruits = ["Banana", "Orange", "Apple"];
fruits.push("Lemon");  // Adds a new element (Lemon) to fruits

New element can also be added to an array using the length property:

Example

const fruits = ["Banana", "Orange", "Apple"];
fruits[fruits.length] = "Lemon";  // Adds "Lemon" to fruits

**WARNING !**

Adding elements with high indexes can create undefined "holes" in an array:

Example

const fruits = ["Banana", "Orange", "Apple"];
fruits[6] = "Lemon";  // Creates undefined "holes" in fruits

## Associative Arrays

Many programming languages support arrays with named indexes.

Arrays with named indexes are called associative arrays (or hashes).

JavaScript does not support arrays with named indexes.

In JavaScript, arrays always use numbered indexes.  

Example

const person = [];
person[0] = "John";
person[1] = "Doe";
person[2] = 46;
person.length;    // Will return 3
person[0];        // Will return "John"

**WARNING !!**

If you use named indexes, JavaScript will redefine the array to an object.

After that, some array methods and properties will produce incorrect results.

Example:

const person = [];
person["firstName"] = "John";
person["lastName"] = "Doe";
person["age"] = 46;
person.length;     // Will return 0
person[0];         // Will return undefined

## The Difference Between Arrays and Objects

In JavaScript, arrays use numbered indexes.  

In JavaScript, objects use named indexes.

Arrays are a special kind of objects, with numbered indexes.

## When to Use Arrays. When to use Objects.

* JavaScript does not support associative arrays.

* You should use objects when you want the element names to be strings (text).

* You should use arrays when you want the element names to be numbers.

## JavaScript new Array()

JavaScript has a built-in array constructor new Array().

But you can safely use [] instead.

These two different statements both create a new empty array named points:

const points = new Array();
const points = [];

These two different statements both create a new array containing 6 numbers:

const points = new Array(40, 100, 1, 5, 25, 10);
const points = [40, 100, 1, 5, 25, 10];

The new keyword can produce some unexpected results:

// Create an array with three elements:
const points = new Array(40, 100, 1);

// Create an array with two elements:
const points = new Array(40, 100);

// Create an array with one element ???
const points = new Array(40);  

A Common Error

const points = [40];
is not the same as:

const points = new Array(40);
// Create an array with one element:
const points = [40];

// Create an array with 40 undefined elements:
const points = new Array(40);  

## How to Recognize an Array

A common question is: How do I know if a variable is an array?

The problem is that the JavaScript operator typeof returns "object":

const fruits = ["Banana", "Orange", "Apple"];
let type = typeof fruits;

The typeof operator returns object because a JavaScript array is an object.

### Solution 1:

To solve this problem ECMAScript 5 (JavaScript 2009) defined a new method Array.isArray():

Array.isArray(fruits);

### Solution 2:

The instanceof operator returns true if an object is created by a given constructor:

const fruits = ["Banana", "Orange", "Apple"];

fruits instanceof Array;

### Complete Array Reference

For a complete Array reference, go to our:

[Complete JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp).

The reference contains descriptions and examples of all Array properties and methods.

# JavaScript Array Methods

<html>
<body>
<!--StartFragment-->
Array lengthArray toString()Array pop()Array push()Array shift()Array unshift() | Array join()Array delete()Array concat()Array flat()Array splice()Array slice()
-- | --
The methods are listed in the order they appear in this tutorial page

<!--EndFragment-->
</body>
</html>

## JavaScript Array length

The length property returns the length (size) of an array:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let size = fruits.length;

## JavaScript Array toString()

The JavaScript method toString() converts an array to a string of (comma separated) array values.

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
document.getElementById("demo").innerHTML = fruits.toString();

Result:

Banana,Orange,Apple,Mango

The join() method also joins all array elements into a string.

It behaves just like toString(), but in addition you can specify the separator:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
document.getElementById("demo").innerHTML = fruits.join(" * ");

Result:

Banana * Orange * Apple * Mango

## Popping and Pushing

When you work with arrays, it is easy to remove elements and add new elements.

This is what popping and pushing is:

Popping items out of an array, or pushing items into an array.

## JavaScript Array pop()

The pop() method removes the last element from an array:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.pop();

The pop() method returns the value that was "popped out":

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fruit = fruits.pop();

## JavaScript Array push()

The push() method adds a new element to an array (at the end):

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.push("Kiwi");

The push() method returns the new array length:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let length = fruits.push("Kiwi");

## Shifting Elements

Shifting is equivalent to popping, but working on the first element instead of the last.

## JavaScript Array shift()

The shift() method removes the first array element and "shifts" all other elements to a lower index.

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.shift();

The shift() method returns the value that was "shifted out":

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fruit = fruits.shift();

## JavaScript Array unshift()

The unshift() method adds a new element to an array (at the beginning), and "unshifts" older elements:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.unshift("Lemon");

The unshift() method returns the new array length:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.unshift("Lemon");

### Changing Elements

Array elements are accessed using their index number:

Array indexes start with 0:

[0] is the first array element
[1] is the second
[2] is the third ...

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits[0] = "Kiwi";

## JavaScript Array length

The length property provides an easy way to append a new element to an array:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits[fruits.length] = "Kiwi";

## JavaScript Array delete()

**Warning !**

Array elements can be deleted using the JavaScript operator delete.

Using delete leaves undefined holes in the array.

Use pop() or shift() instead.

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
delete fruits[0];

## Merging (Concatenating) Arrays

The concat() method creates a new array by merging (concatenating) existing arrays:

Example (Merging Two Arrays)

const myGirls = ["Cecilie", "Lone"];
const myBoys = ["Emil", "Tobias", "Linus"];

const myChildren = myGirls.concat(myBoys);
The concat() method does not change the existing arrays. It always returns a new array.

The concat() method can take any number of array arguments:

Example (Merging Three Arrays)

const arr1 = ["Cecilie", "Lone"];
const arr2 = ["Emil", "Tobias", "Linus"];
const arr3 = ["Robin", "Morgan"];
const myChildren = arr1.concat(arr2, arr3);

The concat() method can also take strings as arguments:

Example (Merging an Array with Values)

const arr1 = ["Emil", "Tobias", "Linus"];
const myChildren = arr1.concat("Peter"); 

## Flattening an Array

Flattening an array is the process of reducing the dimensionality of an array.

The flat() method creates a new array with sub-array elements concatenated to a specified depth.

Example

const myArr = [[1,2],[3,4],[5,6]];
const newArr = myArr.flat();

## Browser Support

JavaScript Array flat() is supported in all modern browsers since January 2020:

Chrome 69	Edge 79	Firefox 62	Safari 12	Opera 56
Sep 2018	Jan 2020	Sep 2018	Sep 2018	Sep 2018

## Splicing and Slicing Arrays

The splice() method adds new items to an array.

The slice() method slices out a piece of an array.

## JavaScript Array splice()

The splice() method can be used to add new items to an array:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.splice(2, 0, "Lemon", "Kiwi");

The first parameter (2) defines the position where new elements should be added (spliced in).

The second parameter (0) defines how many elements should be removed.

The rest of the parameters ("Lemon" , "Kiwi") define the new elements to be added.

The splice() method returns an array with the deleted items:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.splice(2, 2, "Lemon", "Kiwi");

## Using splice() to Remove Elements

With clever parameter setting, you can use splice() to remove elements without leaving "holes" in the array:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.splice(0, 1);

The first parameter (0) defines the position where new elements should be added (spliced in).

The second parameter (1) defines how many elements should be removed.

The rest of the parameters are omitted. No new elements will be added.

## JavaScript Array slice()

The slice() method slices out a piece of an array into a new array.

This example slices out a part of an array starting from array element 1 ("Orange"):

Example

const fruits = ["Banana", "Orange", "Lemon", "Apple", "Mango"];
const citrus = fruits.slice(1);

### Note

The slice() method creates a new array.

The slice() method does not remove any elements from the source array.

This example slices out a part of an array starting from array element 3 ("Apple"):

Example

const fruits = ["Banana", "Orange", "Lemon", "Apple", "Mango"];
const citrus = fruits.slice(3);
The slice() method can take two arguments like slice(1, 3).

The method then selects elements from the start argument, and up to (but not including) the end argument.

Example

const fruits = ["Banana", "Orange", "Lemon", "Apple", "Mango"];
const citrus = fruits.slice(1, 3);
If the end argument is omitted, like in the first examples, the slice() method slices out the rest of the array.

Example

const fruits = ["Banana", "Orange", "Lemon", "Apple", "Mango"];
const citrus = fruits.slice(2);

## Automatic toString()

JavaScript automatically converts an array to a comma separated string when a primitive value is expected.

This is always the case when you try to output an array.

These two examples will produce the same result:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
document.getElementById("demo").innerHTML = fruits.toString();

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
document.getElementById("demo").innerHTML = fruits;

### Note

All JavaScript objects have a toString() method.

## Finding Max and Min Values in an Array

There are no built-in functions for finding the highest or lowest value in a JavaScript array.

You will learn how you solve this problem in the next chapter of this tutorial.

## Sorting Arrays

Sorting arrays are covered in the next chapter of this tutorial.

### Complete Array Reference

For a complete Array reference, go to our:

[Complete JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp).

The reference contains descriptions and examples of all Array properties and methods.

# JavaScript Sorting Arrays

## Sorting an Array

The sort() method sorts an array alphabetically:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.sort();

## Reversing an Array

The reverse() method reverses the elements in an array.

You can use it to sort an array in descending order:

Example

const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.sort();
fruits.reverse();

## Numeric Sort

By default, the sort() function sorts values as strings.

This works well for strings ("Apple" comes before "Banana").

However, if numbers are sorted as strings, "25" is bigger than "100", because "2" is bigger than "1".

Because of this, the sort() method will produce incorrect result when sorting numbers.

You can fix this by providing a compare function:

Example

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return a - b});

Use the same trick to sort an array descending:

Example

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return b - a});

## The Compare Function

The purpose of the compare function is to define an alternative sort order.

The compare function should return a negative, zero, or positive value, depending on the arguments:

function(a, b){return a - b}

When the sort() function compares two values, it sends the values to the compare function, and sorts the values according to the returned (negative, zero, positive) value.

If the result is negative, a is sorted before b.

If the result is positive, b is sorted before a.

If the result is 0, no changes are done with the sort order of the two values.

Example:

The compare function compares all the values in the array, two values at a time (a, b).

When comparing 40 and 100, the sort() method calls the compare function(40, 100).

The function calculates 40 - 100 (a - b), and since the result is negative (-60),  the sort function will sort 40 as a value lower than 100.

You can use this code snippet to experiment with numerically and alphabetically sorting:

`<button onclick="myFunction1()">Sort Alphabetically</button>`
`<button onclick="myFunction2()">Sort Numerically</button>`

`<p id="demo"></p>`

`<script>`
`const points = [40, 100, 1, 5, 25, 10];`
`document.getElementById("demo").innerHTML = points;`

`function myFunction1() {`
  `points.sort();`
  `document.getElementById("demo").innerHTML = points;`
`}`

`function myFunction2() {`
  `points.sort(function(a, b){return a - b});`
  `document.getElementById("demo").innerHTML = points;`
`}`
`</script>`

## Sorting an Array in Random Order

Example

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(){return 0.5 - Math.random()});

## The Fisher Yates Method

The above example, array.sort(), is not accurate. It will favor some numbers over the others.

The most popular correct method, is called the Fisher Yates shuffle, and was introduced in data science as early as 1938!

In JavaScript the method can be translated to this:

Example
const points = [40, 100, 1, 5, 25, 10];

for (let i = points.length -1; i > 0; i--) {
  let j = Math.floor(Math.random() * (i+1));
  let k = points[i];
  points[i] = points[j];
  points[j] = k;
}

## Find the Lowest (or Highest) Array Value

There are no built-in functions for finding the max or min value in an array.

However, after you have sorted an array, you can use the index to obtain the highest and lowest values.

Sorting ascending:

Example
const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return a - b});
// now points[0] contains the lowest value
// and points[points.length-1] contains the highest value

Sorting descending:

Example

const points = [40, 100, 1, 5, 25, 10];
points.sort(function(a, b){return b - a});
// now points[0] contains the highest value
// and points[points.length-1] contains the lowest value

Sorting a whole array is a very inefficient method if you only want to find the highest (or lowest) value.

## Using Math.max() on an Array

You can use Math.max.apply to find the highest number in an array:

Example

function myArrayMax(arr) {
  return Math.max.apply(null, arr);
}

Math.max.apply(null, [1, 2, 3]) is equivalent to Math.max(1, 2, 3).

## Using Math.min() on an Array

You can use Math.min.apply to find the lowest number in an array:

Example

function myArrayMin(arr) {
  return Math.min.apply(null, arr);
}

Math.min.apply(null, [1, 2, 3]) is equivalent to Math.min(1, 2, 3).

## My Min / Max JavaScript Methods

The fastest solution is to use a "home made" method.

This function loops through an array comparing each value with the highest value found:

Example (Find Max)

function myArrayMax(arr) {
  let len = arr.length;
  let max = -Infinity;
  while (len--) {
    if (arr[len] > max) {
      max = arr[len];
    }
  }
  return max;
}

This function loops through an array comparing each value with the lowest value found:

Example (Find Min)

function myArrayMin(arr) {
  let len = arr.length;
  let min = Infinity;
  while (len--) {
    if (arr[len] < min) {
      min = arr[len];
    }
  }
  return min;
}

## Sorting Object Arrays

JavaScript arrays often contain objects:

Example

const cars = [
  {type:"Volvo", year:2016},
  {type:"Saab", year:2001},
  {type:"BMW", year:2010}
];

Even if objects have properties of different data types, the sort() method can be used to sort the array.

The solution is to write a compare function to compare the property values:

Example

cars.sort(function(a, b){return a.year - b.year});
Comparing string properties is a little more complex:

Example

cars.sort(function(a, b){
  let x = a.type.toLowerCase();
  let y = b.type.toLowerCase();
  if (x < y) {return -1;}
  if (x > y) {return 1;}
  return 0;
});

## Stable Array sort()

[ES2019](https://www.w3schools.com/js/js_2019.asp) revised the Array sort() method.

Before 2019, the specification allowed unstable sorting algorithms such as QuickSort.

After ES2019, browsers must use a stable sorting algorithm:

When sorting elements on a value, the elements must keep their relative position to other elements with the same value.

Example
const myArr = [
  {name:"X00",price:100 },
  {name:"X01",price:100 },
  {name:"X02",price:100 },
  {name:"X03",price:100 },
  {name:"X04",price:110 },
  {name:"X05",price:110 },
  {name:"X06",price:110 },
  {name:"X07",price:110 }
];

In the example above, when sorting on price, the result is not allowed to come out with the names in an other relative position like this:

X01 100
X03 100
X00 100
X03 100
X05 110
X04 110
X06 110
X07 110

### Complete Array Reference

For a complete Array reference, go to our:

[Complete JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp).

The reference contains descriptions and examples of all Array properties and methods.

## JavaScript Array Iteration

Array iteration methods operate on every array item.

## JavaScript Array forEach()

The `forEach()` method calls a function (a callback function) once for each array element.

Example

const numbers = [45, 4, 9, 16, 25];
let txt = "";
numbers.forEach(myFunction);

function myFunction(value, index, array) {
  txt += value + "<br>";
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

The example above uses only the value parameter. The example can be rewritten to:

Example
const numbers = [45, 4, 9, 16, 25];
let txt = "";
numbers.forEach(myFunction);

function myFunction(value) {
  txt += value + "<br>";
}

## JavaScript Array map()

The `map()` method creates a new array by performing a function on each array element.

The `map()` method does not execute the function for array elements without values.

The `map()` method does not change the original array.

This example multiplies each array value by 2:

Example
const numbers1 = [45, 4, 9, 16, 25];
const numbers2 = numbers1.map(myFunction);

function myFunction(value, index, array) {
  return value * 2;
}
Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

When a callback function uses only the value parameter, the index and array parameters can be omitted:

Example

const numbers1 = [45, 4, 9, 16, 25];
const numbers2 = numbers1.map(myFunction);

function myFunction(value) {
  return value * 2;
}

## JavaScript Array flatMap()

[ES2019](https://www.w3schools.com/js/js_2019.asp) added the Array `flatMap()` method to JavaScript.

The `flatMap()` method first maps all elements of an array and then creates a new array by flattening the array.

Example

const myArr = [1, 2, 3, 4, 5, 6];
const newArr = myArr.flatMap((x) => x * 2);

## Browser Support

JavaScript Array `flatMap()` is supported in all modern browsers since January 2020:

<html>
<body>
<!--StartFragment-->
Chrome 69 | Edge 79 | Firefox 62 | Safari 12 | Opera 56
-- | -- | -- | -- | --
Sep 2018 | Jan 2020 | Sep 2018 | Sep 2018 | Sep 2018

<!--EndFragment-->
</body>
</html>

## JavaScript Array filter()

The `filter()` method creates a new array with array elements that pass a test.

This example creates a new array from elements with a value larger than 18:

Example
const numbers = [45, 4, 9, 16, 25];
const over18 = numbers.filter(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

In the example above, the callback function does not use the index and array parameters, so they can be omitted:

Example
const numbers = [45, 4, 9, 16, 25];
const over18 = numbers.filter(myFunction);

function myFunction(value) {
  return value > 18;
}

## JavaScript Array reduce()

The `reduce()` method runs a function on each array element to produce (reduce it to) a single value.

The `reduce()` method works from left-to-right in the array. See also reduceRight().

The `reduce()` method does not reduce the original array.

This example finds the sum of all numbers in an array:

Example

const numbers = [45, 4, 9, 16, 25];
let sum = numbers.reduce(myFunction);

function myFunction(total, value, index, array) {
  return total + value;
}

Note that the function takes 4 arguments:

* The total (the initial value / previously returned value)
* The item value
* The item index
* The array itself

The example above does not use the index and array parameters. It can be rewritten to:

Example

const numbers = [45, 4, 9, 16, 25];
let sum = numbers.reduce(myFunction);

function myFunction(total, value) {
  return total + value;
}
The reduce() method can accept an initial value:

Example

const numbers = [45, 4, 9, 16, 25];
let sum = numbers.reduce(myFunction, 100);

function myFunction(total, value) {
  return total + value;
}

## JavaScript Array reduceRight()

The `reduceRight()` method runs a function on each array element to produce (reduce it to) a single value.

The `reduceRight()` works from right-to-left in the array. See also reduce().

The `reduceRight()` method does not reduce the original array.

This example finds the sum of all numbers in an array:

Example
const numbers = [45, 4, 9, 16, 25];
let sum = numbers.reduceRight(myFunction);

function myFunction(total, value, index, array) {
  return total + value;
}
Note that the function takes 4 arguments:

* The total (the initial value / previously returned value)
* The item value
* The item index
* The array itself

The example above does not use the index and array parameters. It can be rewritten to:

Example
const numbers = [45, 4, 9, 16, 25];
let sum = numbers.reduceRight(myFunction);

function myFunction(total, value) {
  return total + value;
}

## JavaScript Array every()

The every() method checks if all array values pass a test.

This example checks if all array values are larger than 18:

Example

const numbers = [45, 4, 9, 16, 25];
let allOver18 = numbers.every(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

When a callback function uses the first parameter only (value), the other parameters can be omitted:

Example
const numbers = [45, 4, 9, 16, 25];
let allOver18 = numbers.every(myFunction);

function myFunction(value) {
  return value > 18;
}

## JavaScript Array some()

The some() method checks if some array values pass a test.

This example checks if some array values are larger than 18:

Example

const numbers = [45, 4, 9, 16, 25];
let someOver18 = numbers.some(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

## JavaScript Array indexOf()

The indexOf() method searches an array for an element value and returns its position.

Note: The first item has position 0, the second item has position 1, and so on.

Example

Search an array for the item "Apple":

const fruits = ["Apple", "Orange", "Apple", "Mango"];
let position = fruits.indexOf("Apple") + 1;

Syntax

`array.indexOf(item, start)`


<html>
<body>
<!--StartFragment-->
item | Required. The item to search for.
-- | --
start | Optional. Where to start the search. Negative values will start at the given position counting from the end, and search to the end.

<!--EndFragment-->
</body>
</html>

Array.indexOf() returns -1 if the item is not found.

If the item is present more than once, it returns the position of the first occurrence.

## JavaScript Array lastIndexOf()

Array.lastIndexOf() is the same as Array.indexOf(), but returns the position of the last occurrence of the specified element.

Example

Search an array for the item "Apple":

const fruits = ["Apple", "Orange", "Apple", "Mango"];
let position = fruits.lastIndexOf("Apple") + 1;

Syntax

`array.lastIndexOf(item, start)`

<html>
<body>
<!--StartFragment-->
item | Required. The item to search for
-- | --
start | Optional. Where to start the search. Negative values will start at the given position counting from the end, and search to the beginning

<!--EndFragment-->
</body>
</html>

## JavaScript Array find()

The find() method returns the value of the first array element that passes a test function.

This example finds (returns the value of) the first element that is larger than 18:

Example

const numbers = [4, 9, 16, 25, 29];
let first = numbers.find(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

## Browser Support

`find()` is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

find() is not supported in Internet Explorer.

## JavaScript Array findIndex()

The `findIndex()` method returns the index of the first array element that passes a test function.

This example finds the index of the first element that is larger than 18:

Example

const numbers = [4, 9, 16, 25, 29];
let first = numbers.findIndex(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

## Browser Support

`findIndex()` is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

`findIndex()` is not supported in Internet Explorer.

## JavaScript Array.from()

The Array.from() method returns an Array object from any object with a length property or any iterable object.

Example

Create an Array from a String:

Array.from("ABCDEFG");

## Browser Support

from() is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

`from() `is not supported in Internet Explorer.

## JavaScript Array Keys()

The `Array.keys()` method returns an Array Iterator object with the keys of an array.

Example

Create an Array Iterator object, containing the keys of the array:

const fruits = ["Banana", "Orange", "Apple", "Mango"];
const keys = fruits.keys();

for (let x of keys) {
  text += x + "<br>";
}

## Browser Support

`keys()` is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

`keys() `is not supported in Internet Explorer.

## JavaScript Array entries()

Example

Create an Array Iterator, and then iterate over the key/value pairs:

const fruits = ["Banana", "Orange", "Apple", "Mango"];
const f = fruits.entries();

for (let x of f) {
  document.getElementById("demo").innerHTML += x;
}


The entries() method returns an Array Iterator object with key/value pairs:

[0, "Banana"]
[1, "Orange"]
[2, "Apple"]
[3, "Mango"]

The entries() method does not change the original array.

## Browser Support

entries() is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

entries() is not supported in Internet Explorer.

## JavaScript Array includes()

ECMAScript 2016 introduced `Array.includes()` to arrays. This allows us to check if an element is present in an array (including NaN, unlike indexOf).

Example
const fruits = ["Banana", "Orange", "Apple", "Mango"];

fruits.includes("Mango"); // is true

Syntax

`_array.includes(search-item)_`

Array.includes() allows to check for NaN values. Unlike Array.indexOf().

## Browser Support

includes() is an [ECMAScript 2016](https://www.w3schools.com/js/js_2016.asp) feature.

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

includes() is not supported in Internet Explorer.

## JavaScript Array Spread (...)

The ... operator expands an iterable (like an array) into more elements:

Example
const q1 = ["Jan", "Feb", "Mar"];
const q2 = ["Apr", "May", "Jun"];
const q3 = ["Jul", "Aug", "Sep"];
const q4 = ["Oct", "Nov", "May"];

const year = [...q1, ...q2, ...q3, ...q4];

## Browser Support

... is an [ES6 feature](https://www.w3schools.com/js/js_es6.asp) (JavaScript 2015).

It is supported in all modern browsers:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --
Yes | Yes | Yes | Yes | Yes

<!--EndFragment-->
</body>
</html>

... is not supported in Internet Explorer.

### Complete Array Reference

For a complete Array reference, go to our:

[Complete JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp).

The reference contains descriptions and examples of all Array properties and methods.

# JavaScript Array Const

## ECMAScript 2015 (ES6)

In 2015, JavaScript introduced an important new keyword: `const.`

It has become a common practice to declare arrays using `const:`

Example

_`const cars = ["Saab", "Volvo", "BMW"];`_

## Cannot be Reassigned

An array declared with const cannot be reassigned:

Example

const cars = ["Saab", "Volvo", "BMW"];
cars = ["Toyota", "Volvo", "Audi"];    // ERROR

## Arrays are Not Constants

The keyword const is a little misleading.

It does NOT define a constant array. It defines a constant reference to an array.

Because of this, we can still change the elements of a constant array.

## Elements Can be Reassigned

You can change the elements of a constant array:

Example

// You can create a constant array:
const cars = ["Saab", "Volvo", "BMW"];

// You can change an element:
cars[0] = "Toyota";

// You can add an element:
cars.push("Audi");

## Browser Support

The const keyword is not supported in Internet Explorer 10 or earlier.

The following table defines the first browser versions with full support for the const keyword:

<html>
<body>
<!--StartFragment-->
Chrome 49 | IE 11 / Edge | Firefox 36 | Safari 10 | Opera 36
-- | -- | -- | -- | --
Mar, 2016 | Oct, 2013 | Feb, 2015 | Sep, 2016 | Mar, 2016

<!--EndFragment-->
</body>
</html>

## Assigned when Declared

JavaScript const variables must be assigned a value when they are declared:

Meaning: An array declared with const must be initialized when it is declared.

Using const without initializing the array is a syntax error:

Example

This will not work:

const cars;
cars = ["Saab", "Volvo", "BMW"];

Arrays declared with var can be initialized at any time.

You can even use the array before it is declared:

Example
This is OK:

cars = ["Saab", "Volvo", "BMW"];
var cars;

## Const Block Scope

An array declared with const has Block Scope.

An array declared in a block is not the same as an array declared outside the block:

Example

const cars = ["Saab", "Volvo", "BMW"];
// Here cars[0] is "Saab"
{
  const cars = ["Toyota", "Volvo", "BMW"];
  // Here cars[0] is "Toyota"
}
// Here cars[0] is "Saab"
An array declared with var does not have block scope:

Example

var cars = ["Saab", "Volvo", "BMW"];
// Here cars[0] is "Saab"
{
  var cars = ["Toyota", "Volvo", "BMW"];
  // Here cars[0] is "Toyota"
}
// Here cars[0] is "Toyota"

You can learn more about Block Scope in the chapter: [JavaScript Scope](https://www.w3schools.com/js/js_scope.asp).

## Redeclaring Arrays

Redeclaring an array declared with var is allowed anywhere in a program:

Example

var cars = ["Volvo", "BMW"];   // Allowed
var cars = ["Toyota", "BMW"];  // Allowed
cars = ["Volvo", "Saab"];      // Allowed

Redeclaring or reassigning an array to `const`, in the same scope, or in the same block, is not allowed:

Example

var cars = ["Volvo", "BMW"];     // Allowed
const cars = ["Volvo", "BMW"];   // Not allowed
{
  var cars = ["Volvo", "BMW"];   // Allowed
  const cars = ["Volvo", "BMW"]; // Not allowed
}

Redeclaring or reassigning an existing const array, in the same scope, or in the same block, is not allowed:

Example

const cars = ["Volvo", "BMW"];   // Allowed
const cars = ["Volvo", "BMW"];   // Not allowed
var cars = ["Volvo", "BMW"];     // Not allowed
cars = ["Volvo", "BMW"];         // Not allowed

{
  const cars = ["Volvo", "BMW"]; // Allowed
  const cars = ["Volvo", "BMW"]; // Not allowed
  var cars = ["Volvo", "BMW"];   // Not allowed
  cars = ["Volvo", "BMW"];       // Not allowed
}

Redeclaring an array with const, in another scope, or in another block, is allowed:

Example

const cars = ["Volvo", "BMW"];   // Allowed
{
  const cars = ["Volvo", "BMW"]; // Allowed
}
{
  const cars = ["Volvo", "BMW"]; // Allowed
}

### Complete Array Reference

For a complete Array reference, go to our:

[Complete JavaScript Array Reference](https://www.w3schools.com/jsref/jsref_obj_array.asp).

The reference contains descriptions and examples of all Array properties and methods.

## JavaScript Date Objects

JavaScript Date Objects let us work with dates:

**Mon Nov 27 2023 11:02:01 GMT-0500 (Eastern Standard Time)**

[Year 2023](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_getfullyear)

[month 27](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_getmonth)

[day 27](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_getdate)

[Hour 11](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_gethours)

[minute 2](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_getminutes)

[second 1](https://www.w3schools.com/js/tryit.asp?filename=tryjs_date_getseconds)

Examples

const d = new Date();
const d = new Date("2022-03-25");

### Note

Date objects are static. The "clock" is not "running".

The computer clock is ticking, date objects are not.

## JavaScript Date Output

By default, JavaScript will use the browser's time zone and display a date as a full text string:

**Mon Nov 27 2023 11:02:01 GMT-0500 (Eastern Standard Time)**

You will learn much more about how to display dates, later in this tutorial.

## Creating Date Objects

Date objects are created with the new Date() constructor.

There are 9 ways to create a new date object:

`new Date()`
`new Date(date string)`

`new Date(year,month)`
`new Date(year,month,day)`
`new Date(year,month,day,hours)`
`new Date(year,month,day,hours,minutes)`
`new Date(year,month,day,hours,minutes,seconds)`
`new Date(year,month,day,hours,minutes,seconds,ms)`

`new Date(milliseconds)`

## JavaScript new Date()

new Date() creates a date object with the current date and time:

Example

const d = new Date();

## new Date(date string)

new Date(date string) creates a date object from a date string:

Examples

const d = new Date("October 13, 2014 11:13:00");

const d = new Date("2022-03-25");

Date string formats are described in the next chapter.

## new Date(year, month, ...)

new Date(year, month, ...) creates a date object with a specified date and time.

7 numbers specify year, month, day, hour, minute, second, and millisecond (in that order):

Example

const d = new Date(2018, 11, 24, 10, 33, 30, 0);

### Note

JavaScript counts months from 0 to 11:

**January = 0.**

**December = 11.**

Specifying a month higher than 11, will not result in an error but add the overflow to the next year:

Specifying:

const d = new Date(2018, 15, 24, 10, 33, 30);
Is the same as:

const d = new Date(2019, 3, 24, 10, 33, 30);
Specifying a day higher than max, will not result in an error but add the overflow to the next month:

Specifying:

const d = new Date(2018, 5, 35, 10, 33, 30);
Is the same as:

const d = new Date(2018, 6, 5, 10, 33, 30);

## Using 6, 4, 3, or 2 Numbers

6 numbers specify year, month, day, hour, minute, second:

Example

const d = new Date(2018, 11, 24, 10, 33, 30);
5 numbers specify year, month, day, hour, and minute:

Example

const d = new Date(2018, 11, 24, 10, 33);
4 numbers specify year, month, day, and hour:

Example

const d = new Date(2018, 11, 24, 10);
3 numbers specify year, month, and day:

Example

const d = new Date(2018, 11, 24);
2 numbers specify year and month:

Example

const d = new Date(2018, 11);

You cannot omit month. If you supply only one parameter it will be treated as milliseconds.

Example

const d = new Date(2018);

## Previous Century

One and two digit years will be interpreted as 19xx:

Example

const d = new Date(99, 11, 24);

Example

const d = new Date(9, 11, 24);

### JavaScript Stores Dates as Milliseconds

JavaScript stores dates as number of milliseconds since January 01, 1970.

Zero time is January 01, 1970 00:00:00 UTC.

One day (24 hours) is 86 400 000 milliseconds.

Now the time is: 1701100921284 milliseconds past January 01, 1970

## new Date(milliseconds)

new Date(milliseconds) creates a new date object as milliseconds plus zero time:

Examples
01 January 1970 plus 100 000 000 000 milliseconds is:

const d = new Date(100000000000);
January 01 1970 minus 100 000 000 000 milliseconds is:

const d = new Date(-100000000000);
January 01 1970 plus 24 hours is:

const d = new Date(24 * 60 * 60 * 1000);
// or
const d = new Date(86400000);
01 January 1970 plus 0 milliseconds is:

const d = new Date(0);

## Date Methods

When a date object is created, a number of methods allow you to operate on it.

Date methods allow you to get and set the year, month, day, hour, minute, second, and millisecond of date objects, using either local time or UTC (universal, or GMT) time.

Date methods and time zones are covered in the next chapters.

## Displaying Dates

JavaScript will (by default) output dates using the toString() method. This is a string representation of the date, including the time zone. The format is specified in the ECMAScript specification:

Example
Mon Nov 27 2023 11:02:01 GMT-0500 (Eastern Standard Time)
When you display a date object in HTML, it is automatically converted to a string, with the toString() method.

Example
const d = new Date();
d.toString();
The toDateString() method converts a date to a more readable format:

Example
const d = new Date();
d.toDateString();
The toUTCString() method converts a date to a string using the UTC standard:

Example
const d = new Date();
d.toUTCString();
The toISOString() method converts a date to a string using the ISO standard:

Example
const d = new Date();
d.toISOString();


### Complete JavaScript Date Reference

For a complete Date reference, go to our:

[Complete JavaScript Date Reference](https://www.w3schools.com/jsref/jsref_obj_date.asp).

The reference contains descriptions and examples of all Date properties and methods.

# JavaScript Date Formats

## JavaScript Date Input

There are generally 3 types of JavaScript date input formats:

<html>
<body>
<!--StartFragment-->
Type | Example
-- | --
ISO Date | "2015-03-25" (The International Standard)
Short Date | "03/25/2015"
Long Date | "Mar 25 2015" or "25 Mar 2015"

<!--EndFragment-->
</body>
</html>

The ISO format follows a strict standard in JavaScript.

The other formats are not so well defined and might be browser specific.

## JavaScript Date Output

Independent of input format, JavaScript will (by default) output dates in full text string format:

Mon Nov 27 2023 11:11:46 GMT-0500 (Eastern Standard Time)

## JavaScript ISO Dates

ISO 8601 is the international standard for the representation of dates and times.

The ISO 8601 syntax (YYYY-MM-DD) is also the preferred JavaScript date format:

Example (Complete date)

const d = new Date("2015-03-25");

The computed date will be relative to your time zone.

Depending on your time zone, the result above will vary between March 24 and March 25.

## ISO Dates (Year and Month)

ISO dates can be written without specifying the day (YYYY-MM):

Example

const d = new Date("2015-03");

Time zones will vary the result above between February 28 and March 01.

## ISO Dates (Only Year)

ISO dates can be written without month and day (YYYY):

Example

const d = new Date("2015");

Time zones will vary the result above between December 31 2014 and January 01 2015.

## ISO Dates (Date-Time)

ISO dates can be written with added hours, minutes, and seconds (YYYY-MM-DDTHH:MM:SSZ):

Example

const d = new Date("2015-03-25T12:00:00Z");

Date and time is separated with a capital T.

UTC time is defined with a capital letter Z.

If you want to modify the time relative to UTC, remove the Z and add +HH:MM or -HH:MM instead:

Example

const d = new Date("2015-03-25T12:00:00-06:30");
UTC (Universal Time Coordinated) is the same as GMT (Greenwich Mean Time).

Omitting T or Z in a date-time string can give different results in different browsers.

## Time Zones

When setting a date, without specifying the time zone, JavaScript will use the browser's time zone.

When getting a date, without specifying the time zone, the result is converted to the browser's time zone.

In other words: If a date/time is created in GMT (Greenwich Mean Time), the date/time will be converted to CDT (Central US Daylight Time) if a user browses from central US.

## JavaScript Short Dates.

Short dates are written with an "MM/DD/YYYY" syntax like this:

Example

const d = new Date("03/25/2015");

## WARNINGS !

In some browsers, months or days with no leading zeroes may produce an error:

const d = new Date("2015-3-25");

The behavior of "YYYY/MM/DD" is undefined.
Some browsers will try to guess the format. Some will return NaN.

const d = new Date("2015/03/25");

The behavior of  "DD-MM-YYYY" is also undefined.
Some browsers will try to guess the format. Some will return NaN.

const d = new Date("25-03-2015");

## JavaScript Long Dates.

Long dates are most often written with a "MMM DD YYYY" syntax like this:

Example

const d = new Date("Mar 25 2015");

Month and day can be in any order:

Example

const d = new Date("25 Mar 2015");

And, month can be written in full (January), or abbreviated (Jan):

Example

const d = new Date("January 25 2015");

Example

const d = new Date("Jan 25 2015");

Commas are ignored. Names are case insensitive:

Example

const d = new Date("JANUARY, 25, 2015");

## Date Input - Parsing Dates

If you have a valid date string, you can use the Date.parse() method to convert it to milliseconds.

Date.parse() returns the number of milliseconds between the date and January 1, 1970:

Example
let msec = Date.parse("March 21, 2012");
You can then use the number of milliseconds to convert it to a date object:

Example
let msec = Date.parse("March 21, 2012");
const d = new Date(msec);

### Complete JavaScript Date Reference

For a complete Date reference, go to our:

[Complete JavaScript Date Reference](https://www.w3schools.com/jsref/jsref_obj_date.asp).

The reference contains descriptions and examples of all Date properties and methods.

# JavaScript Get Date Methods

## The new Date() Constructor

In JavaScript, date objects are created with new Date().

new Date() returns a date object with the current date and time.

Get the Current Time

const date = new Date();

## Date Get Methods

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
getFullYear() | Get year as a four digit number (yyyy)
getMonth() | Get month as a number (0-11)
getDate() | Get day as a number (1-31)
getDay() | Get weekday as a number (0-6)
getHours() | Get hour (0-23)
getMinutes() | Get minute (0-59)
getSeconds() | Get second (0-59)
getMilliseconds() | Get millisecond (0-999)
getTime() | Get time (milliseconds since January 1, 1970)

<!--EndFragment-->
</body>
</html>

### Note 1

The get methods above return Local time.

Universal time (UTC) is documented at the bottom of this page.

### Note 2

The get methods return information from existing date objects.

In a date object, the time is static. The "clock" is not "running".

The time in a date object is NOT the same as current time.

## The getFullYear() Method

The getFullYear() method returns the year of a date as a four digit number:

Examples

const d = new Date("2021-03-25");
d.getFullYear();
const d = new Date();
d.getFullYear();

### Warning !

Old JavaScript code might use the non-standard method getYear().

getYear() is supposed to return a 2-digit year.

getYear() is deprecated. Do not use it!

## The getMonth() Method

The getMonth() method returns the month of a date as a number (0-11)

### Note

In JavaScript, January is month number 0, February is number 1, ...

Finally, December is month number 11.

Examples

const d = new Date("2021-03-25");
d.getMonth();
const d = new Date();
d.getMonth();

### Note

You can use an array of names to return the month as a name:

Examples

const months = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];

const d = new Date("2021-03-25");
let month = months[d.getMonth()];
const months = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];

const d = new Date();
let month = months[d.getMonth()];

## The getDate() Method

The getDate() method returns the day of a date as a number (1-31):

Examples

const d = new Date("2021-03-25");
d.getDate();

const d = new Date();
d.getDate();

## The getHours() Method

The getHours() method returns the hours of a date as a number (0-23):

Examples

const d = new Date("2021-03-25");
d.getHours();

const d = new Date();
d.getHours();

## The getMinutes() Method

The getMinutes() method returns the minutes of a date as a number (0-59):

Examples

const d = new Date("2021-03-25");
d.getMinutes();

const d = new Date();
d.getMinutes();

## The getSeconds() Method

The getSeconds() method returns the seconds of a date as a number (0-59):

Examples

const d = new Date("2021-03-25");
d.getSeconds();

const d = new Date();
d.getSeconds();

## The getMilliseconds() Method

The getMilliseconds() method returns the milliseconds of a date as a number (0-999):

Examples

const d = new Date("2021-03-25");
d.getMilliseconds();

const d = new Date();
d.getMilliseconds();

## The getDay() Method

The getDay() method returns the weekday of a date as a number (0-6).

### Note

In JavaScript, the first day of the week (day 0) is Sunday.

Some countries in the world consider the first day of the week to be Monday.

Examples

const d = new Date("2021-03-25");
d.getDay();

const d = new Date();
d.getDay();

### Note

You can use an array of names, and getDay() to return weekday as a name:

Examples

const days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];

const d = new Date("2021-03-25");
let day = days[d.getDay()];

const days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];

const d = new Date();
let day = days[d.getDay()];

## The getTime() Method

The getTime() method returns the number of milliseconds since January 1, 1970:

Examples

const d = new Date("1970-01-01");
d.getTime();

const d = new Date("2021-03-25");
d.getTime();

const d = new Date();
d.getTime();

## The Date.now() Method

Date.now() returns the number of milliseconds since January 1, 1970.

Examples

let ms = Date.now();
Calculate the number of years since 1970/01/01:

const minute = 1000 * 60;
const hour = minute * 60;
const day = hour * 24;
const year = day * 365;

let years = Math.round(Date.now() / year);

`Date.now()` is a static method of the Date object.

You cannot use it on a date object like `myDate.now()`.

The syntax is always `Date.now()`.

## UTC Date Get Methods

<html>
<body>
<!--StartFragment-->
Method | Same As | Description
-- | -- | --
getUTCDate() | getDate() | Returns the UTC date
getUTCFullYear() | getFullYear() | Returns the UTC year
getUTCMonth() | getMonth() | Returns the UTC month
getUTCDay() | getDay() | Returns the UTC day
getUTCHours() | getHours() | Returns the UTC hour
getUTCMinutes() | getMinutes() | Returns the UTC minutes
getUTCSeconds() | getSeconds() | Returns the UTC seconds
getUTCMilliseconds() | getMilliseconds() | Returns the UTC milliseconds

<!--EndFragment-->
</body>
</html>

UTC methods use UTC time (Coordinated Universal Time).

UTC time is the same as GMT (Greenwich Mean Time).

The difference between Local time and UTC time can be up to 24 hours.

![image](https://github.com/Gaming-with-dj-Pumpkin/Pumpkin-afterschool-club-lessons/assets/150399374/2155975b-5981-4fb0-8e1b-ee50aa07341d)


## The getTimezoneOffset() Method

The `getTimezoneOffset()` method returns the difference (in minutes) between local time an UTC time:

Example

let diff = d.getTimezoneOffset();

### Complete JavaScript Date Reference

For a complete Date reference, go to our:

[Complete JavaScript Date Reference](https://www.w3schools.com/jsref/jsref_obj_date.asp).

The reference contains descriptions and examples of all Date properties and methods.

# JavaScript Set Date Methods

Set Date methods let you set date values (years, months, days, hours, minutes, seconds, milliseconds) for a Date Object.

## Set Date Methods

Set Date methods are used for setting a part of a date:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
setDate() | Set the day as a number (1-31)
setFullYear() | Set the year (optionally month and day)
setHours() | Set the hour (0-23)
setMilliseconds() | Set the milliseconds (0-999)
setMinutes() | Set the minutes (0-59)
setMonth() | Set the month (0-11)
setSeconds() | Set the seconds (0-59)
setTime() | Set the time (milliseconds since January 1, 1970)

<!--EndFragment-->
</body>
</html>

## The setFullYear() Method

The setFullYear() method sets the year of a date object. In this example to 2020:

Example

const d = new Date();
d.setFullYear(2020);

The `setFullYear()` method can **optionally **set month and day:

Example

const d = new Date();
d.setFullYear(2020, 11, 3);

## The setMonth() Method

The `setMonth()` method sets the month of a date object (0-11):

Example

const d = new Date();
d.setMonth(11);

## The setDate() Method

The `setDate()` method sets the day of a date object (1-31):

Example

const d = new Date();
d.setDate(15);

The `setDate()` method can also be used to **add days** to a date:

Example

const d = new Date();
d.setDate(d.getDate() + 50);

If adding days shifts the month or year, the changes are handled automatically by the Date object.

## The setHours() Method

The `setHours()` method sets the hours of a date object (0-23):

Example

const d = new Date();
d.setHours(22);

## The setMinutes() Method

The `setMinutes()` method sets the minutes of a date object (0-59):

Example

const d = new Date();
d.setMinutes(30);

## The setSeconds() Method

The `setSeconds()` method sets the seconds of a date object (0-59):

Example

const d = new Date();
d.setSeconds(30);

## Compare Dates

Dates can easily be compared.

The following example compares today's date with January 14, 2100:

Example

let text = "";
const today = new Date();
const someday = new Date();
someday.setFullYear(2100, 0, 14);

if (someday > today) {
  text = "Today is before January 14, 2100.";
} else {
  text = "Today is after January 14, 2100.";
}

JavaScript counts months from 0 to 11. January is 0. December is 11.

### Complete JavaScript Date Reference

For a complete Date reference, go to our:

[Complete JavaScript Date Reference](https://www.w3schools.com/jsref/jsref_obj_date.asp).

The reference contains descriptions and examples of all Date properties and methods.

# JavaScript Math Object

The JavaScript Math object allows you to perform mathematical tasks on numbers.

Example

Math.PI;

## The Math Object

Unlike other objects, the Math object has no constructor.

The Math object is static.

All methods and properties can be used without creating a Math object first.

## Math Properties (Constants)

The syntax for any Math property is : _`Math.property.`_

JavaScript provides 8 mathematical constants that can be accessed as Math properties:

Example

Math.E        // returns Euler's number
Math.PI       // returns PI
Math.SQRT2    // returns the square root of 2
Math.SQRT1_2  // returns the square root of 1/2
Math.LN2      // returns the natural logarithm of 2
Math.LN10     // returns the natural logarithm of 10
Math.LOG2E    // returns base 2 logarithm of E
Math.LOG10E   // returns base 10 logarithm of E

## Math Methods

The syntax for Math any methods is : `_Math.method(number)_`

## Number to Integer

There are 4 common methods to round a number to an integer:

<html>
<body>
<!--StartFragment-->
Math.round(x) | Returns x rounded to its nearest integer
-- | --

Math.ceil(x) | Returns x rounded up to its nearest integer

Math.floor(x) | Returns x rounded down to its nearest integer

Math.trunc(x) | Returns the integer part of x (new in ES6)

<!--EndFragment-->
</body>
</html>Math.round(x)	Returns x rounded to its nearest integer
Math.ceil(x)	Returns x rounded up to its nearest integer
Math.floor(x)	Returns x rounded down to its nearest integer
Math.trunc(x)	Returns the integer part of x ([new in ES6](https://www.w3schools.com/js/js_es6.asp))

## Math.round()

`Math.round(x)` returns the nearest integer:

Examples

Math.round(4.6);
Math.round(4.5);
Math.round(4.4);

## Math.ceil()
`Math.ceil(x)` returns the value of x rounded **up** to its nearest integer:

Example

Math.ceil(4.9);
Math.ceil(4.7);
Math.ceil(4.4);
Math.ceil(4.2);
Math.ceil(-4.2);

## Math.floor()

`Math.floor(x)` returns the value of x rounded **down** to its nearest integer:

Example

Math.floor(4.9);
Math.floor(4.7);
Math.floor(4.4);
Math.floor(4.2);
Math.floor(-4.2);

## Math.trunc()

`Math.trunc(x)` returns the integer part of x:

Example

Math.trunc(4.9);
Math.trunc(4.7);
Math.trunc(4.4);
Math.trunc(4.2);
Math.trunc(-4.2);


## Math.sign()

`Math.sign(x)` returns if x is negative, null or positive:

Example

Math.sign(-4);
Math.sign(0);
Math.sign(4);

Math.trunc() and Math.sign() were added to [JavaScript 2015 - ES6](https://www.w3schools.com/js/js_es6.asp).

## Math.pow()

`Math.pow(x, y)` returns the value of x to the power of y:

Example

Math.pow(8, 2);

## Math.sqrt()

`Math.sqrt(x)` returns the square root of x:

Example

Math.sqrt(64);

## Math.abs()

`Math.abs(x)` returns the absolute (positive) value of x:

Example
Math.abs(-4.7);

## Math.sin()

`Math.sin(x)` returns the sine (a value between -1 and 1) of the angle x (given in radians).

If you want to use degrees instead of radians, you have to convert degrees to radians:

Angle in radians = Angle in degrees x PI / 180.

Example

Math.sin(90 * Math.PI / 180);     // returns 1 (the sine of 90 degrees)

## Math.cos()

`Math.cos(x)` returns the cosine (a value between -1 and 1) of the angle x (given in radians).

If you want to use degrees instead of radians, you have to convert degrees to radians:

Angle in radians = Angle in degrees x PI / 180.

Example

Math.cos(0 * Math.PI / 180);     // returns 1 (the cos of 0 degrees)

## Math.min() and Math.max()

Math.min() and Math.max() can be used to find the lowest or highest value in a list of arguments:

Example

Math.min(0, 150, 30, 20, -8, -200);

Example

Math.max(0, 150, 30, 20, -8, -200);

## Math.random()

`Math.random()` returns a random number between 0 (inclusive), and 1 (exclusive):

Example

Math.random();

You will learn more about Math.random() in the next chapter of this tutorial.

## The Math.log() Method

Math.log(x) returns the natural logarithm of x.

The natural logarithm returns the time needed to reach a certain level of growth:

Examples

Math.log(1);

Math.log(2);

Math.log(3);

Math.E and Math.log() are twins.

How many times must we multiply Math.E to get 10?

Math.log(10);

## The Math.log2() Method

`Math.log2(x)` returns the base 2 logarithm of x.

How many times must we multiply 2 to get 8?

Math.log2(8);

## The Math.log10() Method

`Math.log10(x)` returns the base 10 logarithm of x.

How many times must we multiply 10 to get 1000?

Math.log10(1000);

## JavaScript Math Methods

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
abs(x) | Returns the absolute value of x
acos(x) | Returns the arccosine of x, in radians
acosh(x) | Returns the hyperbolic arccosine of x
asin(x) | Returns the arcsine of x, in radians
asinh(x) | Returns the hyperbolic arcsine of x
atan(x) | Returns the arctangent of x as a numeric value between -PI/2 and PI/2 radians
atan2(y, x) | Returns the arctangent of the quotient of its arguments
atanh(x) | Returns the hyperbolic arctangent of x
cbrt(x) | Returns the cubic root of x
ceil(x) | Returns x, rounded upwards to the nearest integer
cos(x) | Returns the cosine of x (x is in radians)
cosh(x) | Returns the hyperbolic cosine of x
exp(x) | Returns the value of Ex
floor(x) | Returns x, rounded downwards to the nearest integer
log(x) | Returns the natural logarithm (base E) of x
max(x, y, z, ..., n) | Returns the number with the highest value
min(x, y, z, ..., n) | Returns the number with the lowest value
pow(x, y) | Returns the value of x to the power of y
random() | Returns a random number between 0 and 1
round(x) | Rounds x to the nearest integer
sign(x) | Returns if x is negative, null or positive (-1, 0, 1)
sin(x) | Returns the sine of x (x is in radians)
sinh(x) | Returns the hyperbolic sine of x
sqrt(x) | Returns the square root of x
tan(x) | Returns the tangent of an angle
tanh(x) | Returns the hyperbolic tangent of a number
trunc(x) | Returns the integer part of a number (x)

<!--EndFragment-->
</body>
</html>Method	Description
[abs(x)](https://www.w3schools.com/jsref/jsref_abs.asp)	Returns the absolute value of x
[acos(x)](https://www.w3schools.com/jsref/jsref_acos.asp)	Returns the arccosine of x, in radians
[acosh(x)](https://www.w3schools.com/jsref/jsref_acosh.asp)	Returns the hyperbolic arccosine of x
[asin(x)](https://www.w3schools.com/jsref/jsref_asin.asp)	Returns the arcsine of x, in radians
[asinh(x)](https://www.w3schools.com/jsref/jsref_asinh.asp)	Returns the hyperbolic arcsine of x
[atan(x)](https://www.w3schools.com/jsref/jsref_atan.asp)	Returns the arctangent of x as a numeric value between -PI/2 and PI/2 radians
[atan2(y, x)](https://www.w3schools.com/jsref/jsref_atan2.asp)	Returns the arctangent of the quotient of its arguments
[atanh(x)](https://www.w3schools.com/jsref/jsref_atanh.asp)	Returns the hyperbolic arctangent of x
[cbrt(x)](https://www.w3schools.com/jsref/jsref_cbrt.asp)	Returns the cubic root of x
[ceil(x)](https://www.w3schools.com/jsref/jsref_ceil.asp)	Returns x, rounded upwards to the nearest integer
[cos(x)](https://www.w3schools.com/jsref/jsref_cos.asp)	Returns the cosine of x (x is in radians)
[cosh(x)](https://www.w3schools.com/jsref/jsref_cosh.asp)	Returns the hyperbolic cosine of x
[exp(x)](https://www.w3schools.com/jsref/jsref_exp.asp)	Returns the value of Ex
[floor(x)](https://www.w3schools.com/jsref/jsref_floor.asp)	Returns x, rounded downwards to the nearest integer
[log(x)](https://www.w3schools.com/jsref/jsref_log.asp)	Returns the natural logarithm (base E) of x
[max(x, y, z, ..., n)](https://www.w3schools.com/jsref/jsref_max.asp)	Returns the number with the highest value
[min(x, y, z, ..., n)](https://www.w3schools.com/jsref/jsref_min.asp)	Returns the number with the lowest value
[pow(x, y)](https://www.w3schools.com/jsref/jsref_pow.asp)	Returns the value of x to the power of y
[random()](https://www.w3schools.com/jsref/jsref_random.asp)	Returns a random number between 0 and 1
[round(x)](https://www.w3schools.com/jsref/jsref_round.asp)	Rounds x to the nearest integer
[sign(x)](https://www.w3schools.com/jsref/jsref_sign.asp)	Returns if x is negative, null or positive (-1, 0, 1)
[sin(x)](https://www.w3schools.com/jsref/jsref_sin.asp)	Returns the sine of x (x is in radians)
[sinh(x)](https://www.w3schools.com/jsref/jsref_sinh.asp)	Returns the hyperbolic sine of x
[sqrt(x)](https://www.w3schools.com/jsref/jsref_sqrt.asp)	Returns the square root of x
[tan(x)](https://www.w3schools.com/jsref/jsref_tan.asp)	Returns the tangent of an angle
[tanh(x)](https://www.w3schools.com/jsref/jsref_tanh.asp)	Returns the hyperbolic tangent of a number
[trunc(x)](https://www.w3schools.com/jsref/jsref_trunc.asp)	Returns the integer part of a number (x)

### Complete Math Reference

For a complete reference, go to our [Complete Math Object Reference](https://www.w3schools.com/jsref/jsref_obj_math.asp).

The reference contains descriptions and examples of all Math properties and methods.

# JavaScript Random

## Math.random()

`Math.random()` returns a random number between 0 (inclusive),  and 1 (exclusive):

Example

// Returns a random number:
Math.random();

`Math.random()` always returns a number lower than 1.

## JavaScript Random Integers

`Math.random()` used with `Math.floor()` can be used to return random integers.

There is no such thing as JavaScript integers.

We are talking about numbers with no decimals here.

Example

// Returns a random integer from 0 to 9:
Math.floor(Math.random() * 10);

Example

// Returns a random integer from 0 to 10:
Math.floor(Math.random() * 11);

Example

// Returns a random integer from 0 to 99:
Math.floor(Math.random() * 100);

Example

// Returns a random integer from 0 to 100:
Math.floor(Math.random() * 101);

Example

// Returns a random integer from 1 to 10:
Math.floor(Math.random() * 10) + 1;

Example

// Returns a random integer from 1 to 100:
Math.floor(Math.random() * 100) + 1;

## A Proper Random Function

As you can see from the examples above, it might be a good idea to create a proper random function to use for all random integer purposes.

This JavaScript function always returns a random number between min (included) and max (excluded):

Example

function getRndInteger(min, max) {
  return Math.floor(Math.random() * (max - min) ) + min;
}

This JavaScript function always returns a random number between min and max (both included):

Example
function getRndInteger(min, max) {
  return Math.floor(Math.random() * (max - min + 1) ) + min;
}

# JavaScript Booleans

A JavaScript Boolean represents one of two values: true or false.

## Boolean Values

Very often, in programming, you will need a data type that can only have one of two values, like

* YES / NO
* ON / OFF
* TRUE / FALSE

For this, JavaScript has a **Boolean** data type. It can only take the values true or false.

## The Boolean() Function

You can use the `Boolean()` function to find out if an expression (or a variable) is true:

Example

Boolean(10 > 9)

Or even easier:

Example

(10 > 9)
10 > 9

## Comparisons and Conditions

The chapter JS Comparisons gives a full overview of comparison operators.

The chapter JS Conditions gives a full overview of conditional statements.

Here are some examples:

<html>
<body>
<!--StartFragment-->
Operator | Description | Example
-- | -- | --
== | equal to | if (day == "Monday")
> | greater than | if (salary > 9000)
< | less than | if (age < 18)

<!--EndFragment-->
</body>
</html>

The Boolean value of an expression is the basis for all JavaScript comparisons and conditions.

## Everything With a "Value" is True

Examples

100

3.14

-15

"Hello"

"false"

7 + 1 + 3.14


## Everything Without a "Value" is False

The Boolean value of 0 (zero) is false:

let x = 0;
Boolean(x);

The Boolean value of -0 (minus zero) is false:

let x = -0;
Boolean(x);

The Boolean value of "" (empty string) is false:

let x = "";
Boolean(x);

The Boolean value of undefined is false:

let x;
Boolean(x);

The Boolean value of null is false:

let x = null;
Boolean(x);

The Boolean value of false is (you guessed it) false:

let x = false;
Boolean(x);

The Boolean value of **NaN** is **false**:

let x = 10 / "Hallo";
Boolean(x);

## JavaScript Booleans as Objects

Normally JavaScript booleans are primitive values created from literals:

`let x = false;`

But booleans can also be defined as objects with the keyword `new`:

`let y = new Boolean(false);`

Example

let x = false;
let y = new Boolean(false);

// typeof x returns boolean
// typeof y returns object

Do not create Boolean objects.

The new keyword complicates the code and slows down execution speed.

Boolean objects can produce unexpected results:

When using the == operator, x and y are equal:

let x = false;
let y = new Boolean(false);

When using the === operator, x and y are not equal:

let x = false;
let y = new Boolean(false);

Note the difference between (x==y) and (x===y).

(x == y) true or false?

let x = new Boolean(false);
let y = new Boolean(false);

(x === y) true or false?

let x = new Boolean(false);
let y = new Boolean(false);

Comparing two JavaScript objects always return false.

### Complete Boolean Reference

For a complete reference, go to our [Complete JavaScript Boolean Reference](https://www.w3schools.com/jsref/jsref_obj_boolean.asp).

The reference contains descriptions and examples of all Boolean properties and methods.

# JavaScript Comparison and Logical Operators

Comparison and Logical operators are used to test for `true` or `false`.

## Comparison Operators

Comparison operators are used in logical statements to determine equality or difference between variables or values.

Given that `x = 5`, the table below explains the comparison operators:

<html>
<body>
<!--StartFragment-->
Operator | Description | Comparing | Returns | Try it
-- | -- | -- | -- | --
== | equal to | x == 8 | false | Try it »
x == 5 | true | Try it »
x == "5" | true | Try it »
=== | equal value and equal type | x === 5 | true | Try it »
x === "5" | false | Try it »
!= | not equal | x != 8 | true | Try it »
!== | not equal value or not equal type | x !== 5 | false | Try it »
x !== "5" | true | Try it »
x !== 8 | true | Try it »
> | greater than | x > 8 | false | Try it »
< | less than | x < 8 | true | Try it »
>= | greater than or equal to | x >= 8 | false | Try it »
<= | less than or equal to | x <= 8 | true

<!--EndFragment-->
</body>
</html>

## How Can it be Used

Comparison operators can be used in conditional statements to compare values and take action depending on the result:

if (age < 18) text = "Too young to buy foods";

You will learn more about the use of conditional statements in the next chapter of this tutorial.

## Logical Operators

Logical operators are used to determine the logic between variables or values.

Given that `x = 6` and `y = 3`, the table below explains the logical operators:

<html>
<body>
<!--StartFragment-->
Operator | Description | Example | Try it
-- | -- | -- | --
&& | and | (x < 10 && y > 1) is true | Try it »
\|\| | or | (x == 5 \|\| y == 5) is false | Try it »
! | not | !(x == y) is true

<!--EndFragment-->
</body>
</html>

## Conditional (Ternary) Operator

JavaScript also contains a conditional operator that assigns a value to a variable based on some condition.

Syntax

`variablename = (condition) ? value1:value2 `

Example

let voteable = (age < 18) ? "Too young":"Old enough";

If the variable age is a value below 18, the value of the variable voteable will be "Too young", otherwise the value of voteable will be "Old enough".

## Comparing Different Types

Comparing data of different types may give unexpected results.

When comparing a string with a number, JavaScript will convert the string to a number when doing the comparison. An empty string converts to 0. A non-numeric string converts to `NaN` which is always `false`.

<html>
<body>
<!--StartFragment-->
Case | Value | Try
-- | -- | --
2 < 12 | true | Try it »
2 < "12" | true | Try it »
2 < "John" | false | Try it »
2 > "John" | false | Try it »
2 == "John" | false | Try it »
"2" < "12" | false | Try it »
"2" > "12" | true | Try it »
"2" == "12" | false

<!--EndFragment-->
</body>
</html>

When comparing two strings, "2" will be greater than "12", because (alphabetically) 1 is less than 2.

To secure a proper result, variables should be converted to the proper type before comparison:

age = Number(age);
if (isNaN(age)) {
  voteable = "Input is not a number";
} else {
  voteable = (age < 18) ? "Too young" : "Old enough";
}

## The Nullish Coalescing Operator (??)

The `??` operator returns the first argument if it is not **nullish** (`null` or `undefined`).

Otherwise it returns the second argument.

Example

let name = null;
let text = "missing";
let result = name ?? text;

The nullish operator is supported in all browsers since March 2020:

<html>
<body>
<!--StartFragment-->
Chrome 80 | Edge 80 | Firefox 72 | Safari 13.1 | Opera 67
-- | -- | -- | -- | --
Feb 2020 | Feb 2020 | Jan 2020 | Mar 2020 | Mar 2020

<!--EndFragment-->
</body>
</html>

## The Optional Chaining Operator (?.)

The ?. operator returns undefined if an object is undefined or null (instead of throwing an error).

Example

// Create an object:
const car = {type:"Fiat", model:"500", color:"white"};
// Ask for car name:
document.getElementById("demo").innerHTML = car?.name;

The optional chaining operator is supported in all browsers since March 2020:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Chrome 80 | Edge 80 | Firefox 72 | Safari 13.1 | Opera 67
-- | -- | -- | -- | --
Feb 2020 | Feb 2020 | Jan 2020 | Mar 2020 | Mar 2020

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

# JavaScript if, else, and else if

Conditional statements are used to perform different actions based on different conditions.

## Conditional Statements

Very often when you write code, you want to perform different actions for different decisions.

You can use conditional statements in your code to do this.

In JavaScript we have the following conditional statements:

* Use if to specify a block of code to be executed, if a specified condition is true
* Use else to specify a block of code to be executed, if the same condition is false
* Use else if to specify a new condition to test, if the first condition is false
* Use switch to specify many alternative blocks of code to be executed

The switch statement is described in the next chapter.

## The if Statement

Use the if statement to specify a block of JavaScript code to be executed if a condition is true.

Syntax

`if (condition) {`
  `//  block of code to be executed if the condition is true`
`}`

Note that if is in lowercase letters. Uppercase letters (If or IF) will generate a JavaScript error.

Example

Make a "Good day" greeting if the hour is less than 18:00:

if (hour < 18) {
  greeting = "Good day";
}

The result of greeting will be:

`Good day`

## The else Statement

Use the else statement to specify a block of code to be executed if the condition is false.

if (condition) {
  //  block of code to be executed if the condition is true
} else {
  //  block of code to be executed if the condition is false
}

Example

If the hour is less than 18, create a "Good day" greeting, otherwise "Good evening":

if (hour < 18) {
  greeting = "Good day";
} else {
  greeting = "Good evening";
}

The result of greeting will be:

Good day

## The else if Statement

Use the else if statement to specify a new condition if the first condition is false.

Syntax

`if (condition1) {`
  `//  block of code to be executed if condition1 is true`
`} else if (condition2) {`
  `//  block of code to be executed if the condition1 is false and condition2 is true`
`} else {`
  `//  block of code to be executed if the condition1 is false and condition2 is false`
`}`


Example

If time is less than 10:00, create a "Good morning" greeting, if not, but time is less than 20:00, create a "Good day" greeting, otherwise a "Good evening":

if (time < 10) {
  greeting = "Good morning";
} else if (time < 20) {
  greeting = "Good day";
} else {
  greeting = "Good evening";
}

The result of greeting will be:

Good morning

### More Examples

[Random link](https://www.w3schools.com/js/tryit.asp?filename=tryjs_randomlink)

This example will write a link to either W3Schools or to the World Wildlife Foundation (WWF). By using a random number, there is a 50% chance for each of the links.

# JavaScript Switch Statement

The switch statement is used to perform different actions based on different conditions.

## The JavaScript Switch Statement

Use the switch statement to select one of many code blocks to be executed.

Syntax

switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}

This is how it works:

* The switch expression is evaluated once.
* The value of the expression is compared with the values of each case.
* If there is a match, the associated block of code is executed.
* If there is no match, the default code block is executed.

Example

The getDay() method returns the weekday as a number between 0 and 6.

(Sunday=0, Monday=1, Tuesday=2 ..)

This example uses the weekday number to calculate the weekday name:

switch (new Date().getDay()) {
  case 0:
    day = "Sunday";
    break;
  case 1:
    day = "Monday";
    break;
  case 2:
     day = "Tuesday";
    break;
  case 3:
    day = "Wednesday";
    break;
  case 4:
    day = "Thursday";
    break;
  case 5:
    day = "Friday";
    break;
  case 6:
    day = "Saturday";
}

The result of day will be:

Tuesday

## The break Keyword

When JavaScript reaches a break keyword, it breaks out of the switch block.

This will stop the execution inside the switch block.

It is not necessary to break the last case in a switch block. The block breaks (ends) there anyway.

Note: If you omit the break statement, the next case will be executed even if the evaluation does not match the case.

## The default Keyword

The default keyword specifies the code to run if there is no case match:

Example

The getDay() method returns the weekday as a number between 0 and 6.

If today is neither Saturday (6) nor Sunday (0), write a default message:

switch (new Date().getDay()) {
  case 6:
    text = "Today is Saturday";
    break;
  case 0:
    text = "Today is Sunday";
    break;
  default:
    text = "Looking forward to the Weekend";
}

The result of text will be:

Looking forward to the Weekend

The default case does not have to be the last case in a switch block:

Example

switch (new Date().getDay()) {
  default:
    text = "Looking forward to the Weekend";
    break;
  case 6:
    text = "Today is Saturday";
    break;
  case 0:
    text = "Today is Sunday";
}

If default is not the last case in the switch block, remember to end the default case with a break.

## Common Code Blocks

Sometimes you will want different switch cases to use the same code.

In this example case 4 and 5 share the same code block, and 0 and 6 share another code block:

Example

switch (new Date().getDay()) {
  case 4:
  case 5:
    text = "Soon it is Weekend";
    break;
  case 0:
  case 6:
    text = "It is Weekend";
    break;
  default:
    text = "Looking forward to the Weekend";
}

## Switching Details

If multiple cases matches a case value, the first case is selected.

If no matching cases are found, the program continues to the default label.

If no default label is found, the program continues to the statement(s) after the switch.

## Strict Comparison

Switch cases use strict comparison (===).

The values must be of the same type to match.

A strict comparison can only be true if the operands are of the same type.

In this example there will be no match for x:

Example

let x = "0";
switch (x) {
  case 0:
    text = "Off";
    break;
  case 1:
    text = "On";
    break;
  default:
    text = "No value found";
}

# JavaScript For Loop

Loops can execute a block of code a number of times.

## JavaScript Loops

Loops are handy, if you want to run the same code over and over again, each time with a different value.

Often this is the case when working with arrays:

Instead of writing:

text += cars[0] + "<br>";
text += cars[1] + "<br>";
text += cars[2] + "<br>";
text += cars[3] + "<br>";
text += cars[4] + "<br>";
text += cars[5] + "<br>";

You can write:

for (let i = 0; i < cars.length; i++) {
  text += cars[i] + "<br>";
}

## Different Kinds of Loops

JavaScript supports different kinds of loops:

* `for` - loops through a block of code a number of times
* `for/in` - loops through the properties of an object
* `for/of` - loops through the values of an iterable object
* `while `- loops through a block of code while a specified condition is true
* `do/while` - also loops through a block of code while a specified condition is true

## The For Loop

The for statement creates a loop with 3 optional expressions:

`for (expression 1; expression 2; expression 3) {`
  `// code block to be executed`
`}`

Expression 1 is executed (one time) before the execution of the code block.

Expression 2 defines the condition for executing the code block.

Expression 3 is executed (every time) after the code block has been executed.

Example
for (let i = 0; i < 5; i++) {
  text += "The number is " + i + "<br>";
}

From the example above, you can read:

Expression 1 sets a variable before the loop starts (let i = 0).

Expression 2 defines the condition for the loop to run (i must be less than 5).

Expression 3 increases a value (i++) each time the code block in the loop has been executed.

### Expression 1

Normally you will use expression 1 to initialize the variable used in the loop (let i = 0).

This is not always the case. JavaScript doesn't care. Expression 1 is optional.

You can initiate many values in expression 1 (separated by comma):

Example

for (let i = 0, len = cars.length, text = ""; i < len; i++) {
  text += cars[i] + "<br>";
}

And you can omit expression 1 (like when your values are set before the loop starts):

Example

let i = 2;
let len = cars.length;
let text = "";
for (; i < len; i++) {
  text += cars[i] + "<br>";
}

### Expression 2

Often expression 2 is used to evaluate the condition of the initial variable.

This is not always the case. JavaScript doesn't care. Expression 2 is also optional.

If expression 2 returns true, the loop will start over again. If it returns false, the loop will end.

If you omit expression 2, you must provide a break inside the loop. Otherwise the loop will never end. This will crash your browser. Read about breaks in a later chapter of this tutorial.

### Expression 3

Often expression 3 increments the value of the initial variable.

This is not always the case. JavaScript doesn't care. Expression 3 is optional.

Expression 3 can do anything like negative increment (i--), positive increment (i = i + 15), or anything else.

Expression 3 can also be omitted (like when you increment your values inside the loop):

Example

let i = 0;
let len = cars.length;
let text = "";
for (; i < len; ) {
  text += cars[i] + "<br>";
  i++;
}

## Loop Scope

Using `var `in a loop:

Example
var i = 5;

for (var i = 0; i < 10; i++) {
  // some code
}

// Here i is 10

Using `let` in a loop:

Example

let i = 5;

for (let i = 0; i < 10; i++) {
  // some code
}

// Here i is 5

In the first example, using var, the variable declared in the loop redeclares the variable outside the loop.

In the second example, using let, the variable declared in the loop does not redeclare the variable outside the loop.

When let is used to declare the i variable in a loop, the i variable will only be visible within the loop.


## For/Of and For/In Loops

The for/in loop and the for/of loop are explained in the next chapter.

## While Loops

The while loop and the do/while are explained in the next chapters.

# JavaScript For In

## The For In Loop

The JavaScript for in statement loops through the properties of an Object:

Syntax

for (key in object) {
  // code block to be executed
}

Example

const person = {fname:"John", lname:"Doe", age:25};

let text = "";
for (let x in person) {
  text += person[x];
}

Example Explained

* The for in loop iterates over a person object
* Each iteration returns a key (x)
* The key is used to access the value of the key
* The value of the key is person[x]

## For In Over Arrays

The JavaScript for in statement can also loop over the properties of an Array:

Syntax
for (variable in array) {
  code
}

Example

const numbers = [45, 4, 9, 16, 25];

let txt = "";
for (let x in numbers) {
  txt += numbers[x];
}

Do not use for in over an Array if the index order is important.

The index order is implementation-dependent, and array values may not be accessed in the order you expect.

It is better to use a for loop, a for of loop, or Array.forEach() when the order is important.

## Array.forEach()

The forEach() method calls a function (a callback function) once for each array element.

Example

const numbers = [45, 4, 9, 16, 25];

let txt = "";
numbers.forEach(myFunction);

function myFunction(value, index, array) {
  txt += value;
}

Note that the function takes 3 arguments:

* The item value
* The item index
* The array itself

The example above uses only the value parameter. It can be rewritten to:

Example
const numbers = [45, 4, 9, 16, 25];

let txt = "";
numbers.forEach(myFunction);

function myFunction(value) {
  txt += value;
}

# JavaScript For Of

## The For Of Loop

The JavaScript for of statement loops through the values of an iterable object.

It lets you loop over iterable data structures such as Arrays, Strings, Maps, NodeLists, and more:

Syntax

`for (variable of iterable) {`
  `// code block to be executed`
`}`

variable - For every iteration the value of the next property is assigned to the variable. Variable can be declared with const, let, or var.

iterable - An object that has iterable properties.

## Browser Support

For/of was added to JavaScript in 2015 ([ES6](https://www.w3schools.com/js/js_es6.asp))

Safari 7 was the first browser to support for of:

Chrome 38	Edge 12	Firefox 51	Safari 7	Opera 25
Oct 2014	Jul 2015	Oct 2016	Oct 2013	Oct 2014


For/of is not supported in Internet Explorer.

## Looping over an Array

Example

const cars = ["BMW", "Volvo", "Mini"];

let text = "";
for (let x of cars) {
  text += x;
}

## Looping over a String

Example

let language = "JavaScript";

let text = "";
for (let x of language) {
text += x;
}

## The While Loop

The `while` loop and the `do/while` loop are explained in the next chapter.

# JavaScript While Loop

Loops can execute a block of code as long as a specified condition is true.

## The While Loop

The while loop loops through a block of code as long as a specified condition is true.

Syntax

`while (condition) {`
  `// code block to be executed`
`}`

Example

In the following example, the code in the loop will run, over and over again, as long as a variable (i) is less than 10:

Example

while (i < 10) {
  text += "The number is " + i;
  i++;
}

If you forget to increase the variable used in the condition, the loop will never end. This will crash your browser.

## The Do While Loop

The do while loop is a variant of the while loop. This loop will execute the code block once, before checking if the condition is true, then it will repeat the loop as long as the condition is true.

Syntax

do {
  // code block to be executed
}
while (condition);

Example

The example below uses a do while loop. The loop will always be executed at least once, even if the condition is false, because the code block is executed before the condition is tested:

Example

do {
  text += "The number is " + i;
  i++;
}
while (i < 10);

Do not forget to increase the variable used in the condition, otherwise the loop will never end!

## Comparing For and While

If you have read the previous chapter, about the for loop, you will discover that a while loop is much the same as a for loop, with statement 1 and statement 3 omitted.

The loop in this example uses a for loop to collect the car names from the cars array:

Example

const cars = ["BMW", "Volvo", "Saab", "Ford"];
let i = 0;
let text = "";

for (;cars[i];) {
  text += cars[i];
  i++;
}

The loop in this example uses a while loop to collect the car names from the cars array:

Example

const cars = ["BMW", "Volvo", "Saab", "Ford"];
let i = 0;
let text = "";

while (cars[i]) {
  text += cars[i];
  i++;
}

# JavaScript Break and Continue

The `break `statement "jumps out" of a loop.

The `continue `statement "jumps over" one iteration in the loop.

## The Break Statement

You have already seen the break statement used in an earlier chapter of this tutorial. It was used to "jump out" of a switch() statement.

The break statement can also be used to jump out of a loop:

Example

for (let i = 0; i < 10; i++) {
  if (i === 3) { break; }
  text += "The number is " + i + "<br>";
}

In the example above, the break statement ends the loop ("breaks" the loop) when the loop counter (i) is 3.

## The Continue Statement

The continue statement breaks one iteration (in the loop), if a specified condition occurs, and continues with the next iteration in the loop.

This example skips the value of 3:

Example

for (let i = 0; i < 10; i++) {
  if (i === 3) { continue; }
  text += "The number is " + i + "<br>";
}

## JavaScript Labels

To label JavaScript statements you precede the statements with a label name and a colon:

`label:`

`statements`

The break and the continue statements are the only JavaScript statements that can "jump out of" a code block.

Syntax:

`break labelname;`

`continue labelname;`

The continue statement (with or without a label reference) can only be used to skip one loop iteration.

The break statement, without a label reference, can only be used to jump out of a loop or a switch.

With a label reference, the break statement can be used to jump out of any code block:

Example

const cars = ["BMW", "Volvo", "Saab", "Ford"];
list: {
  text += cars[0] + "<br>";
  text += cars[1] + "<br>";
  break list;
  text += cars[2] + "<br>";
  text += cars[3] + "<br>";
}

A code block is a block of code between { and }.

## JavaScript Iterables

Iterables are iterable objects (like Arrays).

Iterables can be accessed with simple and efficient code.

Iterables can be iterated over with for..of loops

## The For Of Loop

The JavaScript for..of statement loops through the elements of an iterable object.

Syntax
for (variable of iterable) {
  // code block to be executed
}

## Iterating

Iterating is easy to understand.

It simply means looping over a sequence of elements.

Here are some easy examples:

* Iterating over a String
* Iterating over an Array

## Iterating Over a String

You can use a for..of loop to iterate over the elements of a string:

Example

const name = "W3Schools";

for (const x of name) {
  // code block to be executed
}

## Iterating Over an Array

You can use a for..of loop to iterate over the elements of an Array:

Example

const letters = ["a","b","c"];

for (const x of letters) {
  // code block to be executed
}

You can learn more details about Iterables in the chapter [JS Object Iterables](https://www.w3schools.com/js/js_object_iterables.asp).

## Iterating Over a Set

You can use a for..of loop to iterate over the elements of a Set:

Example

const letters = new Set(["a","b","c"]);

for (const x of letters) {
  // code block to be executed
}

Sets and Maps are covered in the next chapters.

## Iterating Over a Map

You can use a for..of loop to iterate over the elements of a Map:

Example

const fruits = new Map([
  ["apples", 500],
  ["bananas", 300],
  ["oranges", 200]
]);

for (const x of fruits) {
  // code block to be executed
}

# JavaScript Sets

A JavaScript Set is a collection of unique values.

Each value can only occur once in a Set.

## Essential Set Methods

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
new Set() | Creates a new Set
add() | Adds a new element to the Set
delete() | Removes an element from a Set
has() | Returns true if a value exists in the Set
forEach() | Invokes a callback for each element in the Set
values() | Returns an iterator with all the values in a Set

size | Returns the number of elements in a Set

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## How to Create a Set

You can create a JavaScript Set by:

* Passing an Array to new Set()
* Create a new Set and use add() to add values
* Create a new Set and use add() to add variables

## The new Set() Method

Pass an Array to the new Set() constructor:

Example

// Create a Set
const letters = new Set(["a","b","c"]);

Create a Set and add values:

Example

// Create a Set
const letters = new Set();

// Add Values to the Set
letters.add("a");
letters.add("b");
letters.add("c");

Create a Set and add variables:

Example

// Create a Set
const letters = new Set();

// Create Variables

const a = "a";
const b = "b";
const c = "c";

// Add Variables to the Set
letters.add(a);
letters.add(b);
letters.add(c);

## The add() Method

Example

letters.add("d");
letters.add("e");
If you add equal elements, only the first will be saved:

Example

letters.add("a");
letters.add("b");
letters.add("c");
letters.add("c");
letters.add("c");
letters.add("c");
letters.add("c");
letters.add("c");

##  The forEach() Method

The forEach() method invokes (calls) a function for each Set element:

Example

// Create a Set
const letters = new Set(["a","b","c"]);

// List all Elements
let text = "";
letters.forEach (function(value) {
  text += value;
})

## The values() Method

The values() method returns a new iterator object containing all the values in a Set:

Example

letters.values()   // Returns [object Set Iterator]

Now you can use the Iterator object to access the elements:

Example

// List all Elements
let text = "";
for (const x of letters.values()) {
  text += x;
}

# JavaScript Maps

A Map holds key-value pairs where the keys can be any datatype.

A Map remembers the original insertion order of the keys.

## Essential Map Methods

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
new Map() | Creates a new Map
set() | Sets the value for a key in a Map
get() | Gets the value for a key in a Map
delete() | Removes a Map element specified by the key
has() | Returns true if a key exists in a Map
forEach() | Calls a function for each key/value pair in a Map
entries() | Returns an iterator with the [key, value] pairs in a Map

size | Returns the number of elements in a Map

<!--EndFragment-->
</body>
</html>

## How to Create a Map

You can create a JavaScript Map by:

* Passing an Array to new Map()
* Create a Map and use Map.set()

## The new Map() Method

You can create a Map by passing an Array to the new Map() constructor:

Example

// Create a Map
const fruits = new Map([
  ["apples", 500],
  ["bananas", 300],
  ["oranges", 200]
]);

## The set() Method

You can add elements to a Map with the `set()` method:

Example

// Create a Map
const fruits = new Map();

// Set Map Values
fruits.set("apples", 500);
fruits.set("bananas", 300);
fruits.set("oranges", 200);

The `set()` method can also be used to change existing Map values:

Example

fruits.set("apples", 200);

## The get() Method

The `get()` method gets the value of a key in a Map:

Example

fruits.get("apples");    // Returns 500

## The size Property

The size property returns the number of elements in a Map:

Example

fruits.size;

## The delete() Method

The `delete() `method removes a Map element:

Example

fruits.delete("apples");

## The has() Method

The `has()` method returns true if a key exists in a Map:

Example

fruits.has("apples");

Try This:

fruits.delete("apples");
fruits.has("apples");

## JavaScript Objects vs Maps

Differences between JavaScript Objects and Maps:

<html>
<body>
<!--StartFragment-->
Object | Map
-- | --
Not directly iterable | Directly iterable
Do not have a size property | Have a size property
Keys must be Strings (or Symbols) | Keys can be any datatype
Keys are not well ordered | Keys are ordered by insertion
Have default keys | Do not have default keys

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## The forEach() Method

The `forEach()` method calls a function for each key/value pair in a Map:

Example

// List all entries
let text = "";
fruits.forEach (function(value, key) {
  text += key + ' = ' + value;
})

## The entries() Method

The `entries()` method returns an iterator object with the [key, values] in a Map:

Example

// List all entries
let text = "";
for (const x of fruits.entries()) {
  text += x;
}

## Browser Support

JavaScript Maps are supported in all browsers, except Internet Explorer:

<html>
<body>
<!--StartFragment-->
Chrome | Edge | Firefox | Safari | Opera
-- | -- | -- | -- | --


<!--EndFragment-->
</body>
</html>

 # JavaScript typeof

In JavaScript there are 5 different data types that can contain values:

* string
* number
* boolean
* object
* function

There are 6 types of objects:

* Object
* Date
* Array
* String
* Number
* Boolean

And 2 data types that cannot contain values:

* null
* undefined

## The typeof Operator

You can use the typeof operator to find the data type of a JavaScript variable.

Example

typeof "John"                 // Returns "string"
typeof 3.14                   // Returns "number"
typeof NaN                    // Returns "number"
typeof false                  // Returns "boolean"
typeof [1,2,3,4]              // Returns "object"
typeof {name:'John', age:34}  // Returns "object"
typeof new Date()             // Returns "object"
typeof function () {}         // Returns "function"
typeof myCar                  // Returns "undefined" *
typeof null                   // Returns "object"

Please observe:

* The data type of NaN is number
* The data type of an array is object
* The data type of a date is object
* The data type of null is object
* The data type of an undefined variable is undefined *
* The data type of a variable that has not been assigned a value is also undefined *

You cannot use typeof to determine if a JavaScript object is an array (or a date).

## Primitive Data

A primitive data value is a single simple data value with no additional properties and methods.

The typeof operator can return one of these primitive types:

* string
* number
* boolean
* undefined

Example

typeof "John"              // Returns "string"
typeof 3.14                // Returns "number"
typeof true                // Returns "boolean"
typeof false               // Returns "boolean"
typeof x                   // Returns "undefined" (if x has no value)

## Complex Data

The typeof operator can return one of two complex types:

* function
* object

The typeof operator returns "object" for objects, arrays, and null.

The typeof operator does not return "object" for functions.

Example

typeof {name:'John', age:34} // Returns "object"
typeof [1,2,3,4]             // Returns "object" (not "array", see note below)
typeof null                  // Returns "object"
typeof function myFunc(){}   // Returns "function"

The typeof operator returns "object" for arrays because in JavaScript arrays are objects.

## The Data Type of typeof

The typeofoperator is not a variable. It is an operator. Operators ( + - * / ) do not have any data type.

But, the typeof operator always returns a string (containing the type of the operand).

## The constructor Property

The constructor property returns the constructor function for all JavaScript variables.

Example

function isArray(myArray) {
  return myArray.constructor.toString().indexOf("Array") > -1;
}

Or even simpler, you can check if the object is an Array function:

Example

function isArray(myArray) {
  return myArray.constructor === Array;
}

You can check the constructor property to find out if an object is a Date (contains the word "Date"):

Example

function isDate(myDate) {
  return myDate.constructor.toString().indexOf("Date") > -1;
}

Or even simpler, you can check if the object is a Date function:

Example

function isDate(myDate) {
  return myDate.constructor === Date;
}

## Undefined

In JavaScript, a variable without a value, has the value undefined. The type is also undefined.

Example

let car;    // Value is undefined, type is undefined
Any variable can be emptied, by setting the value to undefined. The type will also be undefined.

Example

car = undefined;    // Value is undefined, type is undefined

## Empty Values

An empty value has nothing to do with undefined.

An empty string has both a legal value and a type.

Example

let car = "";    // The value is "", the typeof is "string"

## Null

In JavaScript null is "nothing". It is supposed to be something that doesn't exist.

Unfortunately, in JavaScript, the data type of null is an object.

You can consider it a bug in JavaScript that typeof null is an object. It should be null.

You can empty an object by setting it to null:

Example

let person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
person = null;    // Now value is null, but type is still an object
You can also empty an object by setting it to undefined:

Example

let person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
person = undefined;   // Now both value and type is undefined

## Difference Between Undefined and Null

undefined and null are equal in value but different in type:

typeof undefined           // undefined
typeof null                // object

null === undefined         // false
null == undefined          // true

## The instanceof Operator

The instanceof operator returns true if an object is an instance of the specified object:

Example

const cars = ["Saab", "Volvo", "BMW"];

(cars instanceof Array);
(cars instanceof Object);
(cars instanceof String);
(cars instanceof Number);

## The void Operator

The void operator evaluates an expression and returns undefined. This operator is often used to obtain the undefined primitive value, using "void(0)" (useful when evaluating an expression without using the return value).

Example
`<a href="javascript:void(0);">`
  `Useless link`
`</a>`

`<a href="javascript:void(document.body.style.backgroundColor='red');">`
  `Click me to change the background color of body to red`
`</a>`


# JavaScript Type Conversion

* Converting Strings to Numbers
* Converting Numbers to Strings
* Converting Dates to Numbers
* Converting Numbers to Dates
* Converting Booleans to Numbers
* Converting Numbers to Booleans

## JavaScript Type Conversion

JavaScript variables can be converted to a new variable and another data type:

* By the use of a JavaScript function
* Automatically by JavaScript itself

## Converting Strings to Numbers

The global method Number() converts a variable (or a value) into a number.

A numeric string (like "3.14") converts to a number (like 3.14).

An empty string (like "") converts to 0.

A non numeric string (like "John") converts to NaN (Not a Number).

Examples

These will convert:

Number("3.14")
Number(Math.PI)
Number(" ")
Number("")

These will not convert:

Number("99 88")
Number("John")

## Number Methods

In the chapter [Number Methods](https://www.w3schools.com/js/js_number_methods.asp), you will find more methods that can be used to convert strings to numbers:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
Number() | Returns a number, converted from its argument

parseFloat() | Parses a string and returns a floating point number
parseInt() | Parses a string and returns an integer

<!--EndFragment-->
</body>
</html>

## The Unary + Operator

The unary + operator can be used to convert a variable to a number:

Example

let y = "5";      // y is a string
let x = + y;      // x is a number


If the variable cannot be converted, it will still become a number, but with the value NaN (Not a Number):

Example

let y = "John";   // y is a string
let x = + y;      // x is a number (NaN)

## Converting Numbers to Strings

The global method String() can convert numbers to strings.

It can be used on any type of numbers, literals, variables, or expressions:

Example

String(x)         // returns a string from a number variable x
String(123)       // returns a string from a number literal 123
String(100 + 23)  // returns a string from a number from an expression

The Number method toString() does the same.

Example

x.toString()
(123).toString()
(100 + 23).toString()

## More Methods

In the chapter [Number Methods](https://www.w3schools.com/js/js_number_methods.asp), you will find more methods that can be used to convert numbers to strings:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
toExponential() | Returns a string, with a number rounded and written using exponential notation.
toFixed() | Returns a string, with a number rounded and written with a specified number of decimals.
toPrecision() | Returns a string, with a number written with a specified length

<!--EndFragment-->
</body>
</html>

## Converting Dates to Numbers

The global method Number() can be used to convert dates to numbers.

d = new Date();
Number(d)          // returns 1404568027739
The date method getTime() does the same.

d = new Date();
d.getTime()        // returns 1404568027739


## Converting Dates to Strings

The global method String() can convert dates to strings.

String(Date())  // returns "Thu Jul 17 2014 15:38:19 GMT+0200 (W. Europe Daylight Time)"

The Date method toString() does the same.

Example

Date().toString()  // returns "Thu Jul 17 2014 15:38:19 GMT+0200 (W. Europe Daylight Time)"

In the chapter [Date Methods](https://www.w3schools.com/js/js_date_methods.asp), you will find more methods that can be used to convert dates to strings:

<html>
<body>
<!--StartFragment-->
Method | Description
-- | --
getDate() | Get the day as a number (1-31)
getDay() | Get the weekday a number (0-6)
getFullYear() | Get the four digit year (yyyy)
getHours() | Get the hour (0-23)
getMilliseconds() | Get the milliseconds (0-999)
getMinutes() | Get the minutes (0-59)
getMonth() | Get the month (0-11)
getSeconds() | Get the seconds (0-59)
getTime() | Get the time (milliseconds since January 1, 1970)

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Converting Booleans to Numbers

The global method Number() can also convert booleans to numbers.

Number(false)     // returns 0
Number(true)      // returns 1

## Converting Booleans to Strings

The global method `String()` can convert booleans to strings.

String(false)      // returns "false"
String(true)       // returns "true"

The Boolean method `toString()` does the same.

false.toString()   // returns "false"
true.toString()    // returns "true"

## Automatic Type Conversion

When JavaScript tries to operate on a "wrong" data type, it will try to convert the value to a "right" type.

The result is not always what you expect:

`5 + null    // returns 5         because null is converted to 0`

`"5" + null  // returns "5null"   because null is converted to "null"`

`"5" + 2     // returns "52"      because 2 is converted to "2"`

`"5" - 2     // returns 3         because "5" is converted to 5`

`"5" * "2"   // returns 10        because "5" and "2" are converted to 5 and 2`

## Automatic String Conversion

JavaScript automatically calls the variable's toString() function when you try to "output" an object or a variable:

document.getElementById("demo").innerHTML = myVar;

// if myVar = {name:"Fjohn"}  // toString converts to "[object Object]"

// if myVar = [1,2,3,4]       // toString converts to "1,2,3,4"

// if myVar = new Date()      // toString converts to "Fri Jul 18 2014 09:08:55 GMT+0200"

Numbers and booleans are also converted, but this is not very visible:

// if myVar = 123             // toString converts to "123"

// if myVar = true            // toString converts to "true"

// if myVar = false           // toString converts to "false"

## JavaScript Type Conversion Table

This table shows the result of converting different JavaScript values to Number, String, and Boolean:

<html>
<body>
<!--StartFragment--><div class="w3-responsive" style="box-sizing: inherit; display: block; overflow-x: auto; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; margin: -16px 0px;">
OriginalValue | Convertedto Number | Convertedto String | Convertedto Boolean | Try it
-- | -- | -- | -- | --
false | 0 | "false" | false | Try it »
true | 1 | "true" | true | Try it »
0 | 0 | "0" | false | Try it »
1 | 1 | "1" | true | Try it »
"0" | 0 | "0" | true | Try it »
"000" | 0 | "000" | true | Try it »
"1" | 1 | "1" | true | Try it »
NaN | NaN | "NaN" | false | Try it »
Infinity | Infinity | "Infinity" | true | Try it »
-Infinity | -Infinity | "-Infinity" | true | Try it »
"" | 0 | "" | false | Try it »
"20" | 20 | "20" | true | Try it »
"twenty" | NaN | "twenty" | true | Try it »
[ ] | 0 | "" | true | Try it »
[20] | 20 | "20" | true | Try it »
[10,20] | NaN | "10,20" | true | Try it »
["twenty"] | NaN | "twenty" | true | Try it »
["ten","twenty"] | NaN | "ten,twenty" | true | Try it »
function(){} | NaN | "function(){}" | true | Try it »
{ } | NaN | "[object Object]" | true | Try it »
null | 0 | "null" | false | Try it »
undefined | NaN | "undefined" | false | Try it »

</div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

Values in quotes indicate string values.

**Red values** indicate values (some) programmers might not expect.

# JavaScript Bitwise Operations

## JavaScript Bitwise Operators


Operator	Name	Description

&	AND	Sets each bit to 1 if both bits are 1

|	OR	Sets each bit to 1 if one of two bits is 1

^	XOR	Sets each bit to 1 if only one of two bits is 1

~	NOT	Inverts all the bits

<<	Zero fill left shift	Shifts left by pushing zeros in from the right and let the leftmost bits fall off

>>	Signed right shift	Shifts right by pushing copies of the leftmost bit in from the left, and let the rightmost bits fall off

>>>	Zero fill right shift	Shifts right by pushing zeros in from the left, and let the rightmost bits fall off


Examples

<html>
<body>
<!--StartFragment-->
Operation | Result | Same as | Result
-- | -- | -- | --
5 & 1 | 1 | 0101 & 0001 | 0001
5 \| 1 | 5 | 0101 \| 0001 | 0101
~ 5 | 10 | ~0101 | 1010
5 << 1 | 10 | 0101 << 1 | 1010
5 ^ 1 | 4 | 0101 ^ 0001 | 0100
5 >> 1 | 2 | 0101 >> 1 | 0010
5 >>> 1 | 2 | 0101 >>> 1 | 0010

<!--EndFragment-->
</body>
</html>

## JavaScript Uses 32 bits Bitwise Operands

JavaScript stores numbers as 64 bits floating point numbers, but all bitwise operations are performed on 32 bits binary numbers.

Before a bitwise operation is performed, JavaScript converts numbers to 32 bits signed integers.

After the bitwise operation is performed, the result is converted back to 64 bits JavaScript numbers.

The examples above uses 4 bits unsigned binary numbers. Because of this ~ 5 returns 10.

Since JavaScript uses 32 bits signed integers, it will not return 10. It will return -6.

00000000000000000000000000000101 (5)

11111111111111111111111111111010 (~5 = -6)

A signed integer uses the leftmost bit as the minus sign.

## JavaScript Bitwise AND

When a bitwise AND is performed on a pair of bits, it returns 1 if both bits are 1.

One bit example:

<html>
<body>
<!--StartFragment--><div class="w3-half" style="box-sizing: inherit; float: left; width: 445.906px; padding: 0px 8px; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Operation | Result
-- | --
0 & 0 | 0
0 & 1 | 0
1 & 0 | 0
1 & 1 | 1

</div><!--EndFragment-->
</body>
</html>

## JavaScript Bitwise XOR

When a bitwise XOR is performed on a pair of bits, it returns 1 if the bits are different:

One bit example: 4 bits example:

<html>
<body>
<!--StartFragment--><div class="w3-half" style="box-sizing: inherit; float: left; width: 445.906px; padding: 0px 8px; color: rgb(0, 0, 0); font-family: Verdana, sans-serif; font-size: 15px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Operation | Result
-- | --
0 ^ 0 | 0
0 ^ 1 | 1
1 ^ 0 | 1
1 ^ 1 | 0

</div><!--EndFragment-->
</body>
</html>

## JavaScript Bitwise AND (&)

Bitwise AND returns 1 only if both bits are 1:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
1 | 00000000000000000000000000000001
5 & 1 | 00000000000000000000000000000001 (1)

<!--EndFragment-->
</body>
</html>

Example

let x = 5 & 1;

## JavaScript Bitwise OR (|)

Bitwise OR returns 1 if one of the bits is 1:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
1 | 00000000000000000000000000000001
5 \| 1 | 00000000000000000000000000000101 (5)

<!--EndFragment-->
</body>
</html>

Example

let x = 5 | 1;

## JavaScript Bitwise XOR (^)

Bitwise XOR returns 1 if the bits are different:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
1 | 00000000000000000000000000000001
5 ^ 1 | 00000000000000000000000000000100 (4)

<!--EndFragment-->
</body>
</html>

Example

let x = 5 ^ 1;

## JavaScript Bitwise NOT (~)

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
~5 | 11111111111111111111111111111010 (-6)

<!--EndFragment-->
</body>
</html>

Example

let x = ~5;

## JavaScript (Zero Fill) Bitwise Left Shift (<<)

This is a zero fill left shift. One or more zero bits are pushed in from the right, and the leftmost bits fall off:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
5 << 1 | 00000000000000000000000000001010 (10)

<!--EndFragment-->
</body>
</html>

Example

let x = 5 << 1;

## JavaScript (Sign Preserving) Bitwise Right Shift (>>)

This is a sign preserving right shift. Copies of the leftmost bit are pushed in from the left, and the rightmost bits fall off:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
-5 | 11111111111111111111111111111011
-5 >> 1 | 11111111111111111111111111111101 (-3)

<!--EndFragment-->
</body>
</html>

Example

let x = -5 >> 1;

## JavaScript (Zero Fill) Right Shift (>>>)

This is a zero fill right shift. One or more zero bits are pushed in from the left, and the rightmost bits fall off:

<html>
<body>
<!--StartFragment-->
Decimal | Binary
-- | --
5 | 00000000000000000000000000000101
5 >>> 1 | 00000000000000000000000000000010 (2)

<!--EndFragment-->
</body>
</html>

Example

let x = 5 >>> 1;

## Binary Numbers

Binary numbers with only one bit set are easy to understand:

<html>
<body>
<!--StartFragment-->
Binary Representation | Decimal value
-- | --
00000000000000000000000000000001 | 1
00000000000000000000000000000010 | 2
00000000000000000000000000000100 | 4
00000000000000000000000000001000 | 8
00000000000000000000000000010000 | 16
00000000000000000000000000100000 | 32
00000000000000000000000001000000 | 64

<!--EndFragment-->
</body>
</html>

Setting a few more bits reveals the binary pattern:

<html>
<body>
<!--StartFragment-->
Binary Representation | Decimal value
-- | --
00000000000000000000000000000101 | 5 (4 + 1)
00000000000000000000000000001101 | 13 (8 + 4 + 1)
00000000000000000000000000101101 | 45 (32 + 8 + 4 + 1)

<!--EndFragment-->
</body>
</html>

JavaScript binary numbers are stored in two's complement format.

This means that a negative number is the bitwise NOT of the number plus 1:

<html>
<body>
<!--StartFragment-->
Binary Representation | Decimal value
-- | --
00000000000000000000000000000101 | 5
11111111111111111111111111111011 | -5
00000000000000000000000000000110 | 6
11111111111111111111111111111010 | -6
00000000000000000000000000101000 | 40
11111111111111111111111111011000 | -40

<!--EndFragment-->
</body>
</html>

## **Joke:**
There are only 10 types of people in the world: those who understand binary and those who don't.

## Converting Decimal to Binary

Example

function dec2bin(dec){

  return (dec >>> 0).toString(2);

}


## Converting Binary to Decimal

Example

function bin2dec(bin){

  return parseInt(bin, 2).toString(10);

}

# JavaScript Regular Expressions

A regular expression is a sequence of characters that forms a search pattern.

The search pattern can be used for text search and text replace operations.

## What Is a Regular Expression?

A regular expression is a sequence of characters that forms a search pattern.

When you search for data in a text, you can use this search pattern to describe what you are searching for.

A regular expression can be a single character, or a more complicated pattern.

Regular expressions can be used to perform all types of text search and text replace operations.

Syntax

_/pattern/modifiers;_

Example

`/w3schools/i;`

Example explained:

**/w3schools/i**  is a regular expression.

_**w3schools  **_is a pattern (to be used in a search).

**_i_**  is a modifier (modifies the search to be case-insensitive).

## Using String Methods

In JavaScript, regular expressions are often used with the two string methods: search() and replace().

The search() method uses an expression to search for a match, and returns the position of the match.

The replace() method returns a modified string where the pattern is replaced.

## Using String search() With a String

The search() method searches a string for a specified value and returns the position of the match:

Example

Use a string to do a search for "W3schools" in a string:

let text = "Visit W3Schools!";

let n = text.search("W3Schools");

The result in n will be:


6

## Using String search() With a Regular Expression

Example

Use a regular expression to do a case-insensitive search for "w3schools" in a string:

let text = "Visit W3Schools";

let n = text.search(/w3schools/i);

The result in n will be:

6

## Using String replace() With a String

The replace() method replaces a specified value with another value in a string:

let text = "Visit Microsoft!";

let result = text.replace("Microsoft", "W3Schools");

## Use String replace() With a Regular Expression

Example

Use a case insensitive regular expression to replace Microsoft with W3Schools in a string:

let text = "Visit Microsoft!";

let result = text.replace(/microsoft/i, "W3Schools");

The result in res will be:

Visit W3Schools!

## Did You Notice?

Regular expression arguments (instead of string arguments) can be used in the methods above.

Regular expressions can make your search much more powerful (case insensitive for example).

## Regular Expression Modifiers

Modifiers can be used to perform case-insensitive more global searches:

<html>
<body>
<!--StartFragment-->
Modifier | Description | Try it
-- | -- | --
i | Perform case-insensitive matching | Try it »
g | Perform a global match (find all matches rather than stopping after the first match) | Try it »
m | Perform multiline matching | Try it »

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Regular Expression Patterns

Brackets are used to find a range of characters:

<html>
<body>
<!--StartFragment-->
Expression | Description | Try it
-- | -- | --
[abc] | Find any of the characters between the brackets | Try it »
[0-9] | Find any of the digits between the brackets | Try it »
(x\|y) | Find any of the alternatives separated with \|

<!--EndFragment-->
</body>
</html>

**Metacharacters **are characters with a special meaning:

<html>
<body>
<!--StartFragment-->
Metacharacter | Description | Try it
-- | -- | --
\d | Find a digit | Try it »
\s | Find a whitespace character | Try it »
\b | Find a match at the beginning of a word like this: \bWORD, or at the end of a word like this: WORD\b | Try it »Try it »
\uxxxx | Find the Unicode character specified by the hexadecimal number xxxx

<!--EndFragment-->
</body>
</html>

**Quantifiers** define quantities:

<html>
<body>
<!--StartFragment-->
Quantifier | Description | Try it
-- | -- | --
n+ | Matches any string that contains at least one n | Try it »
n* | Matches any string that contains zero or more occurrences of n | Try it »
n? | Matches any string that contains zero or one occurrences of n

<!--EndFragment-->
</body>
</html>

## Using the RegExp Object

In JavaScript, the RegExp object is a regular expression object with predefined properties and methods.

## Using test()

The `test()` method is a RegExp expression method.

It searches a string for a pattern, and returns true or false, depending on the result.

The following example searches a string for the character "e":

Example

const pattern = /e/;

pattern.test("The best things in life are free!");

Since there is an "e" in the string, the output of the code above will be:

true

You don't have to put the regular expression in a variable first. The two lines above can be shortened to one:

/e/.test("The best things in life are free!");

## Using exec()

The exec() method is a RegExp expression method.

It searches a string for a specified pattern, and returns the found text as an object.

If no match is found, it returns an empty (null) object.

The following example searches a string for the character "e":

Example

/e/.exec("The best things in life are free!");

## Complete RegExp Reference

For a complete reference, go to our [Complete JavaScript RegExp Reference](https://www.w3schools.com/jsref/jsref_obj_regexp.asp).

The reference contains descriptions and examples of all RegExp properties and methods.

# JavaScript Operator Precedence

Operator precedence describes the order in which operations are performed in an arithmetic expression.

Multiplication (*) and division (/) have higher precedence than addition (+) and subtraction (-).

As in traditional mathematics, multiplication is done first:

let x = 100 + 50 * 3;

When using parentheses, operations inside the parentheses are computed first:

let x = (100 + 50) * 3;

Operations with the same precedence (like * and /) are computed from left to right:

let x = 100 / 50 * 3;

## Operator Precedence Values

Expressions in parentheses are computed **before **the rest of the expression

Function are executed **before** the result is used in the rest of the expression

<html>
<body>
<!--StartFragment-->
Val | Operator | Description | Example
-- | -- | -- | --

18 | ( ) | Expression Grouping | (100 + 50) * 3

17 | . | Member Of | person.name

17 | [] | Member Of | person["name"]

17 | ?. | Optional Chaining ES2020 | x ?. y

17 | () | Function Call | myFunction()

17 | new | New with Arguments | new Date("June 5,2022")

16 | new | New without Arguments | new Date()

<!--EndFragment-->
</body>
</html>

## Increment Operators

Postfix increments are executed **before** prefix increments

<html>
<body>
<!--StartFragment-->
15 | ++ | Postfix Increment | i++
-- | -- | -- | --
15 | -- | Postfix Decrement | i--
14 | ++ | Prefix Increment | ++i
14 | -- | Prefix Decrement | --i

<!--EndFragment-->
</body>
</html>15	++	[Postfix Increment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_incr2)	i++
15	--	[Postfix Decrement](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_decr2)	i--
14	++	[Prefix Increment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_incr)	++i
14	--	[Prefix Decrement](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_decr)	--i

## NOT Operators

<html>
<body>
<!--StartFragment-->
14 | ! | Logical NOT | !(x==y)
-- | -- | -- | --
14 | ~ | Bitwise NOT | ~x

<!--EndFragment-->
</body>
</html>14	!	[Logical NOT](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_not)	!(x==y)
14	~	[Bitwise NOT](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_not)	~x

## Unary Operators

<html>
<body>
<!--StartFragment-->
14 | + | Unary Plus | +x
-- | -- | -- | --
14 | - | Unary Minus | -x
14 | typeof | Data Type | typeof x
14 | void | Evaluate Void | void(0)
14 | delete | Property Delete | delete myCar.color

<!--EndFragment-->
</body>
</html>14	+	[Unary Plus](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_unary_plus)	+x
14	-	[Unary Minus](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_unary_minus)	-x
14	typeof	[Data Type](https://www.w3schools.com/js/tryit.asp?filename=tryjs_typeof_all)	typeof x
14	void	[Evaluate Void](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_void)	void(0)
14	delete	[Property Delete](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_delete)	delete myCar.color

## Arithmetic Operators

Exponentiations are executed **before** multiplications

Multiplications and divisions are executed **before** additions and subtractions

<html>
<body>
<!--StartFragment-->
13 | ** | Exponentiation ES2016 | 10 ** 2
-- | -- | -- | --
12 | * | Multiplication | 10 * 5
12 | / | Division | 10 / 5
12 | % | Division Remainder | 10 % 5
11 | + | Addition | 10 + 5
11 | - | Subtraction | 10 - 5
11 | + | Concatenation | "John" + "Doe"

<!--EndFragment-->
</body>
</html>13	**	[Exponentiation](https://www.w3schools.com/js/tryit.asp?filename=tryjs_arithmetric_exponent1) [ES2016](https://www.w3schools.com/js/js_2016.asp)	10 ** 2
12	*	[Multiplication](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_mult)	10 * 5

12	/	[Division](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_div)	10 / 5

12	%	[Division Remainder](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_mod)	10 % 5

11	+	[Addition](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_add)	10 + 5

11	-	[Subtraction](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_sub)	10 - 5

11	+	[Concatenation](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_concatenate)	"John" + "Doe"

## Shift Operators

<html>
<body>
<!--StartFragment-->
10 | << | Shift Left | x << 2
-- | -- | -- | --
10 | >> | Shift Right (signed) | x >> 2
10 | >>> | Shift Right (unsigned) | x >>> 2

<!--EndFragment-->
</body>
</html>10	<<	[Shift Left](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_left)	x << 2
10	>>	[Shift Right (signed)](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_right_sign)	x >> 2
10	>>>	[Shift Right (unsigned)](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_right)	x >>> 2

## Relational Operators

<html>
<body>
<!--StartFragment-->
9 | in | Property in Object | "PI" in Math
-- | -- | -- | --
9 | instanceof | Instance of Object | x instanceof Array

<!--EndFragment-->
</body>
</html>9	in	[Property in Object](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_in)	"PI" in Math
9	instanceof	[Instance of Object](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_instanceof)	x instanceof Array

## Comparison Operators

<html>
<body>
<!--StartFragment-->
9 | < | Less than | x < y
-- | -- | -- | --
9 | <= | Less than or equal | x <= y
9 | > | Greater than | x > y
9 | >= | Greater than or equal | x >= Array
8 | == | Equal | x == y
8 | === | Strict equal | x === y
8 | != | Unequal | x != y
8 | !== | Strict unequal | x !== y

<!--EndFragment-->
</body>
</html>9	<	[Less than](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison9)	x < y 
9	<=	[Less than or equal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison11)	x <= y
9	>	[Greater than](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison8)	x > y
9	>=	[Greater than or equal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison10)	x >= Array
8	==	[Equal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison1)	x == y
8	===	[Strict equal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison4)	x === y
8	!=	[Unequal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison5)	x != y
8	!==	[Strict unequal](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison6)	x !== y

## Bitwise Operators

<html>
<body>
<!--StartFragment-->

7 | & | Bitwise AND | x & y

-- | -- | -- | --

6 | ^ | Bitwise XOR | x ^ y

5 | \| | Bitwise OR | x \| y

<!--EndFragment-->
</body>
</html>7	&	[Bitwise AND](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_and)	x & y
6	^	[Bitwise XOR](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_xor)	x ^ y
5	|	[Bitwise OR](https://www.w3schools.com/js/tryit.asp?filename=tryjs_bitwise_or)	x | y


## Logical Operators

<html>
<body>
<!--StartFragment-->
4 | && | Logical AND | x && y
-- | -- | -- | --
3 | \|\| | Logical OR | x \|\| y
3 | ?? | Nullish Coalescing ES2020 | x ?? y

<!--EndFragment-->
</body>
</html>4	&&	[Logical AND](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison_and)	x && y
3	||	[Logical OR](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison_or)	x || y
3	??	[Nullish Coalescing](https://www.w3schools.com/js/tryit.asp?filename=tryjs_nullish) [ES2020](https://www.w3schools.com/js/js_2019.asp)	x ?? y


## Conditional (ternary) Operator


<html>
<body>
<!--StartFragment-->
2 | ? : | Condition | ? "yes" : "no"
-- | -- | -- | --


<!--EndFragment-->
</body>
</html>


2	? :	[Condition](https://www.w3schools.com/js/tryit.asp?filename=tryjs_comparison)	? "yes" : "no"

## Assignment Operators

Assignments are executed after other operations

<html>
<body>
<!--StartFragment-->
2 | = | Simple Assignment | x = y
-- | -- | -- | --
2 | : | Colon Assignment | x: 5
2 | += | Addition Assignment | x += y
2 | -= | Subtraction Assignment | x -= y
2 | *= | Multiplication Assignment | x *= y
2 | **= | Exponentiation Assignment | x **= y
2 | /= | Division Assignment | x /= y
2 | %= | Remainder Assignment | x %= y
2 | <<= | Left Shift Assignment | x <<= y
2 | >>= | Right Shift Assignment | x >>= y
2 | >>>= | Unsigned Right Shift | x >>>= y
2 | &= | Bitwise AND Assignment | x &= y
2 | \|= | Bitwise OR Assignment | x \|= y
2 | ^= | Bitwise XOR Assignment | x ^= y
2 | &&= | Logical AND Assignment | x &&= y
2 | \|\|= | Logical OR Assignment | x \|\|= y
2 | => | Arrow | x => y
2 | yield | Pause / Resume | yield x
2 | yield* | Delegate | yield* x
2 | ... | Spread | ... x
1 | , | Comma | x , y

<!--EndFragment-->
</body>
</html>2	=	[Simple Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_equal)	x = y
2	:	[Colon Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_colon)	x: 5
2	+=	[Addition Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_plusequal)	x += y
2	-=	[Subtraction Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_minequal)	x -= y
2	*=	[Multiplication Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_multequal)	x *= y
2	**=	[Exponentiation Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_exponential)	x **= y
2	/=	[Division Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_divequal)	x /= y
2	%=	[Remainder Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_modequal)	x %= y
2	<<=	[Left Shift Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_left_shift)	x <<= y
2	>>=	[Right Shift Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_right_shift)	x >>= y
2	>>>=	[Unsigned Right Shift](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_unsigned_right_shift)	x >>>= y
2	&=	[Bitwise AND Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_bitwise_and)	x &= y
2	|=	[Bitwise OR Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_bitwise_or)	x |= y
2	^=	[Bitwise XOR Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_bitwise_xor)	x ^= y
2	&&=	[Logical AND Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_logical_and)	x &&= y
2	||=	[Logical OR Assignment](https://www.w3schools.com/js/tryit.asp?filename=tryjs_assign_logical_or)	x ||= y
2	=>	[Arrow](https://www.w3schools.com/js/tryit.asp?filename=tryjs_arrow_function4)	x => y
2	yield	Pause / Resume	yield x
2	yield*	Delegate	yield* x
2	...	[Spread](https://www.w3schools.com/js/tryit.asp?filename=tryjs_oper_spread_arguments)	... x
1	,	Comma	x , y

