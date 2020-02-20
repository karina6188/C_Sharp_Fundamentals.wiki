**Array** is one of the variables that can store more than 1 value in it. In C#, an array has a data type too. The array can only store values that are the same type as itself. For example, an integer array can only store integers and a string array can only store strings in it.  

For example:  
An integer array can only store integer values:  
      
      int[] numbers = new int[] {1, 2, 3, 4, 5}  
A string array can only store strings:  
      
      string[] letters = new string[] {"A", "B", "C"}  

***

**Different ways to write an array**
1) `int[] numbers = new int[5];` //Declare an integer array and has array length of 5
2) `int[] numbers = new int[] {0, 5, 10, 15, 20};` //Declare an integer array with values  
   `int[] numbers = {0, 5, 10, 15, 20};` //This is an alternative syntax of the above

***

**Array Size**  
Arrays can be specified with a size. You can think of it like a box. A bigger box can store 10 items in it but a smaller box can only store 3 items. Let's take a look at two scenarios:

An array with a size specified:  

      int[] numbers = new int[10];
* The array has a size of 10, that means only 10 integer values at maximum can be stored in this array. If you try to put more than 10 values in here there will be an error.  

An array without a size specified:  

      int[] numbers = new int[] {1, 3, 5, 7, 9, 11, 13};
* This array does not have a size specified. What you declare in the curly braces defines the size of the array. In this case, 7 integer values are declared, so the current array size is 7. When an array does not have a size specified, the size is flexible to change if you increase or decrease the number of values in it.

***

**Array Length**  
Array size and length are similar but sometimes they can be different.  
Array size specifies the maximum number of elements an array can store. Some arrays have size limits some don't.  
Array length means how many elements are there in the array.  

Let's take a look at these two examples:  

      int[] numbers = new int[5];
      int[] numbers = new int[] {1, 3, 5, 7, 9};

The first array has an array size of 5, but the length of it is unknown by just looking at it. It only tells you that you can store 5 elements in there at most, but in order to know how many elements it has you have to use a for loop to loop through each element inside the array and count while you doing this to know how many elements are really in there.  

The second array does not have a size specified, that means there is no limit on how many elements you can store in there. The length of this array is 5 because there are 5 integers in the array.

***

**Array built-in methods**  
There are several built-in methods we can use related to arrays. Here are some of the most common ones:  

      int[] myArray1 = new int[7];  
      int[] myArray2 = new int[] {1, 2, 3, 4};  
array **.Length** - this gives you the length of the array.
* If you use this method on both the arrays above, you will get a 7 for myArray1 and 4 for myArray2. 
* When you write an array in the format of myArray1, using this method only gives you the "size" of the array, how many elements in the array is unknown. If you assign 2 elements into myArray1 and use the .Length method, you will still get a 7 instead of 2. You have to use a for loop to loop through the array and count how many elements are in there. 

**Array.Reverse** (array) - this reverse the array order in place
* For example, `Array.Reverse(myArray2)` you should get `int[] myArray2 = new int[] {4, 3, 2, 1};`

**Array.Sort** (array) - this sort the values inside the array  

      int[] sortArray = new int[] {5, 4, 3, 2, 1};  
      Array.Sort(sortArray);

* Now the values inside sortArray have been sorted. By default, the numbers are sorted from smallest to biggest values.

      int[] sortArray = new int[] {1, 2, 3, 4, 5};  
***

**Use indexes to access individual value in an array**  
In coding languages, we count elements starting from number 0 instead of 1.  

     string[] letters = new string[] {"A", "B", "C", "D", "E"}; 
Using this array as an example. There are 5 elements/values in this array. The size of it is 5, and the length of it is 5.  
 
Element | Index Number  
&nbsp;&nbsp;&nbsp; "A" &nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 0  
&nbsp;&nbsp;&nbsp; "B" &nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1  
&nbsp;&nbsp;&nbsp; "C" &nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2  
&nbsp;&nbsp;&nbsp; "D" &nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3  
&nbsp;&nbsp;&nbsp;&nbsp;  "E" &nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4  

Therefore, if you want to access letter "C", which is at index position 2 of the array letters. You can write `letters[2]`.