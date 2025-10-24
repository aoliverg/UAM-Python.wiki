# 2\. Basic elements of the Python programming language

## 2.1. Basic types, operations, and type conversion

### 2.1.a. Basic types

A very important concept in computer science is that of a variable, which is a symbolic name associated with a value that can change. For example, if in Python we write:

a=3

we are assigning the value 3 to the variable a. The data that variables can store can be of different types: numbers, strings, logical values, etc. Although it is not necessary to declare what type of data a variable stores (remember that Python has *dynamic typing*), once we assign a value to a certain variable, it will automatically have a certain type that will be maintained during the execution of the program, unless we later assign a value of another type to this same variable.

The main types in Python are the following:

  - Boolean values that can take the values True or False.
  - Numbers that can be integers (1 and 2), floating-point (floats) (1.1 and 1.2), or complex (3j+2)
  - Strings are sequences of Unicode characters ("my name is Antoni" or "Меня зовут Антон")
  - Lists are ordered sequences of values (["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"].
  - Sets are an unordered collection of values. The previous example of the list would work, but keeping in mind that they would not have a specific order
  - Dictionaries are an unordered collection of key-value pairs. For example age["Paula"]=27; age["Joan"]=15; age[Pau]=32, which could also be represented as age={'Joan': 15, 'Paula': 27, 'Pau': 32}

The `type` function returns the type of an object.

```python
a=True
print(a)
print(type(a))
```

Notice that `type` returns the type of the variable. Since in Python 3 everything is a class, it tells us class

```python
a=3
print(type(a))
```

Notice that we have used the variable a again for other types and that the type of the variable has been changed dynamically.

```python
a=1.1
print(type(a))
```

```python
a=3j+2
print(type(a))
```

```python
a="my name is Antoni"
print(type(a))
```

```python
a="Меня зовут Антон"
print(type(a))
```

```python
a=["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
print(type(a))
print("We write the whole list:")
print(a)
print("The first position is 0:")
print(a[0]) #the first position is 0
print("The second position is 1:")
print(a[1]) #and the second is 1
print("The last position is 6, since we have 7 elements:")
print(a[6]) #the last position is 6, since we have 7 elements
print("We can also access the last position with the index -1:")
print(a[-1]) #we can also access the last position with the index -1
print("If we try to access a non-existent position, an error occurs:")
print(a[7]) #if we try to access a non-existent position, an error occurs
```

Now we will convert the list a into a set.

```python
a=["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
a=set(a)
print(type(a))
print(a)
```

Notice that when passing to a set, the order has been lost. Also, if we try to access a specific position, an error occurs:

```python
a=["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
a=set(a)
print(a[10])
```

Now we will learn to work with dictionaries:

```python
age={} #to start working with a dictionary, we first declare it
print(type(age)) #we can see the variable type
#we can assign values
age["Paula"]=27
age["Juan"]=15
age["Pablo"]=32
#we can write the entire dictionary by doing
print(age)
#or access a specific value by doing:
print(age["Paula"])
#if we try to request the value for a non-existent key, an error occurs:
print(age["Antoni"])
```

Now we know the main types in Python. Each of these types will have a series of possible operations associated with them, but we will explain them as we need them in the rest of the sections.

## 2.2. Flow control

### 2.2.a. Introduction

Programs are not always a sequence of instructions that are executed one after the other. Often there are parts of the code that are only executed if a certain condition is met. There may also be instructions that are executed repeatedly until a certain condition is met. In this section, we will see the instructions that allow us to have control over the execution flow of the program.

A very important aspect to take into account is that the blocks of instructions that depend on a flow control statement are marked by indenting the text, that is, leaving a specific number of spaces in front of the instructions that depend on the flow control statement. It is very important that the number of spaces is the same throughout the program (usually 4 spaces). This number of spaces can also be replaced by a tab. Let's take an example:

```python
a=3
if a<5:
    print("Less than 5")
else:
    print("Greater than or equal to 5")
```

In this case, the number of spaces before the print statements is 4. This number of spaces will have to be maintained throughout the program file. Since you will download some of the programs from our website and you will have to make modifications, it is important that we agree on what the indentation should be in our programs. I suggest 4 spaces. To do this, in any text editor you will have to type 4 consecutive spaces or configure the tab key to write 4 spaces instead of a tab.

### 2.2.b. Conditional statements: if, if...elif, if...elif...else

The `if` statement allows us to indicate a condition and can be completed with `elif` (else if) and `else`. A complete example would be:

```python
tag="N"
if tag=="N":
    print("Noun")
elif tag=="V":
    print("Verb")
elif tag=="A":
    print("Adjective")
elif tag=="R":
    print("Adverb")
else:
    print("Other")
```

If the condition only affects one instruction, it is not necessary to start a new line and it can be written much more compactly as:

```python
tag="N"
if tag=="N":  print("Noun")
elif tag=="V": print("Verb")
elif tag=="A": print("Adjective")
elif tag=="R": print("Adverb")
else: print("Other")
```

## 2.3. Working with files

### 2.3.a. Introduction

Very often the information that our programs will process will be stored in files. When we process texts, it will be necessary to open them, read their data to process them, and close them. In this section, we will see the basic instructions necessary to perform the most common operations with text files.

Since text files can be in different character encodings, from the beginning we will get used to working with the codecs module, which makes it very easy to work with character encodings.

### 2.3.b. Opening and reading a text file

To open a text file in read mode we will have to load the codecs module and open the file as follows:

```
import codecs
input_file=codecs.open("file1.txt","r",encoding="utf-8")
```

Notice that we have specified the read mode ("r") and that the file is Unicode utf-8 ("utf-8"). Files can be opened in the following modes:

  - r: read
  - w: write
  - a: to append data to the end of the file
  - r+: for both reading and writing

In input\_file we now have a file-type object that has three main methods for reading the contents of the file:

  - `read()`: reads the entire file
  - `readline()`: reads one line
  - `readlines()`: reads all lines

We are going to practice everything related to reading files. You can download a file called [[file.txt](https://github.com/aoliverg/UAM-Python/blob/main/1-Introduction/file.txt)](https://github.com/aoliverg/UAM-Python/blob/main/1-Introduction/file.txt) which is encoded in Unicode utf-8:

```
This is the first line.
This is the second line.
This is the third line.
Это четвертая строка.
これは、5行目です。
```

In the interactive interpreter we can try the different options. First we import codecs and open the file in read mode. Remember that if you are not in the directory where the file.txt file is located, you will have to indicate the full path to the file.

```
import codecs
input_file=codecs.open("file.txt","r",encoding="utf-8")
```

The first option we have is to use `read()` which will read the entire file and put it into a string. Let's check it:
(to use the following code you need to have the file "file.txt", which you can download from the web, in the same directory as this notebook "cap2.ipynb". If you work with Google Colab, you can upload the file by running the following code:)

```python
#ATTENTION: RUN THIS CELL ONLY IF YOU ARE WORKING IN GOOGLE COLAB.
#It will ask you to select the file.txt from your computer and upload it to the Google Colab environment.
from google.colab import files
uploaded = files.upload()
```

```python
import codecs
input_file=codecs.open("file.txt","r",encoding="utf-8")
content=input_file.read()
print(content)
```

We still have some other options for reading text files:

Simply iterate over the file object itself:

```python
import codecs
input_file=codecs.open("file.txt","r",encoding="utf-8")
for line in input_file:
    line=line.rstrip()
    print(line)
```

Convert the file object to a list:

```python
import codecs
input_file=codecs.open("file.txt","r",encoding="utf-8")
lines=list(input_file)
print(lines)
```

### 2.3.c. Writing to files

To write information to a file, you simply have to use `write()`.

```python
import codecs
output_file=codecs.open("output.txt","w",encoding="utf-8")
output_file.write("We write a string of text.\n")
output_file.close() #it is a good practice to close files once we finish working with them. It is not essential, however.
```

If you open the output.txt file (which will be in the same directory as this notebook "cap2.ipynb") you will see that it contains:

We write a string of text.

Note that we have also manually added a line break ("\\n") at the end of the file.

## 2.4. Errors and exceptions

### 2.4.1. Introduction

When we program, we will surely make mistakes and even correctly programmed programs can produce errors under certain circumstances. We can distinguish two main types of errors: syntax errors and exceptions.

Syntax errors occur because the code contains some type of error and the interpreter detects it and gives an error message. Below we see an example:

```python
print("Hello)
```

Notice that the closing quotation mark of Hello is missing and that is why the interpreter warns of this error. The error message provided by the interpreter is of great importance to correct the error: it indicates the line where the error occurs and some type of explanation of the error. It should be taken into account, however, that the error may be in a line prior to the one indicated by the interpreter.

Below we show an example of an exception:

```python
a=input("Enter a number ")
b=input("Enter another number ")
c=float(a)/float(b)
print("The division is ",c)
```

This program works perfectly in many cases, but there are some cases in which an error occurs (try it by running the previous program with the "play" icon, and entering the following cases):

  * For example, for a=2 and b=3 it works perfectly.
  * But if in the first number, for example, we enter a non-numeric value, an exception occurs.
  * It also occurs if the second number is 0

To avoid these errors we can write additional code so that we control the possible causes of error, such as in the following program.

```python
a=input("Enter a number ")
b=input("Enter another number ")
if a.isnumeric() and b.isnumeric() and not b=="0":
    c=float(a)/float(b)
    print("The division is ",c)
else:
    print("The numbers you have entered are not correct")
```

Try this program and you will see that it works quite well but that it only admits integers, since the `isnumeric()` method only verifies if all the characters contained in the string are numbers. In the next section we present a much more effective way to control the possible errors that can occur in a program.

### 2.4.2. try...except

With `try...except` we can control the exceptions that occur in a program. Let's look at the following program to see how we can control errors in this way.

```python
a=input("Enter a number ")
b=input("Enter another number ")
try:
    c=float(a)/float(b)
    print("The division is ",c)
except:
    print("The numbers you have entered are not correct")
```

We can have it show us the error message that occurs by importing the `sys` module and modifying the last line:

```python
import sys
a=input("Enter a number ")
b=input("Enter another number ")
try:
    c=float(a)/float(b)
    print("The division is ",c)
except:
    print("The numbers you have entered are not correct",sys.exc_info()[0])
```