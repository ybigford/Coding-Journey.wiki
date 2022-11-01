### Write a for loop that prints userNum … -1 0.

### Ex: If the input is:

### -3

### the output is:

### -3 -2 -1 0 



import java.util.Scanner;

public class ForLoops {
   public static void main (String [] args) {
      int userNum;
      int i;
      
      Scanner input = new Scanner(System.in);
      userNum = input.nextInt();
      
      for (i = userNum; i <= 0; ++i) {
         System.out.print(i + " ");
      }
    }


}