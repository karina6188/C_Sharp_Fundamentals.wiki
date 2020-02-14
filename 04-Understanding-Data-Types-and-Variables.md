C# is a **type-safe** programming language. That means each type of data can only accesses the memory locations that it is authorized to access, and only in well-defined, allowable ways. Type safety means that the compiler will validate types while compiling, and throw an error if you try to assign the wrong type to a variable.  

The benefit of writing type-safe codes is to prevent or discourage type errors, which us caused by a discrepancy between differing data types for the program's constants, variables, and methods.  

## **Data Type**  
Therefore, in C#, everything needs to be specified a **data type**, such as a string or an int.  
Here are some most popular data types in C#:  
* string - stores a sequence of characters, surrounded by double quotes.  
Ex. string _sentence_ = "This is a string.";
* char - stores a **single** character/letter, surrounded by single quotes.  
Ex. char _letter_ = 'A';
* int - stores **whole** numbers from -2,147,483,648 to 2,147,483,647.  
 Ex. int _number_ = 7;
* double - stores fractional numbers. This allows you to store 15 decimal digits.  
 Ex. double _fractionalNumber_ = 3.14159265358;  
* bool - a boolean data type is declared with the bool keyword and can only take the values true or false.  
Ex. bool _testPassed_ = true;

***

## **Naming Convention**  
In the industry, there are some naming conventions people follow to name each object in C#.  
* Variables - camelCase  
Ex. string **firstName** = "Alex";
* Methods - PascalCase

      static void SayHi()
      {
          Console.WriteLine("Hello!");
      }
* Method arguments - camelCase

      static void SayHi(string userName)
      {
          Console.WriteLine("Hello! " + userName);
      }

***
## **C# Operators**  
There are many C# operators that are already built-in to support us when we write codes. Here are some of the most common ones you see in C#:  

* **Arithmetic Operators**  
These operators perform arithmetic operations with operands of numeric types.  
++ (increment), -- (decrement), + (plus), - (minus), * (multiplication), / (division), % (remainder), + (addition), and - (subtraction).  

* **Boolean Logical Operators**  
The following operators perform logical operations with bool operands.  
! (logical negation), & (logical AND), | (logical OR), and ^ (logical exclusive OR).
The & and | operators evaluates both operands.  

* **Conditional Logical Operators**  
These operators evaluate the right-hand operand only if it's necessary.  
&& (conditional logical AND) and || (conditional logical OR) operators.

* **Ternary Conditional Operators**  
This is covered in 03 The if Decision Statement wiki.

* **Equality Operators**  
The == (equality) and != (inequality) operators check if their operands are equal or not.

* **Comparison Operators**  
The < (less than), > (greater than), <= (less than or equal), and >= (greater than or equal) comparison operators.  

***

## **Concatenation**  
Concatenation is the process of appending one string to the end of another string. There are several ways you can do this. The most straight-forward way is to use the **+ operator**. (Note: the + operator here is to concatenate strings together. This is different from the arithmetic + operator)  

For example:  

      string firstName = "Lucy";
      string lastName = "Smith";
      Console.WriteLine("Hello " + firstName + " " + lastName + "!");

However, if you have multiple variables and strings that you want to concatenate together, this may not be the most efficient way.

**String Interpolation**  
String interpolation use a special character $ to concatenate strings together. Use the above example to demonstrate, here is what it looks like when you use string interpolation to concatenate strings:

      string firstName = "Lucy";
      string lastName = "Smith";
      Console.WriteLine($"Hello {firstName} {lastName}!");

It adds a $ sign before the double quotation marks of the string, and use { } to quote the variables. This is a more efficient and easier way to read when you have numerous strings to concatenate together.

***

**Resources**  
https://stackoverflow.com/questions/260626/what-is-type-safe  
https://en.wikipedia.org/wiki/Type_safety  
https://www.tutorialsteacher.com/csharp/csharp-data-types  
https://www.w3schools.com/cs/cs_data_types.asp  
https://github.com/ktaranov/naming-convention/blob/master/C%23%20Coding%20Standards%20and%20Naming%20Conventions.md  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators#equality-operator-  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/comparison-operators#less-than-operator-  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/comparison-operators#less-than-operator-  