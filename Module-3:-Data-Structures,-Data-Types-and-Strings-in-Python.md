# Data Structures and Data Types
- If you’re learning Python from multiple sources, you might encounter the terms data structures and data types being used interchangeably.
- __Definition:__ Data structure is a general computer science concept. Its definition reads as follows on Wikipedia:
- __Data structure is a data organization, management, and storage format that enables efficient access and modification.__ More precisely, a data structure is a collection of data values, the relationships among them, and the functions or operations that can be applied to the data.
- Whereas Data type is a concept specific to a programming language. In a way, it is a concrete implementation of a data structure in a particular programming language (be it python or any other language).
- **The actual definition of what constitutes a "type" varies among programming languages.** Talking about Python, there are basic data types like int, float, string etc. You can use the built-in types like list, set etc. which we will be covering in this session.
- Calling these data types as data structures won’t be wrong because there is no major difference between the two in Python.
# Data Types in Python
- Before we proceed to discuss what data types in Python are, there are some basic questions that we would discuss. **What is data?**
- Let’s say you are going to meet a friend at her office. When you go to visit her office, the security guard asks you to make an entry in the register before you enter the office. A typical entry register asks for the following information –

| Visitor's name | Visitor's phone number | Visitor's address | Entry time |
| --- | --- | --- | --- | 
| Karen | 32 000 000 | Leuven | 8:30 AM |

- The above information that you just provided is data. \
- We see that the data entry in the previous slide has different varieties:
   * Some are english letters,
   * Some are numerical digits, and
   * There are some special characters, dash (-) and colon ( : ).
   * In this example, our data is divided into 4 categories – name, phone number, address, and time.
   * This **categorization of data**, **based on their characteristic & our need, is called data types.**
​- Some of the data types in python include:
   - Integer: whole numbers, positive or negative numbers. Eg: 100
   - Float: Floating-point numbers are real numbers, rational or irrational. In most cases, this means numbers with decimal fractions. Example: 123.45
   - String: Strings are sequences of characters, or text, enclosed in quotes. Example: "any text", “karen”
- For further reading **:**
   - [operators and data types](https://www.dummies.com/programming/python/python-all-in-one-for-dummies-cheat-sheet/)

- For practice and different data type examples, visit
   - [https://www.w3schools.com/python/python_datatypes.asp](https://www.w3schools.com/python/python_datatypes.asp)

# Getting the Data Type

You can get the data type of any object by using the type( ) function:

- **Numerical Types:** int (integer), float (decimal)
- **Text Type:** str (string)
- **Boolean Type:** bool (True or False)

![type](https://user-images.githubusercontent.com/65155038/156876465-8d6423e3-f0e1-46b6-a0d6-dbb77a927042.png)

# Strings
## Sequence Types
- Sequences allow you to store multiple values in an **organized and efficient way** . 
- There are seven sequence types: strings, Unicode strings, lists, tuples, bytearrays, buffers, and xrange objects. 
- _Nothing to worry looking at this long list, you will get to know it gradually._

## Python Strings
- Strings are sequence of characters. 
- Let us see some examples of String: My name is Rahul, Rahul, Go home. All these are examples of String. 
- In Python, Strings are called str. 
- There is a specific way of defining String in Python – it is defined within single quote (‘) or double quotes (“) or even triple quotes (“‘). 
## Accessing String Elements
- Square brackets can be used to access elements of the string.
- __Remember that the first character has index 0__ .
- Index refers to position of a character in a string. In python index number starts from 0.
- Example: 
```
a = "Hello, World!"
print(a[1])
```

- Will give an output e. Can you understand why?

![pasted image 0](https://user-images.githubusercontent.com/65155038/156876973-0cb6dedc-2c5b-4005-9c4c-04d32b4c7953.png)

- Hope you got the answer to the previous question now!

## String Slicing
- We can also call out a range of characters from the string using string slicing.
- Specify the start index and the end index, separated by a colon, to return a part of the string. Note that the character of the end index is not included.
- Suppose we want to print World from the string “Hello World”. We can do so as below:

![pasted image 0](https://user-images.githubusercontent.com/65155038/156877082-e2670bd7-875c-4f1a-83fe-0f02f0896132.png)

## Negative Indexing
- If we have a long string and we want to pinpoint an item towards the end, we can also count backwards from the end of the string, starting at the index number -1
- Printing ‘r’ from the string :
```
a = "Hello, World!"
print(a[-4])
```
- Get the characters from position -5 to position -1, starting the count from the end of the string: 
```
print(a[-5:-2])
```
- Will give an output :orl

## String Concatenation
- String concatenation means adding strings together.
- Use the + character to add a variable to another variable:
- Example:
​
![concat](https://user-images.githubusercontent.com/65155038/156877159-79a39310-038c-4a0e-95bf-d009e251d694.png)
​
- Another example:
```
x = "Python is "
y = "awesome"
z =  x + y
print(z)
```
- **Output: Python is awesome**

## String Concatenation: Add Space
- We can also add spaces between two strings

![pasted image 0](https://user-images.githubusercontent.com/65155038/156877229-453d532b-7ce7-46c6-a436-f40c47ddcf61.png)

## String Length
- To get the length of a string, use the len( ) function.
- Getting length of the string a :
```
a = "Hello, World!"
print(len(a))
```
- **Output: 13**

## String Methods
- Python has a set of built-in methods that you can use on strings.
- Must learn: Learn about important string methods from the below cheatsheet  
[https://www.codecademy.com/learn/learn-python-3/modules/learn-python3-strings/cheatsheet](https://www.codecademy.com/learn/learn-python-3/modules/learn-python3-strings/cheatsheet)
- Tip: If you are unable to follow, run the code and make out the difference.

