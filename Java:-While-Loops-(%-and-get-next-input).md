### Write a while loop that reads integers from input and calculates finalVal as follows:

### If the input is divisible by 4, the program outputs "miss" and doesn't update finalVal.
### If the input is not divisible by 4, the program outputs "hit" and increases finalVal by 1.
### The loop iterates until a negative integer is read.

### Ex: If the input is 12 8 5 -2, then the output is:

### miss
### miss
### hit
### Final value is 1

### Note: x % 4 == 0 returns true if x is divisible by 4.




import java.util.Scanner;

public class ResultCalculator {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int in;
      int finalVal;
   
      finalVal = 0;
      in = scnr.nextInt();
   
      while (in >= 0) {
          if (in % 4 == 0) {
         System.out.println("miss");
         in = scnr.nextInt(); //Get next input
         } 
         else {
         System.out.println("hit");
         in = scnr.nextInt(); //Get next input
         finalVal += 1;
         }
      
      } 
      
      System.out.println("Final value is " + finalVal);
    }


}