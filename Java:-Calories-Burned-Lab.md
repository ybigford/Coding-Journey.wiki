2.26 LAB: Expression for calories burned during workout
The following equation estimates the average calories burned for a person when exercising, which is based on a scientific journal article ([source](https://www.tandfonline.com/doi/abs/10.1080/02640410470001730089)):
Calories = ( (Age x 0.2757) + (Weight x 0.03295) + (Heart Rate x 1.0781) — 75.4991 ) x Time / 8.368
Write a program using inputs age (years), weight (pounds), heart rate (beats per minute), and time (minutes), respectively. Output the average calories burned for a person.
Output each floating-point value with two digits after the decimal point, which can be achieved as follows:
System.out.printf("%.2f", yourValue);
Ex: If the input is:
49 155 148 60
the output is:
Calories: 736.21 calories


import java.util.Scanner;

public class LabProgram {
   public static void main(String[] args) {
      Scanner input = new Scanner (System.in); 
      double age = input.nextDouble();
      double weight = input.nextDouble();
      double heartRate = input.nextDouble();
      double time = input.nextDouble();
         
         double ageCal = age * 0.2757; 
         double weightCal = weight * 0.03295;
         double heartCal = heartRate * 1.0781;
         double timeCal = time;
         
         double cal1 = ageCal + weightCal + heartCal;
         double cal2 = cal1 - 75.4991;
         double cal3 = cal2 * time;
         
         
         double calories = cal3 / 8.368;
         
         System.out.print("Calories: ");
         System.out.printf("%.2f", calories);
         System.out.println(" calories");
         
         
      /* Type your code here. */
   }
}