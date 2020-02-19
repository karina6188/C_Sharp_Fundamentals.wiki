for iteration statement means to execute a block of codes for a certain amount of times. We set the starting point, how many times you want to execute the codes, and the variation of each time.

Look at this example:  

      for (int i = 0; i < 10; i++)
      {
         Console.WriteLine(i);
      }
This means i is set to 0 at the beginning. This i can be anything, you can name it x or y or anything you like. Then as long as i is less than 10, the variation is ++ which means the increment is 1 each time.  

So when this for iteration statement is run, the i starts at 0, then each time it is increased by 1, until it is 9.  

If we look more into each iteration:  
Iteration | Condition | Variation  
&nbsp;&nbsp; i = 0  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  0 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 1  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  1 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 2  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  2 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 3  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  3 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 4  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  4 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 5  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  5 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 6  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  6 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 7  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  7 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 8  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  8 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++  
&nbsp;&nbsp; i = 9  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  9 < 10  &nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i++   
&nbsp; i = 10  &nbsp;&nbsp;|&nbsp;&nbsp; 10 ≮  10  &nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;  i  

Since 10 is not less than 10, this iteration is not executed. Therefore, the above for iteration statement should only print out number 0 to 9 to the console window.

for iteration can also be written in this way:

      foreach (int number in numbers)
      {
         Console.WriteLine(number);
      }

This is used for an array or a collection. We will talk about these later. But for the purpose of this example, let me explain a little bit about arrays.

You can think of an array as a bigger container. It has the same concept of a variable - to store a value. Arrays can store 0 to many values in it. In C#, each array also has a type, and only the same type of values can be stored in the array.

For example:  
An integer array can only store integer values: `int[] numbers = new int[] {1, 2, 3, 4, 5}`  
A string array can only store strings: `string[] letters = new string[]  {"A", "B", "C"}`

Back to the above foreach statement:

      int[] numbers = new int[] {1, 2, 3, 4, 5}
      foreach (int number in numbers)
      {
         Console.WriteLine(number);
      }

This means for each number in array named "numbers", run Console.WriteLine(number).  
In this case, since there are 5 numbers in the array, the code will be run 5 times. In the console window you should see number 1 to 5.  

The number in the foreach is just a place holder, you can name it anything you like.  
For example: `foreach (int count in numbers)` or `foreach (int numeric in numbers)`. Just keep in mind that whatever you name it, it should follow proper naming convention and the name should be easy to understand by others.