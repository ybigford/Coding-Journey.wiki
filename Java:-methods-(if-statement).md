### Define a method calculatePriority() that takes one integer parameter as the project tasks to be completed, and returns the project's priority as an integer. The project's priority is returned as follows:

### If a task's count is less than 25, priority is 1.
### If a task's count is at least 25 and less than 60, priority is 2.
### Otherwise, priority is 3.
### Ex: If the input is 20, then the output is: 1


import java.util.Scanner;

public class PriorityCalculator {

   public static int calculatePriority(int x) {
      int priority;
      if (x < 25) {
         return priority = 1;
      }
      
      else if ((x >= 25) && (x < 60)) {
         return priority = 2;
      }
   
   else {
        return priority = 3;
   }
   }

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int tasksNum;

      tasksNum = scnr.nextInt();
      
      System.out.println(calculatePriority(tasksNum));
    }

}
