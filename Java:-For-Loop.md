## Write code that prints: Ready! countNum … 2 1 Run!
## Your code should contain a for loop. Print a newline after each number and after each line of text.

## Ex: If the input is:

## 3

## the output is:

## Ready!
## 3
## 2
## 1
## Run!



import java.util.Scanner;

public class ForLoops {
   public static void main (String [] args) {
      int countNum;
      int i;
      
      Scanner input = new Scanner(System.in);
      countNum = input.nextInt();

      System.out.println("Ready!");
      
      for (i = countNum; i >= 1; --i) {
         
         System.out.println(i);
      }
      
       System.out.println("Run!");

      }



}