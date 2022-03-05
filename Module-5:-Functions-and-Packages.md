# Functions
- This something we have been indirectly using since the first module.
- print( ) and input( ) are some functions that you’ve already used. And these are inbuilt functions. 
```
print ("hello world")
input ("enter your age")
```
- If you want, you can even create your own function to get some desired output.
- Let’s learn some in-built functions in the video mentioned below.

[Functions Tutorial](https://youtu.be/7rjJrQy9gi4)

## Examples of in-built functions

![image (6)](https://user-images.githubusercontent.com/65155038/156879730-397608f7-661f-4a74-9066-e28fd6dcac48.png)

# sum() and round() functions
## round()
- Round function in python rounds off the decimal value of a number to its nearest integer. For example: 
```
round(65.66) = 66
```
- In addition, one can give an input of the specified number of decimals the number should be rounded off to, For example: 
```
round(65.66, 1) = 65.7
```
- It's syntax is: round(number, ndigits), where; __number__ - the number to be rounded, __ndigits__ - number up to which the given number is rounded; defaults to 0

## sum()

You can perform the addition of a collection of numbers using the sum() function in Python.

![sum](https://user-images.githubusercontent.com/65155038/156879989-0b78e8e4-dc04-480a-91be-5c2fec6f52d4.png)

sum function

# Define Functions
- In Python a function is defined using the __def keyword__.
- In the next tutorial, we will be learning:
   - How to write a function
   - How to call a function - Of course, if we have created a function, we need to use it somewhere by calling it right? ;)
   - We will also learn how to write a function that would convert bitcoin into USD :P

- Note: The tutor used some other user-friendly local python ide (similar to  Colab or jupyter notebook), so don’t press the panic button looking at the new coding interface.  You can comfortably run the same code on collab/jupyter notebook (or any python environment) and it will work.

[Functions Tutorial](https://youtu.be/j2xhtI0WTew)

# Methods
- In Python, everything is an object (be it a list, string etc). 

- A method in Python is somewhat similar to function the only difference is that a method is dependent on the object while a function is independent of the object.

- Can you recall we had used a function len() in the earlier modules? Well, this is a function. len() can be used on list, tuple, strings, dictionaries, etc. to get the number of elements in them. While append() is a method that is associated with list only. You cannot use append() method on any of tuple, strings or dictionaries. This append() is associated with list data type only.

- Objects have various methods associated with it (depending on type of the object)

![method](https://user-images.githubusercontent.com/65155038/156880288-ae6c03fa-389e-4241-a3ec-07bfea285ff0.png)

# Functions and Methods: Are they Same?
- You might have a question bugging you: “Why on Earth do we have both functions and methods, when they practically do the same thing?”\
- Firstly, start with the obvious. There is a clear difference in the syntax:
   - A function looks like this: 
```
function(something)
```
   - And a method looks like this: 
```
something.method()
```

A method always belongs to an object (e.g. in the x.index(2) method .index() needed the x object to be applicable), while a function doesn’t necessarily.

- All methods are functions, but not all functions are methods!
If this makes no sense to you (yet), don’t you worry. I promise, the idea will grow on you as you use Python more and more – especially when you start to define your own functions and methods.\