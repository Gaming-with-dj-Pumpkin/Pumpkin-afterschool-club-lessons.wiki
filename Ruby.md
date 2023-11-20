# Hello World

One of the most basic tasks in any programming language is to display information to the user. To print something to the console so the user can see it, use puts.

`puts "I will be printed to the console!"`

Everything between the quotation marks will be printed to the console.

You can use either single (') or double (") quotation marks with puts, as long as you are consistent.

Instead of writing puts, you can use the shorter form, p.

`p 'Hello world'`

You can also use print to display information. The difference between puts and print is that when you use the puts keyword, Ruby adds a newline(' \n ') at the end. Ruby does not do this with print.

`puts 'Hello World !!!'`
`Hello World !!!`
`=> nil`

 `print 'Hello World !!!'`
 `Hello World !!!=> nil`


# Comments

As you start to write more complicated programs, it will become necessary to start using comments. Comments allows you to add explanations to your code, so that other developers (and you) can always understand what a particular piece of code is for. It's good practice to comment your code extensively.

There are two types of comments, multi-line comments, and single-line comments. Single-line are started with # and multi-line comments are started with =begin and ended with =end.

`=begin`
`I'm a comment!`
`=end`

Single-line comments can be started after another thing in the same line.

`puts "Hi!" #I'm a comment, but Hi! will still be printed to the console.`



# Variables and Types
A variable is a named piece of data. You can use a variable to store a value within your program, and refer to it later by the variable name.

Variables are defined using =:

`myFirstVariable = "I made a variable!"`

Once you have assigned a value to a variable, you can then refer back to it:

`puts myFirstVariable`

There are three main types of variable:

* Strings (a collection of symbols inside speech marks)
* Booleans (true or false)
* Numbers (numeric values)

aString = "I'm a string!" aBoolean = true aNumber = 42


# Math

You can use Ruby to perform mathematical calculations. The four standard operators are probably familiar to you:

* + for addition
* - for subtraction
* * for multiplication
* / for division
Two other less-familiar but important operators are `**` and %.

** is used for exponents; 5**2 is 5 to the power of 2, which is 25.

% is a little weird. In Ruby, it isn't percent, it is modulo. Modulo is like division, but it gives you just the remainder of a division problem.

`moduloAnswer=5%2 #moduloAnswer=1`
`exponentAnswer=2**3 #exponentAnswer=8`


Strings
A string is a collection of characters/symbols inside quotation marks. Strings are interpreted by the computer as raw text.

You can use single quotes or double quotes for strings - either one is acceptable.

myFirstString = 'I am a string!' #single quotes
mySecondString = "Me too!" #double quotes
There are many built-in methods in Ruby for manipulating strings.

.length will give you the number of characters in a string.

`"Hi!".length #is 3`
.reverse will flip the string around.

`"Hi!".reverse #is !iH`
.upcase will make a string all caps.

"`Hi!".upcase #is HI!`
and .downcase will make a string all lowercase.

`"Hi!".downcase #is hi!`
You can also use many methods at once. They are solved from left to right.

`"Hi!".downcase.reverse #is !ih`
If you want to check if one string contains another string, you can use .include?.

`"Happy Birthday!".include?("Happy")`

The above code evaluates to true.

### Printing variables and strings

Printing variables and strings

You've learned how to use and print variables and strings. But what if you wanted to print a phrase using variables and strings together?

In Ruby you can call a variable inside the string what you want to print.

To call the variable you neet to use #{variable}. For example:

`number = 8`
`puts "I have #{number} oranges." # I have 8 oranges`

You can even make math operations between variables inside it.

`first_number = 5`
`second_number = 6`

puts "Multiplying #{first_number} by #{second_number} the result is #{first_number * second_number}"

### Arrays

Arrays allow you to group multiple values together in a list. Each value in an array is referred to as an "element".

The code below demonstrates how to create arrays:

`myArray = []  # an empty array`
`myOtherArray = [1, 2, 3]  # an array with three elements`
`Elements are numbered starting at zero and can be accessed by their number. myOtherArray[1] is how you would access the second element in an array.`

In order to add to or change elements in an array, you can refer to an element by number.

`myOtherArray[3] = 4`

