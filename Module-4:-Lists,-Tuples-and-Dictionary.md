# Introduction & Implementation Of List in Python
- As the name suggests, **List is an ordered sequence of data. In real life, if you could make a list of things that come to your mind** (or event for any specific purpose), it could be something like this 
   - Brush
   - Leuven
   - 48851964400
   - 3.14
   - Mom

- **Well, this is my list. You could make your own list & include whatever you want in it.** So, in my list, I have included what I do early in the morning, the city I live in, my mobile number, the value of pi to two digits, and mom. It has different types of data – strings, float, and integer. 

- **Well, this is the kind of flexibility Python List provides. It can hold different types of data types. Declaring a List is fairly straightforward. You use square bracket ([]) and separate the items by a comma.** Let me write an example - 

```
A = ["Brush", "Leuven", 48851964400, 3.14, "Mom"] 
```

- **Lists are mutable.** Say if you want to change some item on a List, you can do that. For example, if I don’t like  ‘Brush’’, and want to replace this with ‘Morning Walk’, I can do it –

```
A = ["Morning Walk", "Leuven", 48851964400, 3.14, "Mom"] 
```

- Some **essential features** of Python lists are:
   - Collection of values
   - Can be of any data type
   - Can be a combination of different types

**Note:** The tutor in this video used python console. Nothing to worry here, you can use the same code and run it on jupyter notebook too.

[List Tutorial](https://youtu.be/pP91kLR5cnE)

# List Methods
## append()
In Python, you can add values to the end of a list using the .append() method.

![image](https://user-images.githubusercontent.com/65155038/156878842-3b3636e4-acc3-49c3-a86d-5a4dcfecf7d0.png)

## count()
The .count() Python list method searches a list for whatever search term it receives as an argument, then returns the number of matching entries found.

![image](https://user-images.githubusercontent.com/65155038/156878882-1c1d25dc-6f5d-42e4-81b4-f86bd5fbb5e4.png)

## len()
The Python len() function can be used to determine the number of items found in the list it accepts as an argument.

![image](https://user-images.githubusercontent.com/65155038/156878921-845e91e7-f752-4c46-94df-c61212457101.png)

## sort()
The .sort() Python list method will sort the contents of whatever list it is called on. Numerical lists will be sorted in ascending order, and lists of Strings will be sorted into alphabetical order. It modifies the original list, and has no return value. 

![image](https://user-images.githubusercontent.com/65155038/156878953-6f1ca4e6-68bf-476c-8ecd-8a3aedb46d6d.png)

# Introduction & Implementation of Tuple in Python
- Tuple is also an ordered sequence of items as List. Tuple also holds multiple data types.
- The only difference in Tuple & List is that Tuple is immutable; once created it cannot be changed. 
- Creating a tuple is as simple as putting different comma-separated values within round brackets.
- Example
```
A = (‘Brush’, ‘Leuven’, 48851964400, 3.14, ‘Mom’)
```

**Note:** The tutor in this video used python console. Nothing to worry here, you can use the same code and run it on jupyter notebook too.
[Tuple tutorial](https://youtu.be/XQOWZidQSnE)

# Introduction & Implementation of Dictionary in Python
- Dictionary is an unordered collection of key-value pairs.
 
- Real word dictionaries are a good analogy to understand them: they contain a list of items(words), each item has a key(the word) and a value(the word’s meaning).

- It generally is used when we have a huge amount of data.
 
- It is defined within braces with each item being in the form of key: value pair. Syntax 
```
my_dict = {
"key1":"value1",
"key2":"value2",
}
```

## Tutorial on Dictionaries
For the time being ignore the video after 4 minutes and 18 seconds. Don’t worry if you don’t understand stuffs after 4 minutes and 18 seconds. You will learn that soon.

[Dictionary Tutorial](https://youtu.be/ZEZdys-fHDw)

- The keys in a dictionary must always be unique and immutable. This is the reason dictionary keys can be String but not List.

- On the other hand, Values in a dictionary can be of any datatype and can be duplicated

- Dictionary keys are case sensitive, same name but different cases of Key will be treated distinctly.

Example:

![dict](https://user-images.githubusercontent.com/65155038/156879399-3c6bdc13-a8c4-40f2-bb61-2b503c32b47a.png)

