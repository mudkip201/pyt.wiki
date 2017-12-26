For this chart, the top three items on the stack, in order, are x,y,z


| Symbol | Function |
|--------|----------|
|Ʃ | If x is an array, sum its elements; otherwise, sum everything on the stack |
|Π | If x is an array, multiplies its elements; otherwise, multiplies everything on the stack |
|µ | If x is an array, gets its mean; otherwise, gets the mean of the stack |
|Ṁ | If x is an array, gets its median; otherwise, gets the median of the stack |
|Ϻ | If x is an array, gets its mode; otherwise, gets the mode of the stack - only returns one item (the smallest) |
|² | If x is a number, squares the number; otherwise, squares each element in the array |
|³ | If x is a number, cubes the number; otherwise, cubes each element in the array |
|¹ | If x is a number, x^11; otherwise, raises each element in x to the 11th power |
|⁰ | If x is a number, x^10; otherwise, raises each element in x to the 10th power |
|⁴ | If x is a number, x^4; otherwise, raises each element in x to the 4th power |
|⁵ | If x is a number, x^5; otherwise, raises each element in x to the 5th power |
|⁶ | If x is a number, x^6; otherwise, raises each element in x to the 6th power |
|⁷ | If x is a number, x^7; otherwise, raises each element in x to the 7th power |
|⁸ | If x is a number, x^8; otherwise, raises each element in x to the 8th power |
|⁹ | If x is a number, x^9; otherwise, raises each element in x to the 9th power |
|₀ | If x is a number, x/10; otherwise, divides each element in x by 10 |
|₁ | If x is a number, x/11; otherwise, divides each element in x by 11 |
|₂ | If x is a number, x/2; otherwise, divides each element in x by 2 |
|₃ | If x is a number, x/3; otherwise, divides each element in x by 3 |
|₄ | If x is a number, x/4; otherwise, divides each element in x by 4 |
|₅ | If x is a number, x/5; otherwise, divides each element in x by 5 |
|₆ | If x is a number, x/6; otherwise, divides each element in x by 6 |
|₇ | If x is a number, x/7; otherwise, divides each element in x by 7 |
|₈ | If x is a number, x/8; otherwise, divides each element in x by 8 |
|₉ | If x is a number, x/9; otherwise, divides each element in x by 9 |
|Ƨ | If x is an array, every second element of x; otherwise, every second item on the stack |
|° | z^y mod x |
|\| | Does x divide y? |
|! | If x is a number, x factorial; otherwise, element-wise factorial of x |
|÷ | If y is a number, integer division of y by x; otherwise, element-wise integer division of y by x |
|↑ | If x is an array, gets its maximum; otherwise, gets the maximum of the stack |
|↓ | If x is an array, gets its minimum; otherwise, gets the minimum of the stack |
|← | Gets raw input |
|↕ | If x is an array, returns [min(x),max(x)] ; otherwise, returns [min(stack),max(stack)] |
|↔ | If x is an array, reverses the order of the elements of x; otherwise, reverses the order of the stack|
|⇹ | Swaps x and y |
|¬ | If x is an array, negates x element-wise; otherwise, negates x |
|^ | If y is an array, raises y to the x power element-wise; if x is an array, and y is not, then raises y to the power of each element of x; otherwise, y^x |
|« | If y is an array, bit-shifts each element of y left by x places; otherwise, bit-shifts y left by x places |
|» | If y is an array, bit-shifts each element of y right by x places; otherwise, bit-shifts y right by x places |
|≤ | Is y<=x? |
|≥ | Is y>=x? |
|< | Is y<x? |
|> | Is y>x? |
|= | Is y=x? |
|≠ | Is y!=x? |
|√ | If x is an array, element-wise square root of x; otherwise, square root of x |
|∛ | If x is an array, element-wise cube root of x; otherwise, cube root of x |
|∜ | If x is an array, element-wise fourth root of x; otherwise, fourth root of x |
|∈ | Is y in x? |
|~ | If x is an array, element-wise negation of x; otherwise, -x |
|˜ | unsigned two's-complement of x (e.g., if x is 5, then ˜x is 3) |
|% | If y is an array, element-wise modulo x of y; otherwise, y mod x |
|/ | If x and y are lists, element-wise division; if y is a list and x is not, element-wise division of y by x; otherwise, y/x |
|+ | If x and y are lists, element-wise addition; if y is a list and x is not, element-wise addition of x to y; otherwise, y+x |
|- | If x and y are lists, element-wise subtraction; if y is a list and x is not, element-wise subtraction of x from y; otherwise, y-x |
|\* | If x and y are lists, element-wise multiplication; if y is a list and x is not, element-wise multiply of y by x; otherwise, y\*x |
|△ | If x is a number, returns the xth triangle number; otherwise, does the same for each element in x |
|⬠ | If x is a number, returns the xth pentagonal number; otherwise, does the same for each element in x |
|⬡ | If x is a number, returns the xth hexagonal number; otherwise, does the same for each element in x |
|∧ | Logical AND |
|∨ | Logical OR |
|⊼ | Logical NAND |
|⊽ | Logical NOR |
|⌊ | If x is a number, returns the floor of x; otherwise, does the same for each element in x |
|⌈ | If x is a number, returns the ceiling of x; otherwise, does the same for each element in x |
|⎶ | If x is a number, returns the nearest integer to x; otherwise, does the same for each element in x |
|‰ | Returns [floor(y/x), y%x] - integer division and remainder |
|× |  |
|Å | Absolute value of x |
|ą | Turns x into an array of digits |
|á | Moves contents of the stack into an array, and pushes the array onto the stack |
|ɓ | Converts int(x) to a binary string (e.g., 5 becomes 101) |
|Ç | If x is a number, returns arccosh(x); otherwise, does the same for each element in x |
|Č | If x is a number, returns cosh(x); otherwise, does the same for each element in x |
|Ƈ | Returns the unicode character with codepoint x |
|Ć | If x is a number, returns the xth Catalan number; otherwise, does the same for each element in x |
|ç | If x is a number, returns arccos(x); otherwise, does the same for each element in x |
|č | If x is a number, returns cos(x); otherwise, does the same for each element in x |
|¢ | If x is a number, returns 1-x; otherwise, does the same for each element in x |
|ć | yCx |
|ḋ | Returns the list of prime factors of x |
|₫ | Reverses the order of the digits in x |
|Đ | Pushes x onto the stack twice |
|ǝ | e^x |
|Ḟ | Returns the xth Fibonacci number |
|Ǥ | Returns the GCD of x and y |
|Ħ | Returns the Hamming weight of a number in binary |
|Ĩ | Interprets y as a base-x string |
|Ɩ | Casts x to an integer |
|ǰ | If x is a list, joins the elements of x with no delimiters; otherwise, joins everything in the stack with no delimiters |
|Ḷ | If x is an integer, returns the base-10 log of x; otherwise, does the same for each element in x |
|Ļ | If x is an integer, returns ln(x); otherwise, does the same for each element in x |
|Ľ | If y is an integer, returns the base-x log of y; otherwise, does the same for each element in y |
|Ĺ | Returns y/GCD(x,y) |
|Ł | If x is an array, returns the length of x; otherwise, returns the size of the stack |
|Ŀ | Returns the xth Lucas number |
|ļ | If x is an integer, returns the base-2 log of x; otherwise, does the same for each element in x |
|ɬ | Appends the string containing the letters (i.e., 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz") |
|ɫ | Appends the string containing the lowercase letters (i.e., 'abcdefghijklmnopqrstuvwxyz') |
|ł | If the top of the stack is not 0, go back to the last '`' seen |
|ɳ | Appends the string containing the digits (i.e., '0123456789') |
|Ṕ | If y is an integer, prints y as a base-x number, followed by a newline character; otherwise, prints each element of y as a base-x number, and then prints a newline character |
|Ƥ | Prints x, followed by a newline character |
|Ƿ | If x is an integer, prints x as a binary number, followed by a newline character; otherwise, prints each element of x as a binary number, and then prints a newline character |
|Ҏ | Returns the product of the digits of x |
|ᑭ | Unimplemented |
|₽ | Is x a palindrome? |
|ṕ | If y is an integer, prints y as a base-x number; otherwise, prints each element of y as a base-x number |
|ƥ | Prints x |
|ṗ | Is x prime? |
|ƿ | If x is an integer, prints x as a binary number; otherwise, prints each element of x as a binary number |
|ϼ | Returns the distinct prime factors of x |
|ҏ | palindromizes x (e.g., if x="abe", returns "abeeba") |
|₱ | yPx |
|Ř | Returns the array [y,y+1,...,x] |
|ɽ | Returns a random 32-bit integer |
|ɾ | Returns a random integer in the range [y,x) |
|ɹ | Returns a random bit |
|ʀ | If x is an array, returns a random element of x |
|ř | Returns the array [1,2,...,x] |
|ŕ | Pops the top element of the stack and does nothing with it |
|ṛ | Returns a random float in [0,1) |
|Ş | If x is an array, sorts x in ascending order; otherwise, sorts the stack in ascending order |
|Š | If x is a number, returns sinh(x); otherwise, does the same for each element in x |
|Ŝ | If x is a number, returns arcsinh(x); otherwise, does the same for each element in x |
|Ś | Sums the digits of x |
|Ș | If y is an array, reverses the last x items of y; otherwise, reverses the last x items of the stack (e.g., if x is 2, then it switches y and z) |
|ş | If x is an array, sorts x in descending order; otherwise, sorts the stack in descending order |
|ŝ | If x is a number, returns arcsin(x); otherwise, does the same for each element in x |
|š | If x is a number, returns sin(x); otherwise, does the same for each element in x |
|Ť | If x is a number, returns tanh(x); otherwise, does the same for each element in x |
|Ŧ | If x is a number, returns arctanh(x); otherwise, does the same for each element in x |
|ť | If x is a number, returns tan(x); otherwise, does the same for each element in x |
|ŧ | If x is a number, returns arctan(x); otherwise, does the same for each element in x |
|Ụ | If x is an array, returns the unique elements of x; otherwise, returns the unique elements of the stack |
|ʊ | Returns the string containing the uppercase letters (i.e., 'ABCDEFGHIJKLMNOPQRSTUVWXYZ') |
|Ž | Interleaves the elements of x and y (e.g., if x=[x0,x1,x2] and y=[y0,y1,y2], returns [x0,y0,x1,y1,x2,y2]) |
|≡ | If x is an array, are all elements of x equal?; otherwise, are all of the elements on the stack equal? |
|‼ | If x is an integer, x double-factorial; otherwise, does the same for each element of x |
|` | Indicator for looping |
|⦋ | Gets the item at index x from y |