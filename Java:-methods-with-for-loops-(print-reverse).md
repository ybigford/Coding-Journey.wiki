### Define the method outputValues() that takes two integer parameters and outputs all integers starting with the first and ending with the second parameter in reverse order, each followed by a newline. The method does not return any value.

### Ex: If the input is 2 6, then the output is:
6

5

4

3

2


import java.util.Scanner;

public class ValuePrinter {

   public static void  outputValues(int x, int y) {
      int i;
      for (i = y; i >= x; --i) {
         System.out.println(i);
      }
   
   } 

   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      int number1;
   	int number2;

   	number1 = scnr.nextInt();
   	number2 = scnr.nextInt();
      outputValues(number1, number2);
    }

}