### Write a for loop that prints from startNumber to lastNumber.

### Ex: If the input is:

### -3 1

### the output is:

### -3 -2 -1 0 1 



import java.util.Scanner;

public class ForLoops {
   public static void main (String [] args) {
      int startNumber;
      int lastNumber;
      int i;
      
      Scanner input = new Scanner(System.in);
      startNumber = input.nextInt();
      lastNumber = input.nextInt();
      
      for (i = startNumber; i <= lastNumber; ++i) {
         System.out.print(i + " ");
      }
     }


}