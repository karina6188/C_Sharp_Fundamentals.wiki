An if statement identifies which statement to run based on the value of a Boolean expression.  
Usually, the **if conditional statements** include these key words:  
* **if** - this is to specify if the condition is true, execute this block of code.
* **else** - this is when the if condition is false, execute this block of code instead.
* **else if** - this is to specify a new condition to test. When more than one conditions needed to be evaluated, this else if statement can come after the first if statement. If the first condition is false, you can come to this else if condition to test if the condition is true. If yes, execute this block of code.
* **switch** - switch statements are used when multiple alternative conditions are possible, and only one of the condition will be true.

**Example - if statement**  
if condition_A is true, block of codes-A will be ran. If condition_A is not true, it goes to the next else if to check if condition_B is true.  
If yes, run block of codes-B. If not, then go to the else statement, which is also the last condition of this if statements. Run block of codes-C if non of condition_A or B is true. 
 
      if (condition_A)
      {
          Run block of codes-A;
      }
      else if (condition_B)
      {
          Run block of codes-B;
      }
      else
      {
          Run block of codes-Z;
      }

**Example - switch statement**  
switch is a selection statement that chooses a single switch section to execute from a list of possible results.  
The switch statement takes a parameter, which will be the condition to be evaluated.  
If variable option is _A_, then case _A_ matches with the condition; therefore, the sentence "Selection A is chosen" is printed to the console.  
Then it will break out from the switch statement since only one switch section is to be executed.
If variable option is neither case A or B, then the default will be executed.

      string option = A;
      switch (option)
      {
          case A:
              Console.WriteLine("Selection A is chosen");
              break;
          case B:
              Console.WriteLine("Selection B is chosen");
              break;
          default:
              Console.WriteLine("A default selection is made");
              break;
      }
***
**Ternary Conditional Operators**  
The if statement can sometimes be shortened if only on condition is to be evaluated. We can use **?: ternary conditional operator** to write fewer codes.  
Ternary conditional operator is to evaluate a boolean expression and returns the result of one of the expressions.  
The **?** here means if the condition is **true or false**.  
**:** means **result expression A or B**.

Here is an example. Both block of codes have the same function, but they are each written with a if statement and a ternary conditional operator.

if statement:

      int age = 20;
      if (age >= 16)
      {
         Console.WriteLine("You are old enough to drive.");
      }
      else
      {
         Console.WriteLine("You cannot drive at this age.");
      }

Ternary conditional operator:

      int age = 20;
      string drive = (age >= 16) ? "You are old enough to drive." : "You cannot drive at this age.";
      Console.WriteLine(drive);

In this case, the message is saved to another variable called drive. If age is greater or equal to 16, then the first expression is executed, which is "You are old enough to drive". If age condition is false that means the age is less than 16, then the second expression after : is executed.
Use ternary conditional operator allows you to write fewer lines of codes.

***

**Resources**  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/if-else  
https://www.w3schools.com/cs/cs_conditions.asp  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator  
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/switch