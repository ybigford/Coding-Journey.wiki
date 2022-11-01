### Write a while loop that adds 6 to userNumber, assigns userNumber with the sum, and outputs the updated userNumber, followed by a newline. The loop iterates until userNumber is greater than or equal to 24.

### Ex: If the input is 19, then the output is:

### 25




import java.util.Scanner;

public class SumCalculator {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int userNumber;

		userNumber = scnr.nextInt();

      while (userNumber < 24) {
         int sum = userNumber + 6;
         System.out.println(sum);
         userNumber = userNumber +6;
         
      }
    }


}