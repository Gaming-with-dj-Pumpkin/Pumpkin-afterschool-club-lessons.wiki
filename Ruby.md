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

# Hashes and Symbols

Just like arrays, hashes allow you to store multiple values together. However, while arrays store values with a numerical index, hashes store information using key-value pairs. Each piece of information in the hash has a unique label, and you can use that label to access the value.

To create a hash, use `Hash.new`, or `myHash={}`. For example:

`myHash={`
    `"Key" => "value",`
    `"Key2" => "value2"`
`}`

This creates a hash with two values, each one indexed with a key. You can access a value like so:

`puts myHash["Key"] # puts value`

The other method of creating a hash is shown below:

`myHash=Hash.new()`
`myHash["Key"]="value"`
`myHash["Key2"]="value2"`

Instead of using a string as a key, you can also use a symbol, like this:

`myHash=Hash.new()`
`myHash[:Key]="value"`
`myHash[:Key2]="value2"`

You can access a value keyed to a symbol in the same way.

`puts myHash[:Key] # puts "value"`

When using `myHash={}` with symbols, symbols are used differently, like this

`myHash={`
    `Key: "value",`
    `Key2: "value2",`
`}`
`puts myHash[:Key] # puts "value"`


# Conditional Statements

Conditionals are used to add branching logic to your programs; they allow you to include complex behaviour that only occurs under specific conditions.

Here is the syntax of an `if` statement:

`if condition`
  `something to be done`
`end`

`condition` is an expression that can be checked for truth. If the expression evaluates to true, then the code within the block is executed.

Here are some examples of expressions that evaluate to `true`:

`3 < 4`
`true`
`"cat" == "cat"`

You can combine `if` with the keyword else. This lets you execute one block of code if the condition is true, and a different block if it is false.

`if condition`
  `something to be done`
`else`
`something to be done if the condition evaluates to false`
`end`

The `else` block will only be executed if the `if` block doesn't run, so they will never both be executed.

When you want more than two options, you can use `elsif`. This allows you to add more conditions to be checked.

Here is if/elsif/else statement syntax:

`if condition`
  `something to be done`
`elsif different condition`
  `something else to be done`
`else`
  `another different thing to be done`
`end`

Still only one of the code blocks will be run, because the statement only executes the code in the first applicable block; Once a condition has been satisfied, the whole statement ends.

Below is an actual example of an `if` statement with both an `elsif` and an `else`.

`booleanOne = true`
`randomCode = "Hi!"`
`if booleanOne`
  `puts "I will be printed!"`
`elsif randomCode.length>=1`
  `puts "Even though the above code is true, I won't be executed because the earlier if statement was true!"`
`else`
  `puts "I won't be printed because the if statement was executed!"`
`end`

# Unless, Until, and While

The `unless `statement is structured similarly to an `if `statement.

`unless condition`
  `#thing to be done if the condition is false`
`end`

It is basically the reverse of the `if` statement, because if statements will only be done if the condition is `true`, but the `unless` statement will only be done if the condition is `false`. The `else` keyword can also be used inside unless statements.

`while` statements repeat a block of code as long as a condition is `true`.

`while condition`
    `#something to do`
`end`

`until` statements are the opposite of `while` statements; they repeat until a condition becomes `true`. Here is their syntax:

`until condition`
    `#something to do`
`end`

# Methods

Methods are reuseable sections of code that perform specific tasks in our program. Using methods means that we can write simpler, more easily readable code.

In Ruby, methods look like this:

`def methodname`
    `# method code here`
`end`

The `def` keyword begins the header of the method. This will include the name of the method along with any parameters the method will take (If we want them to have any). The body of the method will contain the code that we want the method to carry out. The method ends with the `end` keyword.

Now that we have a defined method, in order for it to perform its task we must call it. To call a defined method, we simply type the method's name in our program. For example, typing `methodname `will call our method.

## Methods With Parameters

To extend the functionality of our methods, we can define them with parameters and provide them with arguments. Parameters are placeholder names we put between the method's parentheses when we define the method and arguments are pieces of code that we put in the method's parentheses when we call the method. Take this example:

`def clap_hands(number)`
    `puts "Clap " * number`
`end`

In this example, we pass `number` as a parameter. Then within our method, we puts the word "Clap " to the console as many times as `number`.

Just like methods that do not have parameters, we need to call the method for it to take effect. So in this example we would call our `clap_hands `method like so:

`clap_hands(3)`

This would `puts` the string "`Clap` " three times to the console. The value of `3` is the argument that we are providing the method.

### That all it for these lessons