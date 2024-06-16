[CHAPTER 1](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#c01)
[Basics of Python](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#c01)
Python is a programming language that lets you work quickly and integrate systems more effectively. It has many applications, such as data analysis, web development, and app development. It has dynamic and strong data type, which can be managed and defined easily.

For microservices, we require basic knowledge of Django. This book is about microservices with Django, and to use Django you should know about Python. Thus, we'll cover the basics of Python in this chapter.

[Structure](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s1a)
Introduction of Python programming language
Definition of variables, expressions and statements
Statements
Operations on strings
Functions
Python type conversion functions
User defined functions
Execution flow of program
Scope of the variable
"if" conditional statement with nested conditions
The for and while loops
Advanced data types of Python
List
List built-in functions
Tuple
Dictionaries
Dictionaries built-in functions
Python data type set
List comprehension
Iterators and generators
Additional – PEP8 style guide for Python code
[Objective](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s2a)
This chapter covers all the basic concepts of Python and these are enough to understand Django. At the end of this chapter, you can easily understand variable definition, functions, statements, advance data type, code blocks, flow of the program and coding standard. All the topics are covered with real life examples and executable code.

[Introduction of Python programming language](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s3a)
You must have heard about many programming languages, Python is one of them.

Python is one of the dynamic programming languages compared to other languages such as Java, Perl, PHP, and Ruby. It is often termed as a scripting language. It provides support for automatic memory management, multiple programming paradigms, and implements the basic concepts of object-oriented programming (OOP). Python executes its code line by line, thus it is known as an interpreter language.

The interpreter functionality lets it read a program and execute one line at a time.

The following image shows the steps of Python code compilation:


Figure 1.1: Python code compilation steps

Python code can be executed in two ways, one we can open the Python console (command-line mode) and write our code line by line, which executes the code line by line. The second way is to put all your code into a single file then execute the script. The following example shows how command-line mode works, you type the programs then interpreter prints the result:

$ python

Python 3.5.2 (default, Nov 12 2018, 13:43:14)

[GCC 5.4.0 20160609] on linux

Type "help", "copyright", "credits" or "license" for more information.

>>> print("Welcome to Python World!!!!")

Welcome to Python World!!!!

In the above command, Python command starts the Python console application. The next two lines contain the start messages, which is the default start message from the Python interpreter. The next line starts with >>>, it is the prompt that indicates it is ready. We write print ("Welcome to Python World!!!!"), and the interpreter replies Welcome to Python World!!!!.

Alternatively, we can write a program inside a file and execute the file. That file is called a script. For example, we create a file first_python_script.py with the following code:

print( "Welcome to Python World!!!!" )

As per convention, the names of files which contain Python should end with .py. To execute the program, we have to tell the interpreter the name of the script:

$ python first_python_script.py

Welcome to Python World!!!!

[Definition of variables, expressions, and statements](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s4a)
As we know, Python is a dynamic programming language. Compared to other languages like C, C++ or Java, In Python, we are not bound to define data type at the time of defining any variable. Please refer to the examples mentioned below:

Let's take an example of string definition:
>>> a = "Hello Shayank"

>>> type(a)

<class 'str'>

>>> print(a)

Hello Shayank

Let's take an example of integer definition:
>>> a = 5

>>> type(a)

<class 'int'>

>>> print(a)

5

Let's take an example of float definition:
>>> a = 5.0

>>> type(a)

<class 'float'>

>>> print(a)

5.0

Let's take an example of Boolean definition:
>>> a = True

>>> type(a)

<class 'bool'>

>>> print(a)

True

In the above mentioned examples, type() method is used. It is a built-in method in Python, which is used to know the data type of the variable. The syntax is type(variable) as mentioned in the above example.

There are few ways in Python which are not allowed to define the variable; if we use these ways, it will throw a syntax error:

>>> 09var = "program" File "<stdin>", line 1

09var = "program"

^

SyntaxError: invalid syntax

>>> variable$ = 1000000

File "<stdin>", line 1

variable$ = 1000000

^

SyntaxError: invalid syntax

>>> class = "test hello"

File "<stdin>", line 1

class = "test hello"

^

SyntaxError: invalid syntax

09var is not allowed because the variable name does not start with a letter. variable$ is gives an error because it contains the special symbol, that dollar sign. But you may be thinking why not class?

It is through error because the class belongs to the Python keywords list. Keywords are special words that define the rules of language and the structure. Thus, we cannot use them as variable names.

Python has the following reserved keywords:


[Statements](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s5a)
Instructions written in Python are called statements; these statements are executed by the Python interpreter. In the Python language, statements are divided into two types: print and assignment. When we write a statement on the console screen, it runs and displays the output. The script can contain one or many statements in the file. If it contains more than one statement, then the interpreter executes and prints the output one at a time just as the statements execute.

Example of the script is as follows:

print("Hi")

variable1 = 35

print(variable1)

We will get the following output for the above code snippet:

Hi

3

[Operations on strings](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s6a)
If we consider some other languages like C, C++, or Java, they don't allow performing mathematical operations on strings data type variable and the strings as numbers. The following are not allowed (assuming that message has type string):

shayank-1

"shayank"/123

shayank*"jain"

"415"+2

Python has allowed the + operator which also works with strings. In Python, if we use the + operator for strings, it represents concatenation, which means, it joins values. For example:

variable1 = "I am"

variable2 = " Python Developer"

print (variable1 + variable2)

As expected, the output of this program is I am Python Developer. Note that there is a space before the word Python; it is counted as part of the string by the interpreter. The other operator is * that performs repetition of the string.

For example, one value should be a string and others have to be an integer. 2*3 is equivalent to 2+2+2, so as expected, "Shayank"*3 is "Shayank"+"Shayank"+"Shayank".

[Functions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s7a)
In the previous examples, we used the type() function:

>>> type("45")

<type 'str'>

In a function, it takes an argument and produces a result in return. The result is called the return value. We can also assign return value to a variable:

>>> value1 = type("24")

>>> print(value1)

<type 'str'>

Now, let's see another built-in function, that is, id(). In this function, we have to pass the parameters to get the output, so as a parameter; we can pass any value or a variable. In the result of this function, it returns an integer value, which works as a unique value. When we define any value has an ID, it is always a unique number that is related to where it is stored in the memory of the computer.

>>> id(56)

145387862

>>> value1 = 56

>>> id(value1)

145387862

[Python type conversion functions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s8a)
Type conversion is the functionality, which is available in many languages. It is the concept which converts the variable or value from one data type to another data type. In Python, few built-in functions are available for type conversion, which we have discussed in below mentioned examples:

>>> int("90")

90

Let's see a string example:

>>> int("Hello")

ValueError: invalid literal for int(): Hello

It can also convert float values to integers, but it removes the fractional part:

>>> int(9.99999)

9

>>> int(-4.9)

-4

If we use float function then it converts integers and strings to floating-point numbers:

>>> float(24)

24.0

>>> float("7.9059")

7.9059

Let's use str function:

>>> str(78)

'78'

>>> str(4.4765)

'4.4765'

[User-defined functions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s9a)
In this concept, we can define a function in our way. In simple words, we can create scenario wise function. These blocks of code are called user-defined functions. To understand this concept, let's look at an example:

def Function_Name(LIST OF PARAMETERS):

STATEMENTS

Here is the example of user-defined function without parsing the parameters:

def welcome():

print("Welcome to the Python world")

Here, welcome() is the name of a user-defined function. The empty parentheses indicate that it will execute without parameters parsing. It contains a single statement, which produces the outputs is Welcome to the Python world. In the below mentioned example we can see the definition and calling of the function:

def sum_fun(value1, value2):

return value1+value2

sum_fun(4,6) # Way of calling function

We will get the following output for the above code snippet:

10

[Execution flow of program](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s10a)
Python follows the top to bottom execution technique, so every time we create the function, it should be defined on top, before the calling of that function. Interpreter starts the execution of the code from the first line, it executes one statement at a time and this way, the whole program is executed.

If we define any statement inside any function, it will not execute until we call the function explicitly. To understand better, refer to the following example:

# Program to multiply two values:

number1 = 5 #variable definition

number2 = 6 #variable definition

# definition of user defined function that is multi_value.

def multi_value(v1, v2):

return v1 * v2

# Assigning multi_value() function return value inside the var variable.

var = multi_value(number1,number2)

print(var)

We will get the following output for the above code snippet:

30

In the above code, the program will execute from the first statement variable initialization. Then it moves to the function and will read the function definition. After that, it goes to var and then calls the multi_value() function. When the call goes to function, it executes the return statement and finally, it calls the print statement.

[Scope of the variable](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s11a)
In Python, variables are of two types: local variable and global variable. A local variable is that if we declared any variable inside the function then the variable can be accessed only inside the function. If we try to access it out of the function, it is not supported. Please refer to the following example:

def give_int_value():

value1 = 10

return value1

v1 = give_int_value() # Calling the function

print(v1)

We will get the following output for the above code snippet:

10

In the given example, if we call value1 from outside it will give an error, as shown below:

def give_int_value():

value1 = 10

return value1

v1 = give_int_value()

print(v1)

print(value1)

We will get the following output for the above code snippet:

10

NameError: name 'value1' is not defined

In the above code snippet, the sequence will print v1 value in the first place, that is 10, and then it produces the error, which means the value1 is a local variable for the give_int_value() function.

Now, we are going to see a global variable with the same example:

value1 = 10 #global variable

def give_int_value():

return value1

v1 = give_int_value()

print(v1)

print(value1)

We will get the following output for the above code snippet:

10

10

In the above example the first statement of this program is value1 declaration. The global variable definition should be above in the code. If we define a variable in all the blocks, it is called a global variable and it can be accessed in any blocks of our code. At the time of variable definition, it is stored in the memory in the first place in comparison to others. So by default, its scope is increased.

["if" conditional statement with nested conditions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s12a)
The if statement is known as the conditional statement and it is used in programming for validation purpose. On the basis of validation results, it changes the program behavior. Let's take a look at the below example:

if val > 0:

print " val is positive value."

When we use the if statement, in the backend, it always executes a Boolean expression; for, example if the condition is true then it will execute the statement otherwise it will return nothing. This is an example of a single if statement: to complete the sequence, we write the if statement with else. It is prevention which saves our program from the exception. In programming, it is the standard, which we should follow, that is, if statement with else. Please refer to the following example:

if val > 18:

print (" You are Adult.")

else:

print ("You are under age.")

So, if the first condition is false then the program goes to the second condition.

We can also write back to back if and else condition, as per the user's problem statement. This helps to manage the program more effectively. The elif statement is an abbreviation of else…if.

Please refer to the following example:

v1 = 6

v2 = 8

# Nested if statement

if v1 < v2:

print (v1, "is less than", v2)

elif v1 > v2:

print (v1, "is greater than", v2)

else:

print (v1, "and", v2, "are equal")

We will get the following output for the above code snippet:

6 is less than 8

In the above mentioned code, each statement is checked in order. If the first is false, it will check the next, and so on. If one of them is true, the corresponding code will execute, and the statement ends. If more than one condition is true, only the first true statement will execute.

Let's try nested conditions with functions. We are going to check what the legal age for election in India is, in this example:

age = 18

# function definition with nested condition.

def age_check(v1):

if v1 > 18:

print("Eligible for voting.")

elif v1 == 18:

print("Congratulation now you are eligible for voting.")

else:

print("Not eligible for voting.")

# calling function by parsing age variable.

age_check(age)

We will get the following output for the above code snippet:

Congratulation now you are eligible for voting.

In the above program, we defined a global variable age. We defined function age_check() with nested conditions and called the function with age variable parsed. It checks the first statement; if it is FALSE, it moves to the next. In the second it is TRUE, so the statement gets executed and the next check is stopped.

We have one method that is input() for taking input from the user, that means we will get to work on dynamic variables. Please refer to the following example:

# function definition with nested condition.

def age_check(v1):

if v1 > 18:

print("Eligible for voting.")

elif v1 == 18:

print("Eligible for voting.")

else:

print("Not eligible for voting.")

# function for taking input from user

def age_input():

# defining age variable, which is taking input from user.

age = input("Enter your age: ")

# Checking variable that is it not null.

if age!='':

# when if statement is TRUE then it will call function.

age_check(int(age)) # example for type casting.

else:

# It is the example of recursive function or calling function from inside the function.

age_input()

age_input()

We will get the following output for the above code snippet:

Enter your age:

User press Enter key

Enter your age:

24

Eligible for voting.

In the above mentioned code, we used the input() built-in function for taking input from the user. We used type casting, recursive call of function into the program. Typecast is required in the program because when we take input from user it considers that the default data type of value is string, so for checking we have to typecast string value from str to int at the time of passing the variable. By using recursive call we resolve one issue which can arise at the time of input, i.e. if a user presses enter then it will send blank as input. In the above program, it will call the age_input() function first and then check if the user has given a valid input. After that, it calls the age_check() function and gives output as per input check.

[Loops](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s13a)
A loop is a programming function, which iterates a statement based on specified conditions. In this chapter we will learn about different types of loop.

[The while loop](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s14a)
It is the loop which is used to execute a block of code repetitively till the user output does not come. It executes the code continuously and stops when its condition returns True. For better understanding, we refer to the following example:

# This program is going to execute till var value is less than 10 in while statement condition.

var = 1

while var < 10:

print(var)

if (var == 4):

break # This keyword will break the execution.

var += 1

We will get the following output for the above code snippet:

1

2

3

4

In the above mentioned example, we initialize the variable which is var and define the while statement. When the while loop is executed, it checks the var value till var value is less than 10. Inside the while loop, we used the if statement for checking var value until it became 4. When var value is 4, it breaks the flow. Here, break is a predefined keyword in Python.

Now, see the other example using while loop with function:

# Program for showing countdown decrease.

def give_count(value):

value = int(value)

while value > 0:

if value == 1:

print("count is finished!!!!")

break

else:

value = value-1

print(value)

va = input("Enter value for count: ")

give_count(va)

We will get the following output for the above code snippet:

Enter value for count: 4

3

2

1

count is finished!!!!

[The range function](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s15a)
It is a Python built-in function, which is commonly used with for loop. There are several ways to use range, which have range() with for and without for. In the function, we give an integer value as a parameter; basically, we provide that to know how many times the function should execute. Let's see the range() syntax and arguments:

range (start, stop, step)

Here, the range() function takes three arguments, out of which 2 arguments are optional, that are start and step.

The range function always starts its count from 0 to n-1. If we define 5, that means it will execute 5 times but the count starts from 0.

For better understanding let's have a look at the example. I want to print the value from 0 to 5 by using the range function:

for x in range(6):

print(x)

We will get the following output for the above code snippet:

0

1

2

3

4

5

In another example, I want to print the value between 1 to 10 with a difference of 2 by using the range function:

for x in range(1,11,2):

print(x)

We will get the following output for the above code snippet:

1

3

5

7

9

[The for loop](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s16a)
Now, we will see how range function is used within for loop in user-defined function with a real-life example. When we go to an ATM machine, it asks us to enter the password and gives 3 attempts:

def pass_check(variable1):

if variable1 == "5698": # password checking code

print("Welcome")

return 2

else:

print("Wrong Password!!!!!")

def user_input():

for x in range(4): # range function for gave the chance.

if x == 3:

print("Your wrong password limit is exceed.")

break

else:

v1 = input("Enter your ATM PIN: ")

v2 = pass_check(v1)

if v2:

break

user_input()

We will get the following output for the above code snippet:

Enter your ATM PIN: 456.

Wrong Password!!!!!

Enter your ATM PIN: 7894

Wrong Password!!!!!

Enter your ATM PIN: 5698

Welcome

The above is an example of a password checking system, which gives three attempts to enter the correct password. It takes input from the user then checks it and responds as per input.

[Advanced data types of Python](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s17a)
Python is one of the strongest languages for dynamic data type allocation. We previously saw the common datatype, which is available in many languages, but Python has some advanced level datatype, which can be stored in more than one value into a single data type. Also, it is not bound to store similar data type into a single variable. Advance datatype is as follows:

List
Tuple
Dictionary
Set
[List](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s18a)
The list is an example of Python advanced data type, which can be defined into many variations. It has many ways to declare a list, but the simplest or you can say a common way, which is available in many places is to enclose the elements in square brackets ([]). Please refer to the following example:

[1, 2, 3, 4]

['a','b','c']

[1, 'a', 3.4, 'b']

If we want to define a sequential list with integer value then:

>>>range(5)

This example works with Python 2 and we will get the following output:

[0,1,2,3,4,5]

We can also define an empty list in Python and it is denoted with [].

a = []

Now, let's see how to access list and its elements individually, refer to the following example:

list1 = ["a","b","c","d","e"]

print(list1[1])

print(list1[4])

We will get the following output for the above code snippet:

b

E

In the above mentioned code, the example of list, list1 = ["a","b","c","d","e"]. If a user wants to access the element b from list1, it should be called by list1[1] way, because list works on the index value. Similarly, if we want to access another element like e then list1[4].

If the user tries to call list by list1[5] then it will raise "IndexError: list index out of range" error.
List always start with index value [0].
The list has many features. One special feature is that list can also be called by its negative index value. It produces the reverse list as a result, for example, list1[-1].
Please refer to the following example:

list1 = ["a","b","c","d","e"]

print(list1[5])

We will get the following output for the above code snippet:

IndexError: list index out of range

Let's see another example where we have list and if we want to print reverse element of the list, then:

list1 = ["a","b","c","d","e"]

for x in range(1,(len(list1)+1)):

print(list1[-x])

We will get the following output for the above code snippet:

e

d

c

b

a

In the above example, we have a list and for sequential printing, we took range function. Negative index starts from -1, so we took range(1,(len(list1)). We also included +1 in range because when we use range it will count from 1 to (n-1). In print statement, [-x] means it will search the list for negative values such as list1[-1], list1[-2], list1[-3], and so on.

[List built-in functions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s19a)
The list has some built-in functions which are as follows:

count(): The count function is used for getting the count of element or object inside the list. Let's see an example:
list1 = [1,2,3,4,5,2,2,3,4]

print(list1.count(2))

We will get the following output for the above code snippet:

3

append(): Sometimes, we miss some elements at the time of list initialization or sometimes, it is a product requirement that result should also be stored in the same list. Many other scenarios are available when we have to add a new element inside the list, so we use append. Let's see an example:
list1 = [1,2,3,4,5,2,2,3,4]

list1.append(34)

print(list1)

We will get the following output for the above code snippet:

[1, 2, 3, 4, 5, 2, 2, 3, 4, 34]

extend(): It works similar to the append function, This means it will concat both the lists. Let's see an example:
list1 = [1, 2, 3, 4, 5, 2, 2, 3, 4, 34]

list2 = [33,44,55,66]

list1.extend(list2)

print(list1)

We will get the following output for the above code snippet:

[1, 2, 3, 4, 5, 2, 2, 3, 4, 34, 33, 44, 55, 66]

len(): By using the len() function, we can get the length of the list. Let's see an example:
list1 = [1, 2, 3, 4, 5, 2, 2, 3, 4, 34, 33, 44, 55, 66]

print(len(list1))

We will get the following output for the above code snippet:

14

reverse(): As per requirement, if we want to print list value, which should start from the last element then reverse() function is perfect to reverse the list elements. Let's see an example:
list1 = [1, 2, 3, 4, 5, 2, 2, 3, 4, 34, 33, 44, 55, 66]

list1.reverse()

print(list1)

We will get the following output for the above code snippet:

[66, 55, 44, 33, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

min(): This function works with the list, it supported a similar data type and also integer or float. With the help of min() function we can find the smallest value element of the list. Let's see an example:
list1 = [66, 55, 44, 33, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

print(min(list1))

We will get the following output for the above code snippet:

1

max(): It also works on similar data type elements and it gives the highest value of the element from the list. Let's see an example:
list1 = [66, 55, 44, 33, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

print(max(list1))

We will get the following output for the above code snippet:

66

index(): In a few scenarios, the user wants to know the element location from the list, or in technical terms, wants to know the index value of the element. In this case, the index function is used for the same. Let's see an example:
list1 = [66, 55, 44, 33, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

print(list1.index(5))

We will get the following output for the above code snippet:

9

insert(): If you want to add any new element into a list on a particular location, then the insert() function takes the position or index value for storing the new element. Let's see an example:
# syntax for insert function list1.insert(index, object)

list1 = [66, 55, 44, 33, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

list1.insert(4,99)

print(list1)

We will get the following output for the above code snippet:

[66, 55, 44, 33, 99, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

pop(): It is used to remove an element from the list and we can give the position as well. Let's see an example:
list1 = [66, 55, 44, 33, 99, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

list1.pop(2)

print(list1)

We will get the following output for the above code snippet:

[66, 55, 33, 99, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

remove(): If you want to delete any specific element from the list, then by using the remove() function we can remove an element from the list. Let's see an example:
list1 = [66, 55, 33, 99, 34, 4, 3, 2, 2, 5, 4, 3, 2, 1]

list1.remove(2) # It removes the first occurrence only.

print(list1)

We will get the following output for the above code snippet:

[66, 55, 33, 99, 34, 4, 3, 2, 5, 4, 3, 2, 1]

list(): It is used for typecasting. Let's see an example:
tuple1 = (11,22,77,88)

print(type(tuple1)) # It will print tuple.

print(type(list(tuple1))) # It will print list.

We will get the following output for the above code snippet:

<class 'tuple'>

<class 'list'>

sort(): If you want all elements of the list in sequence, we use this function for sorting the list. Let's see an example:
list1 = [66, 55, 33, 99, 34, 4, 3, 2, 5, 4, 3, 2, 1]

list1.sort()

print(list1)

We will get the following output for the above code snippet:

[1, 2, 2, 3, 3, 4, 4, 5, 33, 34, 55, 66, 99]

We can also call list in a different way. Let's take an example, I have a list of email IDs in my list and I have a user who wants to register, so we have to check if the email is already registered with us or it is new.

Please refer to the following example:

emp_list = ['test01@gmail.com','test02@gmail.com','test03@gmail.com']

emp = input('Enter your email id: ')

if emp in emp_list:

print(" You Email id is already registered.")

else:

print(" Your email seems new for registration")

We will get the following output for the above code snippet:

Enter your email id: try_test@gmail.com

Your email seems new for registration

I want to introduce one more built-in function that is, slicing. It is very simple. The syntax is slice[start : stop : step]. It has following parameters:

start: It specifies which position to start slicing from. It is optional.
stop: It specifies the position to end the slicing.
step: It specifies the step of slicing. Its default value is 1. It is optional.
Please refer to the following example:

value1 = ("a", "b", "c", "d", "e", "f", "g", "h")

v1 = slice(2,6,2)

print(value1[v1])

We will get the following output for the above code snippet:

('c', 'e')

Or

value1 = ("a", "b", "c", "d", "e", "f", "g", "h")

print(value1[slice(2,6,2)])

We will get the following output for the above code snippet:

('c', 'e')

[Tuple](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s20a)
To understand tuple, first we should know about two words: mutable and immutable. Let's see them:

Mutable: Those objects which can be changed after their creation are called mutable.
Immutable: Those objects which cannot be changed after their creation are called immutable.
For example, we have seen some data type, which is available in Python, that are made up of their data type like string is made up of characters and list can be made up of any type of elements.

The differences between both of them are that we can modify the list elements but cannot change the character from the string. In that scenario, string is immutable and the list is mutable data type. So tuple is also immutable data type, it is sort of looks like list, which means defined values that are comma-separated but it starts and ends with () round brackets. The following is the syntax for it:

a = (1,2,3,4)

We can also tuple like this, a = 1,2,3,4. It is not bound with round brackets.

We can do some similar operations with tuple like a list, here are some examples:

tuple1 = ('a','b','c','d')

The following code snippet is for accessing tuple value:

print(tuple1[1])

We will get the following output:

b

Let's see an example of slicing tuple value:

print(tuple1[slice(1,3)])

We will get the following output for the above code snippet:

('b', 'c')

Now, let's concat the tuple:

tup = tuple1 + ('A',)

print(tup)

We will get the following output for the above code snippet:

('a', 'b', 'c', 'd', 'A')

If we try to modify tuple then,

>>> tup = ('a', 'b', 'c', 'd', 'A')

>>> tup[1] = 'B'

We will get the following output for the above code snippet:

TypeError: 'tuple' object does not support item assignment

So we cannot update tuple or change the value. If we want to update tuple then we can define another tuple and store the new value. Please refer to the following example:

tup = ('a', 'b', 'c', 'd', 'A')

tup1 = (1,2,3,4)

tup3 = tup + tup1

print(tup3)

We will get the following output for the above code snippet:

('a', 'b', 'c', 'd', 'A', 1, 2, 3, 4)

Let's see an example of deleting the tuple:

tup3 = ('a', 'b', 'c', 'd', 'A', 1, 2, 3, 4)

del tup3 # It will remove tup3.

[Dictionaries](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s21a)
It is part of Python advance data type. It stores value in key and pair format, which means there is always one index which points to data. In dictionaries, keys are immutable but the value is mutable type. The definition of the dictionary is that it starts and ends with curly braces but it stores values in the key-value format which is separated by a colon (:). The following is the syntax for dictionary:

dict = { key : value }

We can also define the empty dictionary. Please refer to the following example:

dict1 = {} # Empty dictionary

dict2 = {"a": 23, "b": "hello", 45: 22.5} # sample dictionary

After assigning the empty dictionary we can add elements to it:

dict1['key1'] = 'value1'

dict1['key2'] = 'value2'

print(dict1)

We will get the following output:

{'key1': 'value1', 'key2': 'value2'}

For accessing dictionary we can call it with dict1['key2'], and it will return its value. Now we will see what is the difference between copy or referencing dictionary in the following examples:

dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

# It is referencing the dict1 object to dict2.

dict2 = dict1

# so in result dict2 containing same object but if we changed into dict2 element that update into dict1.

print(dict2)

dict2['Acc03'] = "Sonal"

print(dict2)

print(dict1) # Changes are reflected directly.

We will get the following output:

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Ram', 'Acc04': 'Rohan'}

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Sonal', 'Acc04': 'Rohan'}

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Sonal', 'Acc04': 'Rohan'}

That is reference of dictionary not copy, there is copy() function for copying all value from one to another. Please refer to the following example:

dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

# It is coping the dict1 object to dict2.

dict2 = dict1.copy()

# In the result dict2 copied all object of dict1 so if we changed into dict2 element that cannot reflect into dict1.

print(dict2)

dict2['Acc03'] = "Sonal"

print(dict2)

print(dict1)

We will get the following output for the above code snippet:

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Ram', 'Acc04': 'Rohan'}

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Sonal', 'Acc04': 'Rohan'}

{'Acc01': 'Rahul', 'Acc02': 'Raj', 'Acc03': 'Ram', 'Acc04': 'Rohan'}

[Dictionaries built-in functions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s22a)
The following are the built-in dictionary functions along with the description of function name:

items(): It is used for fetching both key and value. Let's see an example:
>>> dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

>>> dict1.items()

We will get the following output:

dict_items([('Acc01', 'Rahul'), ('Acc02', 'Raj'), ('Acc03', 'Ram'), ('Acc04', 'Rohan')])

keys(): It is used for fetching keys from the dictionary. Let's see an example:
>>> dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

>>> dict1.keys()

We will get the following output:

dict_keys(['Acc01', 'Acc02', 'Acc03', 'Acc04'])

values(): It is used for fetching values from the dictionary. Let's see an example:
>>> dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

>>> dict1.values()

We will get the following output:

dict_values(['Rahul', 'Raj', 'Ram', 'Rohan'])

get(): It is used for fetching value by providing key from the dictionary. Let's see an example:
>>> dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

>>> dict1.get("Acc04")

We will get the following output:

'Rohan'

fromkey(): It creates a new dictionary from the given sequence and value of elements from the user. Let's see an example:
d1 = [1,2,3,4]

dict2 = dict.fromkeys(d1,'value1')

print(dict2)

We will get the following output:

{1: 'value1', 2: 'value1', 3: 'value1', 4: 'value1'}

clear(): It removes all items from the dictionary. Let's see an example:
>>> dict1 ={"Acc01": "Rahul", "Acc02": "Raj","Acc03": "Ram","Acc04": "Rohan"}

>>> dict1.clear()

We will get the following output:

>>> dict1

{}

pop(): It removes key and return values. Here's the syntax: dict.pop(key,value). The pop() method returns value sequence. If a given key already exists in the dictionary, then it will remove an element from the dictionary. If the key does not exist then it returns a specified value, which is defined in the second argument. If the key is not found and the default argument is not specified then KeyError exception is raised.
Let's see the different cases in form of examples:

Case-1:

# If a given key already exists in the dictionary, then it will remove an element from the dictionary.

class_rollnumber = { 'Ro001': 'Ram', 'Ro002': 'shayam', 'Ro003': 'babubhaiya' }

element = class_rollnumber.pop('Ro001')

print('The popped element is:', element)

print('The dictionary is:', class_rollnumber)

We will get the following output for the above code snippet:

The popped element is: Ram

The dictionary is: {'Ro002': 'shayam', 'Ro003': 'babubhaiya'}

Case-2:

# If the key does not exist then it returns specified value, which defined in the second argument.

class_rollnumber = { 'Ro001': 'Ram', 'Ro002': 'shayam', 'Ro003': 'babubhaiya' }

element = class_rollnumber.pop('Ro004','RAJ')

print('The popped element is:', element)

print('The dictionary is:', class_rollnumber)

We will get the following output for the above code snippet:

The popped element is: RAJ

The dictionary is: {'Ro001': 'Ram', 'Ro002': 'shayam', 'Ro003': 'babubhaiya'}

Case-3:

# If the key is not found and default argument is not specified then KeyError exception is raised.

class_rollnumber = { 'Ro001': 'Ram', 'Ro002': 'shayam', 'Ro003': 'babubhaiya' }

element = class_rollnumber.pop('Ro004')

print('The popped element is:', element)

print('The dictionary is:', class_rollnumber)

We will get the following output for the above code snippet:

KeyError: 'Ro004'

update(): It updates key and can adds a new key-value pair into the dictionary. Let's see an example:
dict1 = {"A001": "Sam", "A002": "Harry"}

dict2 = {"A002": "Ronald"}

# updating the value of key A002

dict1.update(dict2)

print(dict1)

dict3 = {"A003": "Jack"}

# adding new element

dict1.update(dict3)

print(dict1)

We will get the following output for the above code snippet:

{'A001': 'Sam', 'A002': 'Ronald'}

{'A001': 'Sam', 'A002': 'Ronald', 'A003': 'Jack'}

popitem(): It removes the last element from the dictionary with key and value. Let's see an example:
person = {'name': 'Phill', 'age': 22, 'salary': 3500.0, 'Account': 'ICICI000120'}

result = person.popitem()

print(person)

print(result)

We will get the following output for the above code snippet:

{'name': 'Phill', 'age': 22, 'salary': 3500.0}

('Account', 'ICICI000120')

setdefault(): It returns the value of a key (if the key already exists). If not, then it inserts key with a given value. The syntax is: dict.setdefault(key,value). It returns the following results:
If the key already exists into a dictionary then it returns the value of the key.
If the key is not available in the dictionary and value is not provide then it returns default None.
If the key is not available in the dictionary and value is provided then it returns provided value.
Let's see different cases in the form of examples:

address_info = {'city': 'Mumbai', 'area': 'Andheri'}

Case-1:

# If the key already exists into a dictionary then it returns the value of the key.

area = address_info.setdefault('area')

print('Output of case-1, address_info: ',address_info)

print('area detail:', area)

We will get the following output for the above code snippet:

address_info: {'city': 'Mumbai', 'area': 'Andheri'}

area detail: Andheri

Case-2:

# if the key is not available in the dictionary and value is not provide then it returns default None.

pincode = address_info.setdefault('pincode')

print('Output of case-2, address_info: ',address_info)

print('pincode: ',pincode)

We will get the following output for the above code snippet:

address_info: {'city': 'Mumbai', 'area': 'Andheri', 'pincode': None}

pincode: None

Case-3:

# if the key is not available in the dictionary and value is provided then it returns provided value.

state = address_info.setdefault('state', 'maharashtra')

print('Output of case-3, address_info: ',address_info)

print('pincode: ',state)

We will get the following output for the above code snippet:

address_info: {'city': 'Mumbai', 'area': 'Andheri', 'pincode': None, 'state': 'maharashtra'}

pincode: maharashtra

[Perform looping on the dictionary](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s23a)
We go with the example to use looping on a dictionary. Most of you must be aware of tea or coffee vending machines, so we are going to use this example. If you are not aware then no issues, let's see some basic information about vending machines. In front of the machine, there are buttons and every button has some description like press 1 for coffee, 2 for masala tea, 3 for lemon tea, 4 for a latte, 5 for black tea, 6 for a cappuccino, etc. We are going to a dictionary similar to that, refer to the following example:

vending_machine = {1: "coffee", 2: "masala tea", 3: "lemon tea", 4: "latte", 5: "black tea", 6: "cappuccino"}

# function for taking input and validation.

def user_input():

for key1, value1 in vending_machine.items():

print (key1, value1)

# Taking input from user and stored into variable.

var_input = input("Please select from given\n Your choice: ")

# if statement for checking value is given.

if var_input:

# Accessing value from dictionary.

var1 = vending_machine.get(int(var_input))

if var1:

print("Machine is releasing",var1)

else:

print("Please select from given choice:")

user_input()

else:

print("Please enter valid value:")

user_input()

# calling function

user_input()

We will get the following output for the above code snippet:

1 coffee

2 masala tea

3 lemon tea

4 latte

5 black tea

6 cappuccino

Please select from given

Your choice: 5

Machine is releasing black tea

[Set](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s24a)
Set is a collection of unordered elements and every element is unique (no duplicate is allowed). It is a mutable data type, we can add and remove element from the set. In comparison to list, set is more optimized to find the contained element. We can create set in two ways, first is to define an element with comma separated and bind inside {} curly braces and the second way is to define inside set().

We have various ways to define a set, let's see them one-by-one. The first way to define is as follows:

set1 = {1,2,3,4,3,2}

print(set1)

We will get the following output:

{1, 2, 3, 4}

The second way to do the same is:

set2 = set([1,2,3,2])

print(set2)

We will get the following output:

{1, 2, 3}

Creating an empty set is tricky because if we define my_set = {} it is treated as empty dictionary. So for empty set we have to define my_set = set(). Refer to the below example:

my_set1 = {} # empty dictionary

print(type(my_set1))

my_set2 = set() # empty set

print(type(my_set2))

We will get the following output for the above code snippet:

<class 'dict'>

<class 'set'>

We can define set as immutable. These types of set objects are called frozen set.

normal_set_example = set(["This","is","Normal", "set"])

# Adding an element into Normal set

normal_set.add("example")

print("Normal Set")

print(normal_set)

# A frozen set example

frozen_set_example = frozenset(["This","is","Frozen", "set"])

print("Frozen Set")

print(frozen_set)

# Adding an element into Frozen set

frozen_set.add("example")

We will get the following output for the above code snippet:

Normal Set

{'set', 'example', 'is', 'This', 'Normal'}

Frozen Set

frozenset({'set', 'Frozen', 'is', 'This'})

Traceback (most recent call last):

File "set_test.py", line 33, in <module>

frozen_set_example.add("example")

AttributeError: 'frozenset' object has no attribute 'add'

[Built-in method of Set](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s25a)
The following is the list of built-in methods of Set:

add(): It adds a new element into the set, if not already available. Let's see an example:
fruit_set1 = {"apple","grapes","mango"}

fruit_set2 = {"pineapple","banana"}

fruit_set1.add("watermelon")

We will get the following output:

{'mango', 'apple', 'grapes', 'watermelon'}

union(): It combines both sets and returns a single result. Let's see an example:
fruit_set1.union(fruit_set2)

We will get the following output:

{'mango', 'apple', 'banana', 'pineapple', 'watermelon', 'grapes'}

difference(): It checks and returns a set containing all the elements of the invoking set but not of the second set. Let's see an example:
fruit_set1 = {"apple","grapes","mango"}

fruit_set3 = {"pomegranate","apple"}

fruit_set1.difference(fruit_set3)

We will get the following output:

{'mango', 'grapes'}

copy(): It copies all element from one set to other. Let's see an example:
fruit_set1 = {"apple","grapes","mango"}

fruit_new_set = fruit_set1.copy()

We will get the following output:

{'mango', 'apple', 'grapes'}

clear(): It deletes all set elements. Let's see an example:
fruit_new_set = {"apple","grapes","mango"}

fruit_new_set.clear()

We will get the following output:

set()

remove(): It deletes only a given element. Let's see an example:
fruit_set2 = {"pineapple","banana"}

fruit_set2.remove("pineapple")

We will get the following output:

{'banana'}

intersection(): It checks and returns common elements from both. Let's see an example:
fruit_set1 = {"apple","grapes","mango"}

fruit_set3 = {"pomegranate","apple"}

fruit_set1.intersection(fruit_set3)

We will get the following output:

{'apple'}

isdisjoint(): It will checks into both sets and if it is not found any common element from sets then it return True else False. Let's see an example:
western_area_set = {"andheri","bandra","malad"}

central_area_set = {"kalyan","Thane","kurla"}

western_area_set.isdisjoint(central_area_set)

We will get the following output:

True

issubset(): It will check that set1 is part of set2. If yes then it returns True else False. Let's see an example:
mumbai_area_set = {"andheri","bandra","malad","kalyan","Thane","kurla","Ghatkopar"}

central_area_set = {"kalyan","Thane","kurla"}

central_area_set.issubset(mumbai_area_set)

We will get the following output:

True

pop(): It removes the arbitrary element from the set. Let's see an example:
mumbai_area_set = {"andheri","bandra","malad","kalyan","Thane","kurla","Ghatkopar"}

mumbai_area_set.pop()

We will get the following output:

{'malad', 'Thane', 'Ghatkopar', 'kalyan', 'bandra', 'kurla'}

[Additional topic – PEP8 style guide for Python code](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s26a)
PEP8 is a document that provides guidelines for beginners to write code as per the Python coding convention. It increases code readability to for developers and others as well.

Why code readability is important?

As Guido van, Rossum said, Code is read much more often than it is written. We may spend more time to write a piece of code. Once it is completed, we may never write it again but we read that code many times. A small part of the code is part of project or module so when we go back to code, it is always required to recognize why we have written this code or what is the use of that code. Therefore, code readability is always required. There are a few points which we should always follow for coding conventions.

[Naming conventions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s27a)
Whenever we define a variable, using sensible names will save time while reading code. This goes for function, class, module, constant, method, and package name as well. Now, let's see how to choose the right name.

Let's see the different cases which are as follows:

Case-1: For variable, if we have to take variable to store client-ID then,
x1 = "emp001" # it is not recommended.

client_id = "emp001" # recommended.

Case-2: For class and method, if we have to process on e-commerce website then the class name should be,
# Not Recommended.

class A(object):

def abc():

# Function for selling order.

def xyz():

# Function for buying order.

# Recommended.

class Order_management(object):

def selling_order():

# Function for selling order.

def buying_order():

# Function for buying order.

[Python indentation](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s28a)
It is a common mistake that is done by a beginner. Instead of using a tab, we should use the space key and it requires the four-space for scope. Please refer to the following example:

# Not Recommended

def dispatch_status():

if dispach_token:

print("Order is dispatched successfully.")

else:

print("Order dispatch is under process. ")

# Recommended.

def dispatch_status():

if dispach_token:

print("Order is dispatched successfully.")

else:

print("Order dispatch is under process.")

[Maximum line length](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s29a)
Generally, 79 characters are good enough for a single line of code. It becomes easy to read lines and Python supports multiple statements reading.

# Recommended.

def employee_details(emp_name, emp_department,

emp_salary, emp_experience):

return employee

If it is impossible to use implied continuation, then we can use backslashes to break lines:

# Recommended

from department import technology, management, support, marketing

# Recommended

salary_slip = (HRA + medical allowance + other allowance - EPF)

[Block and inline comments](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s30a)
In coding, comments are very important for readability, if the developer spends time and chooses the right words for comments, it saves the reader's time. Please refer to the following example:

# Recommended

studen_name = "Raj"

# Function use for student search from database.

def student_result_seacrh(stud_name):

for data in student_database: # Using For loop to searching data.

if stud_name == data: # Statement for comparison

print data

[Document strings](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s31a)
In Python, we have seen single line comment and inline comment to explain functionality. It is possible to write multiple lines of comments in Python. It is defined as (""") or (''') and the same closing at the end of a comment. With the help of that, we can describe the functionality of the code, block, function, or program.

Please refer to the following example:

# Recommended

''' This program is created for addition of two values.

In that we already given two value and defined function sum.

In result it will return sum of both value. '''

# Sum function definition

def sum():

value1 = 5

value2 = 10

return value1 + value2 # it return result.

sum() # calling sum function.

It is a fact that empty sequences are false when we use if statements.

When we use if statement there is always a check whether a list is empty, a variable is null or contains the value, value type or anything else. For example, if we have to check variable type is int, variable is not null and length of the int is 10 digits then go inside.

# Not Recommended

mobile_num = 9999999801

if not len(mobile_num) == 10 and type(mobile_num) == type(1):

print("It is valid value", mobile_num)

# Recommended

mobile_num = 9999999801

# checking for value that is it null of not.

if mobile_num is not None:

# checking the length of the mobile and type of the value.

if len(mobile_num) == 10 and type(mobile_num) == type(1):

print("It is valid value", mobile_num)

[Imports](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s32a)
Usually, we should remember that when we import multiple packages from a different source, it should be in a different line. Please refer to the following example:

# Not Recommended

import sys, os

# Recommended

import sys

import os

[Connection closing](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s33a)
We have to always remember that when we open any file from the source and fetch or read data from that, after completing the process, we should close that file. It provides better performance for the program. One more place when it is required to close the connection after completing the work, is database connectivity. If we let all connections to a database to remain open, it will increase the load.

[List comprehension](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s34a)
It is a powerful concept of Python. In list comprehension, we can write multiple statements into a single line. It is faster than for loop and improves the performance of our code. Please refer to the following example:

# Normal example of list comprehension.

list1 = [] # empty list

# loop for adding element into list.

for value in range(1,11):

list1.append(value)

print(list1)

We will get the following output for the above code snippet:

[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

Let's see a list comprehension example:

list2 = [value for value in range(1,11)]s

print(list2)

We will get the following output for the above code snippet:

[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

Let's see one more example of list comprehension with if statement:

# Example for printing list which has only even value between 1 to 20.

even_lits = [] # empty list

for even_val in range(1,21):

if (even_val%2 == 0):

even_lits.append(even_val)

print(even_lits)

We will get the following output for the above code snippet:

[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

Let's see an example of list comprehension for the same scenario:

even_lits = [even_val for even_val in range(1,21) if(even_val%2 == 0)]

print(even_lits)

We will get the following output for the above code snippet:

[2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

[Iterators](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s35a)
A set of statements which execute repeatedly using either a recursive function call or a loop is called iterators. In Python iterator element or object returns one element at a time. In technical terms, Python iterator object always implements with two methods, iter() and next(), sequentially called the iterator protocol.

Let see an example of iterators:

>>> iter_var = iter(range(1,6))

>>> print(next(iter_var))

1

>>> print(next(iter_var))

2

>>> print(next(iter_var))

3

>>> print(next(iter_var))

4

>>> print(next(iter_var))

5

>>> print(next(iter_var))

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

StopIteration

In the given example iter() is for defining element sequence and next() is for calling the next element. If we call next() again when a new element is not available then it gives StopIteration error and stops. It is in sequence but it does not print another element until we call the next method. That is the difference between iterators and a for loop.

The basic difference between for loop and iteration is that "for loop" execute without interruption until it's all element end, but iteration start the execute and it will hold the execution till next() method calls.

[Generators](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s36a)
Generators are like iterators, but are easier than iterators because they don't use iter() and next() function for calling the sequence. It works with the yield statement. When we call the yield, it changes the value and goes back to the loop again.

Tip: late binding is a concept behind the generator and the iterator. That means they are idle until you ask it for a value. After producing a single value, they turn it idle again. It is a helpful approach to work with a huge amount of data. If our data is huge and we have a limited amount of memory then there's no need to load all the data in the memory at the same time, we can use a generator or an iterator which will pass us single pieces of data at a time.

Generator creation in Python?

It is very simple to create a generator in Python. Create any function and instead of using return we should use yield and at the time of execution, it is treated as generators.

The difference between both of them is that the return statement terminates the function execution. The yield statement calls and stays idol until it gets the call again and in the next call, it continues from there on.

Let's take an example to understand generators. Nowadays everyone listens to music by using a phone app or web application. We are taking the same example:

# Function for music player

def music_player():

# defining that i have playlist which have only 5 songs.

playlist = range(1,6)

# Creating for loop to give choice to user.

for song in playlist:

print("Playing the song no: ",song) # print message to know which number song is playing.

yield song

# This will provide the functionality to user to change the new song.

# defining the object of music_player().

>>> next_song = music_player()

# next method for change the song.

>>> next(next_song) # calling the first time.

# Output:

Playing the song no: 1

1

# calling the second time.

>>> next(next_song)

# Output:

Playing the song no: 2

2

# calling the third time.

>>> next(next_song)

# Output:

Playing the song no: 3

3

# calling the fourth time.

>>> next(next_song)

# Output:

Playing the song no: 4

4

# calling the fifth time.

>>> next(next_song)

# Output:

Playing the song no: 5

5

# calling the sixth time.

>>> next(next_song)

# Output:

# It threw exception because playlist having only 5 songs, so it stopped on sixth attempt.

Traceback (most recent call last):

File "<stdin>", line 1, in <module>

StopIteration

In the above code, with the music_player() function, we capture a small module of music player, as per function, it's functionality is user can play the music from the playlist. Users have the option to change the song from the playlist.

In the above code, every required statement has comments, which can help the reader to understand the code better. Basic flow of the code it that, user opens the music_player ( in code it called the music_player() function ), then he/she opens the playlist and plays the first song (at the time of playing the first song, control goes to for loop then it goes to yield statement, yield statement is executed then control goes back to user). When user presses the next button (in the code it calls next(next_song) method), it plays the next song from the playlist.

[Conclusion](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s37a)
Python is powerful and easy to learn language. This chapter covered all commonly used topics. You learned the fundamentals of Python, its data type and data type functionality with examples. It also covered the standards of Python code writing and how important it is to follow these standards. Some strong concepts of Python were covered which make Python more usable for projects.

In the next chapter, you will gain the knowledge of object oriented programming language concept with Python. Nowadays, everyone knows about OOPS concept and Python strongly supports and works flexibly with oops concepts.

[Questions](https://tinnakorn.cs.rmu.ac.th/Courses/Tutorial/Python.Django.Designing.Microservices/OEBPS/toc.xhtml#s38a)
What is Python?
How to define local and global variable?
What is the difference between local and global variable?
How to define function?
What is the use of type() method?
What are the available data structures in Python?
What is tuple?
What is dictionary and how to access them?
Can we update dictionary keys? If yes then how?
What is list and give the name of list built-in function?
What is the difference between list and tuple?
What is mutable and immutable?
What is set?
Give the set built-in method name?
What is list comprehension?
How to define list comprehension?
What is iterator?
What is generator?
What is the difference between iterators and generators?
How to define and call the generators?
Give a real life example of generators.