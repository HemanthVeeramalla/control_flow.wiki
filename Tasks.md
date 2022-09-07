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

In the above example, a task named mul is called from initial module which is passing arguments multiplicand, multiplier as inputs, and result as output which is having a delay of 2 ns. In task, there will be no return but the result can be passed by mentioning as output as above.(for more about disable [click here]()) 

***

## Automatic Task  

A Task whenever declared as automatic then for every time calling the task the simulator will assign new memory. Generally, tasks are static inside modules to make it automatic need to add automatic keyword as follows.

**syntax:**   
`task automatic task_name()`

**Example:**  

          task automatic factorial_automatic(int var1);
          #1;
          if(var1>=2)
          begin
            factorial_automatic(var1-1);
            result=result*var1;
          end
          else
          begin
            result=1;
           ->a;
        end
      endtask
      initial
      begin
        
        fork
          factorial_static(5);
         factorial_automatic(5);
         join
       fork
      wait(a.triggered);
      $display("@ %0t ns , factorial_automatic:%0d",$time,result);
      end

**Flowchart:**  

![automatic task fl](https://user-images.githubusercontent.com/110412468/188771041-b372f1ed-50f5-4060-9a44-97356291a8d9.png)  

**output:**  

![fact static automatic1](https://user-images.githubusercontent.com/110412468/188771167-73ea13ea-a670-4ff2-91f7-16db6aaeacdd.png)

Here, took an example of finding an factorial using tasks which can explain difference between static & automatic perfectly, in example we gave number 5 to find factorial of 5. when silulation goes with automatic then for the no. 5 task is called, at loc1 in which there is a condition if num=5>2 so it again calls the task for finding factorial of num4 , here for a new call of task will create a new memory at loc2 and performs the task i.e., num=4>2 and and for no.3 at loc3 , and at loc4 for no.2 and at loc5 num=1 condition becomes false, so result assigns as 1 and then comes back to loc4, multiplies with no.2(i.e.,1 * 2), and then at loc3 resultwith no.3(1 * 2 * 3) and so on till loc1(1 * 2 * 3 * 4 * 5) which gives factorial of 5 = 120;

But in case of static task, when task called initially, memory allocated at loc1 for num5 which internally has num5>2 then calls again for same task for fact of num4, which again makes use of loc1 again instead of new memory so 5 is overwritten with 4 which goes on till num1 and and at num1 result is assigned as 1 and comes back to initial procedural block, so the final result will be 1 .

so whenever need a new memory for performing the task , then need to include the keyword automatic (like when the same task is called inside the task)

***

## calling a func from task  


