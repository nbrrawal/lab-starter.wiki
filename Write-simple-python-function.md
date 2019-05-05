1. Simple function example

Syntax for python function is as follows:

      def function_name():
          function code goes here...

and you can call a function using the function name and add a parenthesis to it.

Code:
def print_hello():
    print('Hello from print_hello function')
  
How to call above python function:<br>
   print_hello()

Output would look like this:
     Hello from print_hello function

2. passing arguments to a function
We can modify above function to allow string arguments:

   def print_hello(strName):
       print('Hello ', strName )

call this function
   print_hello("Mike")

and Output would look like this:<br>
   `Hello Mike`

Important:
While writing python functions, loops, if else statements always keep a check on indentation. Python is very strict in terms of keeping indentation.