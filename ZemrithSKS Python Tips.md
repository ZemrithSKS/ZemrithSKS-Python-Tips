
The command print followed by an open bracket and quotation marks is to make it possible to write some text of your choice, in between the quotation marks, you write what you want the text to be after you run it in a terminal. print("")

print("Hello World, This Script Is Written By ZemrithSKS")


To get a bit more complex and write a paragraph, you don't want what's in the brackets to be too long, because of readability, but instead press enter after your command after the close bracket. Then use the same command you used with different text in the quotation marks. 

Here's an example, with the command you already wrote.

print("Hello World, This Script Is Written By ZemrithSKS")
print("I think coding is fun, and if you copy and paste this,")
print("hopefully you will too, it seems complex, but it isn't.")
print("Now, remember to copy and paste, and run it in your terminal.")



The previous set of code, you can make it a function, and reuse it when necessary.

You can make some thing as a function by using the "def" command, and then after the name of what you want to call something followed by "()": But don't use quotation marks on "def" and "():" Press enter. 

For what the information you want to write, press Tab, then write your code, to keep things easy use print("Hello World, This Script is Written By ZemrithSKS") You can copy and paste code you've written, or practice yourself once you memorise it, but that needs rest to learn.

Then write without pressing Tab what you names the code, use lowercase letters, and make you you add "()" Without quotation marks and a colon. So it looks like this:

def teaching_function_1():
	print("Hello World, This Script is Written By ZemrithSKS")

teaching_function_1()


After a line of code you can use "#" and add notes, this only you can see if you wrote the code to help you learn, but you can not add it if you don't want anyone who sees your code to code.

A more complex function using the command print will be a paragraph try: 

def teaching_function_2():
	print("Hello World, This Script Is Written By ZemrithSKS")
	print("I think coding is fun, and if you copy and paste this,")
	print("hopefully you will too, it seems complex, but it isn't.")
	print("Now, remember to copy and paste, and run it in your terminal.")

teaching_function_2()


Now to get a bit further in functions, try use both functions so far mentioned, you can just copy and paste the teaching_function_1 and teaching_function_2, but it's best to use a separate file, make sure you do this when learning and organise your files:

def teaching_function_1():
	print("Hello World, This Script is Written By ZemrithSKS")

teaching_function_1()

def teaching_function_2():
	print("Hello World, This Script Is Written By ZemrithSKS")
	print("I think coding is fun, and if you copy and paste this,")
	print("hopefully you will too, it seems complex, but it isn't.")
	print("Now, remember to copy and paste, and run it in your terminal.")

teaching_function_2()

Now to combine the function you can copy and paste what you said, or change it into a new function. We'll call it combined_function_1, it includes what's is in teaching_function_1 and teaching_function_2 by adding a print of teaching_function_1 to teaching_function_2

def combined_function_1():
	print("Hello World, This Script Is Written By ZemrithSKS")
	print("Hello World, This Script Is Written By ZemrithSKS")
	print("I think coding is fun, and if you copy and paste this,")
	print("hopefully you will too, it seems complex, but it isn't.")
	print("Now, remember to copy and paste, and run it in your terminal.")

combined_function_1()

Now with this it's possible to work with other students, and make a function or just a print at first off different things to write, and so you know who added what, add a #.

def teaching_collaborate():
	print("Hello World, This Script Is Written By ZemrithSKS") # I wrote this myself, write your own name
	print("Hello World, This Script Is Written By ZemrithSKS") # I wrote this myself, write your own name
	print("I think coding is fun, and if you copy and paste this,") # I wrote this myself, write your own name
	print("hopefully you will too, it seems complex, but it isn't.") # I wrote this myself, write your own name
	print("Now, remember to copy and paste, and run it in your terminal.") # I wrote this myself, write your own name

teaching_collaborate()