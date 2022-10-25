3.22 LAB: Smallest number
Write a program whose inputs are three integers, and whose output is the smallest of the three values.
Ex: If the input is:
7 15 3
the output is:
3

import java.util.Scanner;
public class LabProgram {
   public static void main(String[] args) {
      /* Type your code here. */
      Scanner input = new Scanner (System.in);
      int num1 = input.nextInt();
      int num2 = input.nextInt();
      int num3 = input.nextInt();
      int smallestNum;

      if (num1 <= num2 && num1 <= num3){
            smallestNum = num1;
         }
      
      else if (num2 <= num1 && num2 <= num3) {
            smallestNum = num2;
         }
      
      else {
            smallestNum = num3;
         }
      System.out.println(smallestNum);
   }
}
