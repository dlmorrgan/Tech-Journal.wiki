_**9/1/2021 Week 1 Tech-Journal **_
***
**"Binary numbers and base systems as fast as possible"**
<br>
   Inside of micro chips electricity is turned on or off, this is represented by 1s and 0s or, binary. 
There are 10 symbols that we use for all numbers in decimal and we have always use base 10 most likely because we have 10 fingers as humans.
Re-using the same symbols over and over again in varying patterns is called positional notation. 
Every time you move a digit to the left, the value is 2x the digit on the left. 
Base 8&12 are more efficient than base 10 but would be hard to switch to at this point. Alpha-numeric uses characters when you get a value higher than 9.
URL shortness use this idea to give upwards of 839,299,365,868,340,223 possible values. 
<br>
<br>
**"Number Systems — Decimal, Binary, Octal and Hexadecimal"**
<br>
   "_In mathematics, a “base” or a “radix” is the number of different digits or combination of digits and letters that a system of counting uses to represent numbers. ~Wiki~_"
<br>
   Base 10 represents any number using 10 digits 
<br>
   Base 2 represents any number using 2 digits (binary)
<br>
<br>
When you run out of numbers in a base you add a digit to the left and make the right digit 0, then add the first digit to the left, for example 9 then 10 
Or 1 then 10, in binary you go straight from 0 to 1 so this happens quickly, however in a base 10 system, you still see the same pattern happen, except from going from 0 to 1, you need to go through all of the numbers of 1-9. In BNINARY each digit represents 2x more than the last. 1 2 4 8 16 32 64 128 etc. Hexadecimal and octal work in the same way, except with many many more characters to use. 
<br>
<br>
**"Hexadecimal Notation"**
<br>
   Hexadecimal is in other words base 16, it accomplishes this using the characters A-F (not case sensitive) after running through 1-9 It is much easier to store lager numbers in it than binary, you can see this by using the character F its decimal counterpart is 16, and its binary counterpart is 1111. In c and java 0x is used as basically a header before a hexadecimal number and is not used in the hexadecimal itself. 
<br>
Converting hexadecimal is simple, you can use the alphabetic characters as numbers when converting hexadecimal to binary. For example A is 10, B is 11, etc. Section off binary into 4 digit sections to make things more simple. 
<br>
<br>
**"Signed and Unsigned Numbers"**
<br>
   _"Computer word is a unit of data with a defined bit length that a CPU can process at one go."_
<br>
   The left most bit in a string of binary is referred to as the "Most significant bit" and the right is the "Least significant bit" 
Computers on top of positive numbers, use negative numbers too, and the way to differentiate them is with "Unsigned encoding." ??? This is something that I do not understand at all and will not even attempt to describe because my best attempt will be copy pasting the text from the paragraph to here. Zero extensions are used to let a small number fill a high bit, one that it would not normally be able to have enough digits to fill. For example, 1 will become 0001 in 4 bit, 00000001 in 8 bit, and so on. "Sign extensions" ??? also use "unsigned encoding" so this is also something I do not understand. 
<br>
<br>

***
--- David Morgan---