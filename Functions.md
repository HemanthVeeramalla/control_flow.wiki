# Functions

The main usage of a function is to write a piece of code that can be called at any time and n number of times by simply calling the function name which doesn't take any simulation time to execute.  
Functions are return type that will return **only** a single value mentioned in the function declaration, if not mentioned then return a one-bit value  

syntax :  
`initial`  
`begin`  
`function_name(arguments);`  
`end`  

`function return_type function_name(arguments);`  
`statement1;`  
`statement2;`  
`.`  
`.`  
`statementN;`  
`endfunction`  

**limitations:**  
* The code inside the functions is not allowed to have time-consuming statements like #, @, wait
* can only return one value
* cannot call a task from the function as the task is allowed to have time-consuming statements

There are a lot of variations to call a function  

* [Calling a function with values as arguments](https://github.com/HemanthVeeramalla/control_flow/wiki/_new#calling-a-function-with-values-as-arguments)   
* [Calling a function with variables as arguments](https://github.com/HemanthVeeramalla/control_flow/wiki/_new#calling-a-function-with-variables-as-arguments)   
* [Calling a function with values from the display statement or in an expression](https://github.com/HemanthVeeramalla/control_flow/wiki/_new#calling-a-function-with-values-from-the-display-statement-or-in-an-expression) 
* [Calling a function with variables with positional arguments](https://github.com/HemanthVeeramalla/control_flow/wiki/_new#calling-a-function-with-variables-with-positional-arguments)  
* [calling a function with variables with reference of variables](https://github.com/HemanthVeeramalla/control_flow/wiki/_new#calling-a-function-with-variables-with-reference-of-variables)   
* calling a function with return an array.  
* calling a function with return an array from the display or in an expression.  
* calling a function with a void return type.  
* calling an automatic function.  
* Calling a task from function(exceptional case by using fork and join_none).  


## Calling a function with values as arguments

**Example:**  
`int result;`  
`initial`  
`begin`  
`result=sum(5,6);`  
`$display("\treturned from function and");`  
`$display("\tstored the value of sum in result");`  
`$display("\n\t@ %0t ns, value of sum is %0d",$time,result);`    
`end`  
`function int sum(int var1,var2)`  
`$display("entered into function");`   
`return var1+var2;`  
`endfunction`  

Here in the above example function name is sum which is of return type int i.e., it has return a one int value only.  

**Flowchart:**

![function flowchart - Copy](https://user-images.githubusercontent.com/110412468/188573070-fc9e6eef-762a-44a5-8adf-3957dbbeaf91.png)  

**output:**  
![func pass by val1](https://user-images.githubusercontent.com/110412468/188588577-c1aef74b-1d62-4b46-adb3-7b43662f042b.png)

In the above example, the result is a variable declared as int to store the result of the function sum.  
when the sum function is executed, the simulator checks for the function named sum is present or not, if yes then compares the arguments and return the type of function if all match then it proceeds with statements of the function. Then the value 5 is stored in var1, and 6 is stored in var2 After entering into the function it will display entered into function, and next, it will return the value of var1+var2 which will be caught by the variable result and displayed in the next line.

## Calling a function with variables as arguments   

**Example:**  
`int result,a=5,b=6;`    
`initial`  
`begin`  
`$display("\tcalling the function");`  
`result=sum(a,b);`  
`$display("\treturned from function and");`  
`$display("\tstored the value of sum in result");`  
`$display("\n\t@ %0t ns, value of sum is %0d",$time,result);`    
`end`  
`function int sum(input int a,b)`  
`$display("entered into function");`   
`return a+b;`  
`endfunction`  
 
**Flowchart:**  

![function flowchart - Copy (2)](https://user-images.githubusercontent.com/110412468/188593202-c0bb5016-f856-4a55-ba94-0d45826642db.png)  

**output:**  

![func pass by variables1](https://user-images.githubusercontent.com/110412468/188593334-04c163c0-df7c-4ddf-9dc0-832bf29a9bad.png)  

This is almost similar to the example of passing by values but here will just pass the values by storing the values in variables so that the same line can be reusable if needed and here the variables called in initial module a&b are different than the a&b in function i.e., they have separate memory if any change is made in function on variables a&b then it won't be reflected with values of main modules a&b until a&b are declared as global. 
Here in the functional declaration we also mentioned input for variables whereas in the first example we didn't mention it, so we can give the directions of arguments if necessary and only one output is possible for functions.

## Calling a function with values from the display statement or in an expression  

**Example:**   
`initial`  
`begin`   
`$display("\n\t@ %0t ns, value of sum is %0d",$time,sum(5,6));`    
`end`  
`function int sum(int var1,var2)`  
`$display("entered into function");`   
`return var1+var2;`  
`endfunction`  

**output:**  

![func call from display1](https://user-images.githubusercontent.com/110412468/188594048-7d9f5443-493d-4b26-805c-9e3e5f9c897d.png)    

In the above example, we didn't use any variables to store the values of the return type of the function, function is called directly from the display statement where the return value is passed to the display statement or else can be used in any expression i.e., function can be called as part of an expression (if we want to add 3 values of 4,5,6 then we can use as 4+sum(5,6).)  

## Calling a function with variables with positional arguments  

**Example:**   
`initial`  
`begin`   
`result=sum(.var1(5),.var2(6));`  
`$display("\treturned from function and");`  
`$display("\tstored the value of sum in result");`  
`$display("\n\t@ %0t ns, value of sum is %0d",$time,result);`      
`end`  
`function int sum(int var1,var2)`  
`$display("entered into function");`   
`return var1+var2;`  
`endfunction`  

**output:**  
  
![func pass by positional1](https://user-images.githubusercontent.com/110412468/188599306-fc055066-b27a-4c07-8159-ea5ee63d940f.png)  

In the above example, we are calling the function using positional arguments i.e., value 5 is pointed to var1 of the function and 6 to var2 and then after works as a normal function only.

## calling a function with variables with reference of variables  

**syntax:**  
`function automatic data_type function_name(ref arguments);`    

**Flowchart:**  

![function flowchart - Copy (3)](https://user-images.githubusercontent.com/110412468/188602682-44e19404-dd9e-451a-a83d-6f317841550e.png)

**Example:**   
`int result,addend,augend;`  
`initial`  
`begin`   
`addend=5;`  
`augend=6;`  
`$display("\tBefore calling function -> addend = %0d , augend = %0d",addend,augend);`  
`$display("\tcalling the functions");`  
`result=sum_without_ref(addend,augend);`  
`$display("\tafter calling function without ref -> addend = %0d, augend =%0d",addend,augend);`  
`result=sum_with_ref(addend,augend);`  
`$display("\tafter calling function with ref -> addend = %0d, augend =%0d",addend,augend);`  
`end`  
`function automatic int sum_with_ref(ref int var1,var2);`  
`int temp;`  
`$display("\n\tentered into with ref function");`  
`temp=var1;`  
`var1=var2;`  
`var2=temp;`  
`$display("\tswapped variables by using ref ");`  
`return var1+var2;`  
`endfunction : sum_with_ref`  

`function int sum_without_ref(input int var1,var2);`  
`int temp;`  
`$display("\n\tentered into without ref function");`  
`temp=var1;`  
`var1=var2;`  
`var2=temp;`  
`$display("\tswapped variables by without using ref ");`  
`return var1+var2;`  
`endfunction : sum_without_ref`  

when calling the function by passing variables reference, need to mention the keywords automatic and as well as ref for the arguments as shown in the above example.  

**output:**  
  
![func pass by ref1](https://user-images.githubusercontent.com/110412468/188600795-1c972676-f695-4f83-8fcf-b2567a85cd43.png)  

In the above example, here trying to call the function by passing the variables reference which means the values addend and augend in the main module and in the automatic function both share the same space of memory. In the example mentioned both static and automatic were given the sum and swapped the variables which are performed in automatic but not in static function.   
 
