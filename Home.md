# Control Flow
## Loops
A Loop is nothing but statements that need to be run more than once are included in the loop instead of writing the  
statements repeatedly. Loops will run multiple times based on conditional statements, If the condition is always true  
then it becomes an infinite loop and the system will hang.  

**loops fig**  

## loops cheat sheet
|S.No.|Loops_variants|Explanation|
|:----|:-------------|:----------|
|1.|[while]()|Repeats the set of statements based on condition|
|2.|[do_while]()|Once runs the statements without checking the condition then behaves as while|
|3.|[repeat]()|Repeats the statements only a particular number of times|
|4.|[for_loop]()|Similar to while but more compact than while|
|5.|[foreach]()|Only Used to traverse through every element of array |
|6.|[forever]()|Repeats the statements throughout simulation|  
 
***
## 4.for loop  

For loop is simply a more compact form of while loop. In for loop assignment, there are three parts:  
* Initialization - initialize the required variables for running the loop.
* condition  - based on this condition the number of repetitions of for loop is dependent.
* modifier - incrementing/decrementing the variables.

**Syntax:**  
`for ( Initialization ; condition ; modifier )`  
`begin`  
`statement1;`  
`statement2`  
`.`   
`.`  
`statementN;`  
`end`    

**Example:**  
`for (int i=1;i<=5;i++)`  
`begin`   
`$display(" Iteration %0d ",i);`   
`end`  
`$display(" out of loop ");`

 In the above example, i is the variable initialized and declared as 1, here i is the local scope only means  
we can't use i out of for loop. In condition i should be less than or equal to 5 means for loop statements   
will be executed if the value of i is matched with condition or else comes out of the loop and the last part  
 is the modifier which is incrementing i value by 1.  

**Flowchart:**  

![forloop](https://user-images.githubusercontent.com/110412468/188261911-62cacd1a-ee35-427a-8247-27f25a6fef28.png)

**output:**

As per the flowchart initially, i is 1 so the condition satisfies and performs display statement and prints as  
"iteration 1" and then goes to modifier and increments i, check the condition again and so on till i=5, 
now after 5 i is incremented to 6 then checks condition which is failed so comes out of the loop.

**Github lab code link:**  
**Github lab output link:**   

Note: If you use a local scope variable outside then the compiler throughs an error as shown below.

**local scope error pic**


***
## 4.foreach 

This loop is an upgraded version of for loop for traversing through each element of an array. This iterates  
through index 0 to the size of an array mentioned

foreach is a shorter version of the following for loop  
`for(int i=0;i<$size(array);i++)`


**Syntax:**  
`foreach(array[i])`  
`begin`  
`statement1;`  
`statement2`  
`.`   
`.`  
`statementN;`  
`end`    

**Example:**  
`int array[5]`  
`foreach(array[i])`    
`begin`     
`array[i]=i;`   
`$display("\tarray[%0d]=%0d",i,array[i]);`    
`end`    
`$display(" out of loop ");`  

 In the above example, i is the variable initialized and declared as 1, here i is the local scope only means we can't use i out of for loop. In condition i should be less than or equal to 5 means for loop statements will be executed if the value of i is matched with condition or else comes out of the loop and the last part is the modifier which is incrementing i value by 1.  

**Flowchart:**  

![foreach flowchart](https://user-images.githubusercontent.com/110412468/188263683-d16a12a4-b6a5-4dc5-aa13-20cade36fd31.PNG)


**output:**

As per the flowchart initially, i is 1 so the condition satisfies and performs display statement and prints as "iteration 1" and then goes to modifier and increments i, check the condition again and so on till i=5, now after 5 i is incremented to 6 then checks condition which is failed so comes out of the loop.

**Github lab code link:**  
**Github lab output link:**   

***
