When learning how to write C#, it's not just learning how to write the language's syntax. You also need to learn the related pre-built functionality that is available for you to use. That's why .NET Framework is created. It has class libraries that the software developers can use to build their apps. The libraries take care of numerous things such as math calculations, dates functionality, so the software developers do not need to worry about them and can focus only on what they are building.

## **What is .NET?**  
.NET is a developer platform made up of tools, programming languages, and libraries for building many different types of applications. There are various implementations of .NET. Each implementation allows .NET code to execute in different places—Linux, macOS, Windows, iOS, Android, and many more.

* **.NET Framework** is the original implementation of .NET. It supports running websites, services, desktop apps, and more on Windows.

* **.NET Core** is a cross-platform implementation for running websites, services, and console apps on Windows, Linux, and macOS. .NET Core is open source on GitHub.

* **Xamarin/Mono** is a .NET implementation for running apps on all the major mobile operating systems, including iOS and Android.

***

## **Architecture of .NET Framework**  
The two major components of .NET Framework are the **Common Language Runtime** and the **.NET Framework Class Library**.

* The **Common Language Runtime** (CLR) is the execution engine that _handles running application_s. It provides services like thread management, garbage collection, type-safety, exception handling, and more.  
* The **Class Library** provides a set of APIs and types for _common functionality_. It provides types for strings, dates, numbers, etc. The Class Library includes APIs for reading and writing files, connecting to databases, drawing, and more.

***

## **Some Basic C# Terminology**
* Code Block - A series of statements surrounded by curly braces form a block of code. Usually these codes are related to each other. Each code block is viewed as a scope, and a local variable inside this block is only available to the codes that are inside the block.
* { } Curly Brackets - A statement block is enclosed in { } brackets and can contain nested blocks.
* Library - A class library defines types and methods that are called by an application. These are pre-built functionality that a software developer can use directly in their applications by simply calling the methods.
* Argument - In C#, arguments can be passed to parameters either by value or by reference. The arguments are passing to the method by putting the arguments inside the () of a method. This tells the method to execute with the arguments.
* ; Semi-Colon - this completes a thought in C#. The white spaces in C# does not matter.

***

## **Member Access Operators**
* . Dot - to access a member of a namespace or a type or a class 
* ( ) Parentheses - this is to invoke/execute a method
* [  ] Square Brackets - to access an array element or a type indexer

***

**Resource**  
https://dotnet.microsoft.com/learn/dotnet/what-is-dotnet-framework
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators
https://docs.microsoft.com/en-us/dotnet/core/tutorials/library-with-visual-studio?tabs=csharp
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/passing-parameters