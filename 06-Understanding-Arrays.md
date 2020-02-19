**Array** is one of the variables that can store more than 1 value in it. In C#, an array has a data type too. The array can only store values that are the same type as itself. For example, an integer array can only store integers and a string array can only store strings in it.  

For example:  
An integer array can only store integer values:  
      
      int[] numbers = new int[] {1, 2, 3, 4, 5}  
A string array can only store strings:  
      
      string[] letters = new string[] {"A", "B", "C"}  

**Different ways to write an array:**
1) `int[] numbers = new int[5];` //Declare an integer array and has array length of 5
2) `int[] numbers = new int[] {0, 5, 10, 15, 20};` //Declare an integer array with values
3) `int[] numbers = {0, 5, 10, 15, 20};` //Alternative syntax

**Array Size**  
Arrays can be specified with a size. You can think of it like a box. A bigger box can store 10 items in it but a smaller box can only store 3 items. Let's take a look at two scenarios:

An array with a size specified:  

      int[] numbers = new int[10];
The array has a size of 10, that means only 10 integer values at maximum can be stored in this array. If you try to put more than 10 values in here there will be an error.  

An array without a size specified:  

      int[] numbers = new int[] {1, 3, 5, 7, 9, 11, 13};
This array does not have a size specified. What you declare in the curly braces defines the size of the array. In this case, 7 integer values are declared, so the current array size is 7. When an array does not have a size specified, the size is flexible to change if you increase or decrease the number of values in it.


array length
array built-in methods
indexes to access individual item in the array

