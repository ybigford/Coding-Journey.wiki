CHALLENGE ACTIVITY
3.14.1: String access operations:
Given string userName on one line and string lastName on a second line, append a comma to userName. Then, append lastName to userName.
Ex: If the input is:
Felipe
Cook
then the output is:
Felipe,Cook

import java.util.Scanner;

public class StringAppend {
   public static void main(String[] args) {
      Scanner scnr = new Scanner(System.in);
      String userName;
      String lastName;
      
      userName = scnr.nextLine();
      lastName = scnr.nextLine();
      userName = userName.concat(",");
      userName = userName.concat(lastName);
      
      
      System.out.println(userName);
   }
}
