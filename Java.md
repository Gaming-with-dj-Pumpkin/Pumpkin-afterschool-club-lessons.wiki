# Java Tutorial

## Learn Java

Java is a popular programming language.

Java is used to develop mobile apps, web apps, desktop apps, games and much more.

## Examples in Each Chapter

Our "Try it Yourself" editor makes it easy to learn Java. You can edit Java code and view the result in your browser.

Example

`public class Main {`
  `public static void main(String[] args) {`
    `System.out.println("Hello World");`
  `}`
`}`

Click on the "Run example" button to see how it works.

We recommend reading this tutorial, in the sequence listed in the left menu.

Java is an object oriented language and some concepts may be new. Take breaks when needed, and go over the examples as many times as needed.

# Java Introduction

## What is Java?

Java is a popular programming language, created in 1995.

It is owned by Oracle, and more than 3 billion devices run Java.

It is used for:

* Mobile applications (specially Android apps)
* Desktop applications
* Web applications
* Web servers and application servers
* Games
* Database connection
* And much, much more!

## Why Use Java?

* Java works on different platforms (Windows, Mac, Linux, Raspberry Pi, etc.)
* It is one of the most popular programming language in the world
* It has a large demand in the current job market
* It is easy to learn and simple to use
* It is open-source and free
* It is secure, fast and powerful
* It has a huge community support (tens of millions of developers)
* Java is an object oriented language which gives a clear structure to programs and allows code to be reused, lowering development costs
* As Java is close to [C++](https://www.w3schools.com/cpp/default.asp) and [C#](https://www.w3schools.com/cs/default.asp), it makes it easy for programmers to switch to Java or vice versa

## Get Started

It is not necessary to have any prior programming experience.

[Get started >>](https://www.w3schools.com/java/java_getstarted.asp)

# Java Getting Started

## Java Install

Some PCs might have Java already installed.

To check if you have Java installed on a Windows PC, search in the start bar for Java or type the following in Command Prompt (cmd.exe):

_`C:\Users\Your Name>java -version`_

If Java is installed, you will see something like this (depending on version):

`java version "11.0.1" 2018-10-16 LTS`

`Java(TM) SE Runtime Environment 18.9 (build 11.0.1+13-LTS)`

`Java HotSpot(TM) 64-Bit Server VM 18.9 (build 11.0.1+13-LTS, mixed mode)`

# Getting started on Jdoodle

1. Open this link [Jdoodle.com](https://www.jdoodle.com/online-java-compiler/)


## Java Quickstart

In Java, every application begins with a class name, and that class must match the filename.

Let's create our first Java file, called Main.java, which can be done in any text editor (like Notepad).

The file should contain a "Hello World" message, which is written with the following code:

`Main.java`

`public class Main {`
  `public static void main(String[] args) {`
    `System.out.println("Hello World");`
  `}`
`}`

Don't worry if you don't understand the code above - we will discuss it in detail in later chapters. For now, focus on how to run the code above.

Save the code in Notepad as "Main.java". Open Command Prompt (cmd.exe), navigate to the directory where you saved your file, and type "javac Main.java":

_`C:\Users\Your Name>javac Main.java`_

This will compile your code. If there are no errors in the code, the command prompt will take you to the next line. Now, type "java Main" to run the file:

_`C:\Users\Your Name>java Main`_

The output should read:

_`Hello World`_

**Congratulations!** You have written and executed your first Java program.

# Java Syntax

## Java Syntax

In the previous chapter, we created a Java file called `Main.java`, and we used the following code to print `_"Hello World"_` to the screen:

**`Main.java`**

`public class Main {`
  `public static void main(String[] args) {`
    `System.out.println("Hello World");`
  `}`
`}`

Example explained

Every line of code that runs in Java must be inside a `class`. In our example, we named the class Main. A class should always start with an uppercase first letter.

**Note:** Java is case-sensitive: "MyClass" and "myclass" has different meaning.

The name of the java file **must match** the class name. When saving the file, save it using the class name and add ".java" to the end of the filename. To run the example above on your computer, make sure that Java is properly installed: Go to the [Get Started Chapter](https://www.w3schools.com/java/java_getstarted.asp) for how to install Java. The output should be:

`Hello World`

## The main Method

The main() method is required and you will see it in every Java program:

`public static void main(String[] args)`

Any code inside the `main()` method will be executed. Don't worry about the keywords before and after main. You will get to know them bit by bit while reading this tutorial.

For now, just remember that every Java program has a `class` name which must match the filename, and that every program must contain the `main() `method.

## System.out.println()

Inside the `main()` method, we can use the `println()` method to print a line of text to the screen:

`public static void main(String[] args) {`
  `System.out.println("Hello World");`
`}`

Note: The curly braces `{}` marks the beginning and the end of a block of code.

`System` is a built-in Java class that contains useful members, such as out, which is short for "output". The `println()` method, short for "print line", is used to print a value to the screen (or a file).

Don't worry too much about `System`, `out` and `println()`. Just know that you need them together to print stuff to the screen.

You should also note that each code statement must end with a semicolon (`;`).

# Java Output / Print

## Print Text

You learned from the previous chapter that you can use the `println()` method to output values or print text in Java:

Example

`System.out.println("Hello World!");`

You can add as many println() methods as you want. Note that it will add a new line for each method:

Example

`System.out.println("Hello World!");`
`System.out.println("I am learning Java.");`
`System.out.println("It is awesome!");`

## Double Quotes

When you are working with text, it must be wrapped inside double quotations marks "".

If you forget the double quotes, an error occurs:

Example

System.out.println("This sentence will work!");

System.out.println(This sentence will produce an error);

## The Print() Method

There is also a `print()` method, which is similar to `println()`.

The only difference is that it does not insert a new line at the end of the output:

Example

System.out.print("Hello World! ");

System.out.print("I will print on the same line.");

Note that we add an extra space (after "Hello World!" in the example above), for better readability.

In this tutorial, we will only use println() as it makes it easier to read the output of code.

# Java Output Numbers

## Print Numbers

You can also use the println() method to print numbers.

However, unlike text, we don't put numbers inside double quotes:

Example

System.out.println(3);

System.out.println(358);

System.out.println(50000);

You can also perform mathematical calculations inside the println() method:

Example

System.out.println(3 + 3);

Example

System.out.println(2 * 5);

# Java Comments

