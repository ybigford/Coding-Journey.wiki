CHALLENGE ACTIVITY
3.14.1: String access operations.

Given string strInput1 on one line and string strInput2 on a second line, assign longerStr with the longer string. If the strings are the same length, assign longerStr with "Same length".
Ex: If the input is:
tiger
pancakes
then the output is:
pancakes

import java.util.Scanner;

public class StringCompare {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String strInput1;
		String strInput2;
		String longerStr;
   
      strInput1 = scnr.nextLine();
		strInput2 = scnr.nextLine();

      /* Your code goes here */
      if (strInput1.length() > strInput2.length()) {
         longerStr = strInput1;
      }
      
      if (strInput1.length() < strInput2.length()) {
         longerStr = strInput2;
      }
      
      else {
         longerStr = "Same length";
      }
   
		System.out.println(longerStr);
   }
}
