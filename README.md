Assignment Prompt:

Step 1: Redirection commands
Practice following steps:

Navigation goal	Command to type
Navigate to home directory	cd ~
Create an empty file	touch test1.txt
Redirect ls command output to that file	ls > test1.txt
Display content of test1.txt	cat test1.txt
Create another file with "Hello World!"	echo "Hello World!"> test2.txt
Display content of test2.txt file	cat test2.txt
Redirect test2.txt content to test1.txt	cat test2.txt > test1.txt
Display test1.txt content	cat test1.txt
Step 2: Redirection and Pipe Investigation
Record all the results to into your answer documents with screen shots.

Investigate the output for each steps.

Answer these questions:

(1) What do you notice after the last redirection?

(2) Do you see old content of test1.txt now? Why not?

Two important things to note:

If you redirect to a file that does not exist, that file will be created.
If you redirect to a file that already exists, the contents of that file will be overwritten.
You can use the append operator (>>) to append the output of command to the end of an existing file rather than overwrite the contents of that file. 

Answer these questions:

(3)  Try the above steps with append operator and answer the following question:

(4)  What happens when you append? Is the old content overwritten or is it appended?

 

Not only can we redirect the output of a program to a file, we can also have a program receive its input from a file. This operation is done with the < operator.

For example try following steps:

 

Navigation goal	Command to type
create test3.txt file	touch test3.txt
Write content to test3.txt	echo "My project1" > test3.txt
create and display test4.txt	cat < test3.txt > test4.txt
Record all the results to into your answer documents with screen shots.

Investigate the output for each steps.

Answer these questions:

(5) What do you notice after the last redirection?

(6) What is the content of test4.txt? 

Step 3: Learning Goals
In general, all Linux processes can perform input/output operations through, at least, the keyboard and the screen. More specifically, there are three ‘input/output streams’: standard input (or stdin), standard output (or stdout), and standard error (or stderr).

The content in test4.txt simply reads information from stdin and writes it back out to stdout. The redirection operators change the bindings of these streams from the keyboard and/or screen to files. 

Step 4: Piping Operator 
In addition to the ability to direct output to and receive input from files, Linux provides a very powerful capability called piping. Piping allows one program to receive as input the output of another program, like so:

$ my_prog1 | my_prog2

In this example, the output of my_prog1 is used as the input of my_prog2. Or to put it more technically, the stdout of my_prog1 is connected to the stdin of my_prog2.

Let us learn with a real world example. Use the following steps:

Navigation goal	Command to type
Consider the man command we learn with -k option 	man -k "create directory"
Notice the output : create directory: nothing appropriate	
Consider another man command	man -k "directory"
Notice the output: some irrelevant output	
 

As you notice, the above two options are not particularly helpful. However, with piping, you can combine man -k with a powerful command line utility called grep (see man pages) to find what we need:

Navigation goal	Command to type
Consider this command	man -k "directory" | grep "create"
Investigate the output for each steps.

Answer these questions:

(7) What do you notice after the last command?

(8) Did you see relevant result? 

(9) Briefly describe what grep command does?


