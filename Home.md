# Control Flow
## Loops
A Loop is nothing but statements that need to be run more than once are included in the loop instead of writing the statements repeatedly. Loops will run multiple times based on conditional statements, If the condition is always true then it becomes an infinite loop and the system will hang.  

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
## 4.for_loop  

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
`$display("\t Iteration %0d ",i);`   
`end`  

      

