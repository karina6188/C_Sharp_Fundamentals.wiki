**What is a Method?**  
A method is a block of codes that does some action. Each method has a unique name.  
A method has a name and we call the method's name to invoke the codes inside the method.  
Related methods should be in the same class. In program.cs file, methods should be created outside of Main method but inside the class.  

**Benefits of a Method**  
* Using methods minimizes duplicated codes because we can invoke methods again and again without needing to duplicate the codes.
* Using methods improves codes readability and usability. It help us write clean codes, and it improves maintainability because if you need to make changes to the code you only need to change one place.

**Example 1**  
Let's use the below method as an example to help you understand what is a method.  

        SayHi(); // Invoke the method

        /// <summary>
        /// This method does not require any parameter and returns nothing.
        /// This method prints out greeting messages to the console window.
        /// </summary>
        static void SayHi() // Method
        {
            Console.Write($"Hello!");
            Console.WriteLine($"It's very nice to meet you.");
        }

The above example is a simple method that takes no parameter inside the () and returns nothing.  
* static - static methods can only be accessed by a class not by an object instance. We will talk about this more later.  
* void - this means that the method does not return anything. We will take a look at another example below that shows a method that returns something.  
* () - this tells the compiler to execute the method.  
* (string name) - this is a parameter that the method requires to run the code. The parameter needs to be specified a data type and it is not optional. The method will run only the correct parameter is passed inside the ().  
* summary comments - add summary comments on top of the method to describe the functionality of the method. You can put three slashes /// before the method and it will automatically generates the summary comments tags.

**Example 2**  
This method demonstrates how a method takes in parameters and returns a result.

        AddNumbers(3, 5); // Invoke the method

        /// <summary>
        /// This method takes in two parameters of integer data type.
        /// The method adds the two numbers together and returns the result.
        /// <param name="num1">The first number you want to add</param>
        /// <param name="num2">The second number you want to add</param>
        /// <returns>The sum of the two numbers with an int data type</returns>
        /// </summary>
        static int AddNumbers(int number1, int number2) // Method
        {
            int sum = number1 + number2;
            Console.WriteLine($"The sum of {number1} and {number2} is {sum}.");
            returns sum;
        }
* This method takes in two parameters; therefore, when the method is invoked, the two numbers are required to be given inside the () of the method. The method cannot be run if any of the parameters is missing.
* The method returns the sum of the two numbers, so before the method name "AddNumbers" there is a word "int" to specify that an integer will be returned my this method.