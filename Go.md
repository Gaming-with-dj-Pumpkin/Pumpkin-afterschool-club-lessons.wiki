# Go Tutorial

Go is a popular programming language.

Go is used to create computer programs.

Examples in Each Chapter
Our "Try it Yourself" editor makes it easy to learn Go. You can edit Go code and view the result in your browser.

Example
package main
import ("fmt")

func main() {
  fmt.Println("Hello World!")
}





# Go Introduction

What is Go?
Go is a cross-platform, open source programming language
Go can be used to create high-performance applications
Go is a fast, statically typed, compiled language that feels like a dynamically typed, interpreted language
Go was developed at Google by Robert Griesemer, Rob Pike, and Ken Thompson in 2007
Go's syntax is similar to C++

What is Go Used For?

Web development (server-side)
Developing network-based programs
Developing cross-platform enterprise applications
Cloud-native development

Why Use Go?

* Go is fun and easy to learn
* Go has fast run time and compilation time
* Go supports concurrency
* Go has memory management
* Go works on different platforms (Windows, Mac, Linux, Raspberry Pi, etc.)

Go Compared to Python and C++

<html>
<body>
<!--StartFragment-->
Go | Python | C++
-- | -- | --
Statically typed | Dynamically typed | Statically typed
Fast run time | Slow run time | Fast run time
Compiled | Interpreted | Compiled
Fast compile time | Interpreted | Slow compile time
Supports concurrency through goroutines and channel | No built-in concurrency mechanism | Supports concurrency through threads
Has automatic garbage collection | Has automatic garbage collection | Does not have automatic garbage collection
Does not support classes and objects | Has classes and objects | Has classes and objects
Does not support inheritance | Supports inheritance | Supports inheritance

<!--EndFragment-->
</body>
</html>Go	[Python](https://www.w3schools.com/python/default.asp)	[C++](https://www.w3schools.com/cpp/default.asp)
Statically typed	Dynamically typed	Statically typed
Fast run time	Slow run time	Fast run time
Compiled	Interpreted	Compiled
Fast compile time	Interpreted	Slow compile time
Supports concurrency through goroutines and channel	No built-in concurrency mechanism	Supports concurrency through threads
Has automatic garbage collection	Has automatic garbage collection	Does not have automatic garbage collection
Does not support classes and objects	Has classes and objects	Has classes and objects
Does not support inheritance	Supports inheritance	Supports inheritance

Notes:

Compilation time refers to translating the code into an executable program
Concurrency is performing multiple things out-of-order, or at the same time, without affecting the final outcome
Statically typed means that the variable types are known at compile time


Get Started

This tutorial will teach you the basics of Go.

It is not necessary to have any prior programming experience.


# Go Getting Started

Go Get Started
To start using Go, you need two things:

A text editor, like VS Code, to write Go code
A compiler, like GCC, to translate the Go code into a language that the computer will understand
There are many text editors and compilers to choose from. In this tutorial, we will use an IDE (see below).

Go Install
You can find the relevant installation files at https://golang.org/dl/.

Follow the instructions related to your operating system. To check if Go was installed successfully, you can run the following command in a terminal window:

go version
Which should show the version of your Go installation.

Go Install IDE
An IDE (Integrated Development Environment) is used to edit AND compile the code.

Popular IDE's include Visual Studio Code (VS Code), Vim, Eclipse, and Notepad. These are all free, and they can be used to both edit and debug Go code.

Note: Web-based IDE's can work as well, but functionality is limited.

We will use VS Code in our tutorial, which we believe is a good place to start.

You can find the latest version of VS Code at https://code.visualstudio.com/.

Go Quickstart
Let's create our first Go program.

Launch the VS Code editor
Open the extension manager or alternatively, press Ctrl + Shift + x
In the search box, type "go" and hit enter
Find the Go extension by the GO team at Google and install the extension
After the installation is complete, open the command palette by pressing Ctrl + Shift + p
Run the Go: Install/Update Tools command
Select all the provided tools and click OK
VS Code is now configured to use Go.

Open up a terminal window and type:

go mod init example.com/hello
Do not worry if you do not understand why we type the above command. Just think of it as something that you always do, and that you will learn more about in a later chapter.

Create a new file (File > New File). Copy and paste the following code and save the file as helloworld.go (File > Save As):

helloworld.go
package main
import ("fmt")

func main() {
  fmt.Println("Hello World!")
}
Now, run the code: Open a terminal in VS Code and type:

go run .\helloworld.go
Hello World!
Congratulations! You have now written and executed your first Go program.

If you want to save the program as an executable, type and run:

`go build .\helloworld.go`

Learning Go At W3Schools
When learning Go at W3Schools.com, you can use our "Try it Yourself" tool. It shows both the code and the result. This will make it easier for you to understand every part as we move forward:

helloworld.go

Code:

package main
import ("fmt")

func main() {
 fmt.Println("Hello World!")
}
Result:

Hello World!

Go Syntax
Go Syntax
A Go file consists of the following parts:

Package declaration
Import packages
Functions
Statements and expressions
Look at the following code, to understand it better:

Example
package main
import ("fmt")

func main() {
  fmt.Println("Hello World!")
}
Example explained
Line 1: In Go, every program is part of a package. We define this using the package keyword. In this example, the program belongs to the main package.

Line 2: import ("fmt") lets us import files included in the fmt package.

Line 3: A blank line. Go ignores white space. Having white spaces in code makes it more readable.

Line 4: func main() {} is a function. Any code inside its curly brackets {} will be executed.

Line 5: fmt.Println() is a function made available from the fmt package. It is used to output/print text. In our example it will output "Hello World!".

Note: In Go, any executable code belongs to the main package.

Go Statements
fmt.Println("Hello World!") is a statement.

In Go, statements are separated by ending a line (hitting the Enter key) or by a semicolon ";".

Hitting the Enter key adds ";" to the end of the line implicitly (does not show up in the source code).

The left curly bracket { cannot come at the start of a line.

Run the following code and see what happens:

Example
package main
import ("fmt")

func main()
{
  fmt.Println("Hello World!")
}
Go Compact Code
You can write more compact code, like shown below (this is not recommended because it makes the code more difficult to read):

Example

`package main; import ("fmt"); func main() { fmt.Println("Hello World!");}`

# Go Comments

Go Comments
A comment is a text that is ignored upon execution.

Comments can be used to explain the code, and to make it more readable.

Comments can also be used to prevent code execution when testing an alternative code.

Go supports single-line or multi-line comments.

Go Single-line Comments
Single-line comments start with two forward slashes (//).

Any text between // and the end of the line is ignored by the compiler (will not be executed).

Example
// This is a comment
package main
import ("fmt")

func main() {
  // This is a comment
  fmt.Println("Hello World!")
}
The following example uses a single-line comment at the end of a code line:

Example
package main
import ("fmt")

func main() {
  fmt.Println("Hello World!") // This is a comment
}
Go Multi-line Comments
Multi-line comments start with /* and ends with */.

Any text between /* and */ will be ignored by the compiler:

Example
package main
import ("fmt")

func main() {
  /* The code below will print Hello World
  to the screen, and it is amazing */
  fmt.Println("Hello World!")
}
Tip: It is up to you which you want to use. Normally, we use // for short comments, and /* */ for longer comments.

Comment to Prevent Code Execution
You can also use comments to prevent the code from being executed.

The commented code can be saved for later reference and troubleshooting.

Example
package main
import ("fmt")

func main() {
  fmt.Println("Hello World!")
  // fmt.Println("This line does not execute")
}


# Go Variables

Variables are containers for storing data values.

## Go Variable Types

In Go, there are different types of variables, for example:

* int- stores integers (whole numbers), such as 123 or -123
* float32- stores floating point numbers, with decimals, such as 19.99 or -19.99
* string - stores text, such as "Hello World". String values are surrounded by double quotes
* bool- stores values with two states: true or false

More about different variable types, will be explained in the [Go Data Types](https://www.w3schools.com/go/go_data_types.php) chapter.

Declaring (Creating) Variables
In Go, there are two ways to declare a variable:

1. With the var keyword:
Use the var keyword, followed by variable name and type:

Syntax
var variablename type = value
Note: You always have to specify either type or value (or both).

2. With the := sign:
Use the := sign, followed by the variable value:

Syntax
variablename := value
Note: In this case, the type of the variable is inferred from the value (means that the compiler decides the type of the variable, based on the value).

Note: It is not possible to declare a variable using :=, without assigning a value to it.

Variable Declaration With Initial Value
If the value of a variable is known from the start, you can declare the variable and assign a value to it on one line:

Example

package main
import ("fmt")

func main() {
  var student1 string = "John" //type is string
  var student2 = "Jane" //type is inferred
  x := 2 //type is inferred

  fmt.Println(student1)
  fmt.Println(student2)
  fmt.Println(x)
}
Note: The variable types of student2 and x is inferred from their values.

Variable Declaration Without Initial Value
In Go, all variables are initialized. So, if you declare a variable without an initial value, its value will be set to the default value of its type:

Example
package main
import ("fmt")

func main() {
  var a string
  var b int
  var c bool

  fmt.Println(a)
  fmt.Println(b)
  fmt.Println(c)
}
Example explained
In this example there are 3 variables:

a
b
c
These variables are declared but they have not been assigned initial values.

By running the code, we can see that they already have the default values of their respective types:

a is ""
b is 0
c is false
Value Assignment After Declaration
It is possible to assign a value to a variable after it is declared. This is helpful for cases the value is not initially known.

Example
package main
import ("fmt")

func main() {
  var student1 string
  student1 = "John"
  fmt.Println(student1)
}

Note: It is not possible to declare a variable using ":=" without assigning a value to it.

Difference Between var and :=
There are some small differences between the var var :=:

<html>
<body>
<!--StartFragment--><br class="Apple-interchange-newline">
var | :=
-- | --
Can be used inside and outside of functions | Can only be used inside functions
Variable declaration and value assignment can be done separately | Variable declaration and value assignment cannot be done separately (must be done in the same line)

<!--EndFragment-->
</body>
</html>

Example
This example shows declaring variables outside of a function, with the var keyword:

package main
import ("fmt")

var a int
var b int = 2
var c = 3

func main() {
  a = 1
  fmt.Println(a)
  fmt.Println(b)
  fmt.Println(c)
}
Example
Since := is used outside of a function, running the program results in an error.

package main
import ("fmt")

a := 1

func main() {
  fmt.Println(a)
}
Result:

`./prog.go:5:1: syntax error: non-declaration statement outside function body`



# Go Multiple Variable Declaration

Go Multiple Variable Declaration
In Go, it is possible to declare multiple variables in the same line.

Example
This example shows how to declare multiple variables in the same line:

package main
import ("fmt")

func main() {
  var a, b, c, d int = 1, 3, 5, 7

  fmt.Println(a)
  fmt.Println(b)
  fmt.Println(c)
  fmt.Println(d)
}
Note: If you use the type keyword, it is only possible to declare one type of variable per line.

If the type keyword is not specified, you can declare different types of variables in the same line:

Example
package main
import ("fmt")

func main() {
  var a, b = 6, "Hello"
  c, d := 7, "World!"

  fmt.Println(a)
  fmt.Println(b)
  fmt.Println(c)
  fmt.Println(d)
}
Go Variable Declaration in a Block
Multiple variable declarations can also be grouped together into a block for greater readability:

Example
package main
import ("fmt")

func main() {
   var (
     a int
     b int = 1
     c string = "hello"
   )

  fmt.Println(a)
  fmt.Println(b)
  fmt.Println(c)
}


# Go Variable Naming Rules

Go Variable Naming Rules
A variable can have a short name (like x and y) or a more descriptive name (age, price, carname, etc.).

Go variable naming rules:

* A variable name must start with a letter or an underscore character (_)
* A variable name cannot start with a digit
* A variable name can only contain alpha-numeric characters and underscores (a-z, A-Z, 0-9, and _ )
* Variable names are case-sensitive (age, Age and AGE are three different variables)
* There is no limit on the length of the variable name
* A variable name cannot contain spaces
* The variable name cannot be any Go keywords

### Multi-Word Variable Names

Variable names with more than one word can be difficult to read.

There are several techniques you can use to make them more readable:

### Camel Case

Each word, except the first, starts with a capital letter:

myVariableName = "John"
Pascal Case
Each word starts with a capital letter:

MyVariableName = "John"
Snake Case
Each word is separated by an underscore character:

my_variable_name = "John"


# Go Constants

Go Constants

If a variable should have a fixed value that cannot be changed, you can use the const keyword.

The const keyword declares the variable as "constant", which means that it is unchangeable and read-only.

Syntax

`const CONSTNAME type = value`

Note: The value of a constant must be assigned when you declare it.



### Declaring a Constant

Here is an example of declaring a constant in Go:

Example

package main
import ("fmt")

const PI = 3.14

func main() {
  fmt.Println(PI)
}


### Constant Rules

* Constant names follow the same naming rules as [variables](https://www.w3schools.com/go/go_variable_naming_rules.php)
* Constant names are usually written in uppercase letters (for easy identification and differentiation from variables)
* Constants can be declared both inside and outside of a function

### Constant Types

There are two types of constants:

Typed constants
Untyped constants

### Typed Constants

Typed constants are declared with a defined type:

Example
package main
import ("fmt")

const A int = 1

func main() {
  fmt.Println(A)
}

### Untyped Constants

Untyped constants are declared without a type:

Example

package main
import ("fmt")

const A = 1

func main() {
  fmt.Println(A)
}

Note: In this case, the type of the constant is inferred from the value (means the compiler decides the type of the constant, based on the value).

### Constants: Unchangeable and Read-only

When a constant is declared, it is not possible to change the value later:

Example

package main
import ("fmt")

func main() {
  const A = 1
  A = 2
  fmt.Println(A)
}
Result:

`./prog.go:8:7: cannot assign to A`

Multiple Constants Declaration
Multiple constants can be grouped together into a block for readability:

Example
package main
import ("fmt")

const (
  A int = 1
  B = 3.14
  C = "Hi!"
)

func main() {
  fmt.Println(A)
  fmt.Println(B)
  fmt.Println(C)
}

# Go Output Functions


Go has three functions to output text:

* Print()
* Println()
* Printf()

# The Print() Function

The `Print()` function prints its arguments with their default format.


Example

Print the values of i and j:

package main
import ("fmt")

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i)
  fmt.Print(j)
}




Result:

`HelloWorld`


Example


If we want to print the arguments in new lines, we need to use \n.

package main
import ("fmt")

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i, "\n")
  fmt.Print(j, "\n")
}




Result:

`Hello`
`World`








Tip: \n creates new lines.

Example
It is also possible to only use one Print() for printing multiple variables.

package main
import ("fmt")

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i, "\n",j)
}
Result:

Hello
World
Example
If we want to add a space between string arguments, we need to use " ":

package main
import ("fmt")

func main() {
  var i,j string = "Hello","World"

  fmt.Print(i, " ", j)
}
Result:

`Hello World`

Example

Print() inserts a space between the arguments if neither are strings:

package main
import ("fmt")

func main() {
  var i,j = 10,20

  fmt.Print(i,j)
}
Result:

`10 20`









### The Println() Function


The Println() function is similar to Print() with the difference that a whitespace is added between the arguments, and a newline is added at the end:

Example

package main
import ("fmt")

func main() {
  var i,j string = "Hello","World"

  fmt.Println(i,j)
}

Result:

`Hello World`

### The Printf() Function


The Printf() function first formats its argument based on the given formatting verb and then prints them.

Here we will use two formatting verbs:

%v is used to print the value of the arguments
%T is used to print the type of the arguments
Example
package main
import ("fmt")

func main() {
  var i string = "Hello"
  var j int = 15

  fmt.Printf("i has value: %v and type: %T\n", i, i)
  fmt.Printf("j has value: %v and type: %T", j, j)
}
Result:

`i has value: Hello and type: string`
`j has value: 15 and type: int`

Tip: Look at all the formatting verbs in the [Go Formatting Verbs](https://www.w3schools.com/go/go_formatting_verbs.php) chapter.

# Go Formatting Verbs

### Formatting Verbs for Printf()

Go offers several formatting verbs that can be used with the Printf() function.


### General Formatting Verbs

The following verbs can be used with all data types:


<html>
<body>
<!--StartFragment-->
Verb | Description
-- | --
%v | Prints the value in the default format
%#v | Prints the value in Go-syntax format
%T | Prints the type of the value
%% | Prints the % sign

<!--EndFragment-->
</body>
</html>

Example

package main
import ("fmt")

func main() {
  var i = 15.5
  var txt = "Hello World!"

  fmt.Printf("%v\n", i)
  fmt.Printf("%#v\n", i)
  fmt.Printf("%v%%\n", i)
  fmt.Printf("%T\n", i)

  fmt.Printf("%v\n", txt)
  fmt.Printf("%#v\n", txt)
  fmt.Printf("%T\n", txt)
}

Result:

`15.5`
`15.5`
`15.5%`
`float64`
`Hello World!`
`"Hello World!"`
`string`


### Integer Formatting Verbs

The following verbs can be used with the integer data type:


<html>
<body>
<!--StartFragment-->
Verb | Description
-- | --
%b | Base 2
%d | Base 10
%+d | Base 10 and always show sign
%o | Base 8
%O | Base 8, with leading 0o
%x | Base 16, lowercase
%X | Base 16, uppercase
%#x | Base 16, with leading 0x
%4d | Pad with spaces (width 4, right justified)
%-4d | Pad with spaces (width 4, left justified)
%04d | Pad with zeroes (width 4

<!--EndFragment-->
</body>
</html>


Example
package main
import ("fmt")

func main() {
  var i = 15
 
  fmt.Printf("%b\n", i)
  fmt.Printf("%d\n", i)
  fmt.Printf("%+d\n", i)
  fmt.Printf("%o\n", i)
  fmt.Printf("%O\n", i)
  fmt.Printf("%x\n", i)
  fmt.Printf("%X\n", i)
  fmt.Printf("%#x\n", i)
  fmt.Printf("%4d\n", i)
  fmt.Printf("%-4d\n", i)
  fmt.Printf("%04d\n", i)
}

Result:

`1111`
`15`
`+15`
`17`
`0o17`
`f`
`F`
`0xf`
  `15`
`15`
`0015`






