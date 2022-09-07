# Tasks

Tasks are almost similar to Functions, but tasks can calculate multiple variables and return them using output or inout statements but are not necessary like function i.e., task is not a return type and tasks are capable of having time-consuming statements like #,@,wait. Task can call another task and functions also.

**syntax:**  

`task_name(arguments);`  

`task task_name(arguments);`  
`statement1;`  
`statement2;`  
`.`  
`.`  
`statementN;`  
`endtask`  

**limitations:**  
* tasks are not synthesizable  

**Flowchart:**  

![simple task fl](https://user-images.githubusercontent.com/110412468/188675346-0134b03a-c6d9-4b9d-97c8-65ce82d8cde4.png)  

**Example:**  

          int multiplicand=5,multiplicator=6,result;
          initial
          begin
          $display("\t ----output of simple task calling----");
          mul(multiplicand,multiplicator,result);
          $display("\t @ %0t ns , %0d X %0d = %0d",$time,multiplicand,multiplicator,result);
          end

          task mul(input int var1,var2,output int res);
          #2 res=var1*var2;
          endtask

**output:**  

![simple task1](https://user-images.githubusercontent.com/110412468/188679971-23979b76-d9e2-4b50-80be-d274698b5407.png)  

In the above example, a task named mul is called from initial module which is passing arguments multiplicand, multiplier as inputs, and result as output which is having a delay of 2 ns. In task, there will be no return but the result can be passed by mentioning as output as above.

***

# Automatic Task  

A Task whenever declared as automatic then for every time calling the task the simulator will assign new memory.Generally tasks are static inside modules to make it automatic need to add automatic keyword as follows.

**syntax:**   
task automatic task_name()

