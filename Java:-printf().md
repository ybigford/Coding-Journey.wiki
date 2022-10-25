# printf() Takeaways:

## **1)	 Printf() function allows users to print formatted data/output.**

### Syntax: 	
System.out.printf(format, arguments); 
System.out.printf(locale, format, arguments);
### Example: 
System.out.printf("Hello %s!%n", "World");
The output is: Hello World!
From the above example, the format string contains plain text and two formatting rules. The first rule is used to format the string argument. The second rule adds a newline character to the end of the string.

**## 2)	Followings characters are common specifiers used as keywords (conversion characters) to format different data types:**
s – formats strings
d – formats decimal integers
f – formats the floating-point numbers
t – formats date/time values
### For example: System.out.printf("Hello %s!%n", "World");
### s – formats strings

**## 3)	Using the conversion characters in uppercase will print output in uppercase.** 
### For example:  System.out.printf("Printing a string in uppercase: %S\n", data); 
### Output is: Printing a string in uppercase: HELLO WORLD!
(S is uppercase, so the function produced uppercase output.)

****## 4)	Printf() allows us to print a decimal integer.****

### For example:
int x = 100; 
System.out.printf("Printing a decimal integer: %d\n", x); 
### Output is: Printing a decimal integer: 100

**## 5)	Printf() allows us to print a floating point number.**
### Example 1: 
System.out.printf("'%5.2f'%n", 5.1473);			
### Output is: ' 5.15'

### Example 2:
System.out.printf("%f%n", 5.1473);
### Output is: 5.147300

**## 6)	Printf() allows us to print current date and time.**
### For example: 
Date data = new Date();
System.out.printf("Printing current data and time: %tc", data);
### Output is: Printing current data and time: Tue Oct 18 23:28:19 UTC 2022

**## 7)	Printf() allows us to print multiple objects.**
### For example: 
String data = "Hello World!"; 
int x = 9876;
Date date = new Date();
System.out.printf("Printing multiple data at once: %S %d %tA \n", data,x,date); 
### Output is: Printing multiple data at once: HELLO WORLD! 9876 Tuesday	