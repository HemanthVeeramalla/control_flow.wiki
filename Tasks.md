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



