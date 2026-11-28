Project overview of Assignment 2 Operating system
this assignmnet contains the C examples, and making a new process with fork()
the assignments want me to add more than one file and linking them together
cheking shared libraries with ldd, and building programs with Makefile.
first i made file named process_creation.c: the program calls fork() to create a new process.when fork() succeeds,both the parent and child processes contine running from that point.
in the child process,fork() returns 0and getpid() prints the child process ID. in the parent process<fork() returns a positive PID and getpid() prints the parents process ID.
second i made file1.c and file2.c
file1.c defines the function hello() and uses printf from stdio.h to print a message. file2.c declares void hello() and calls it inside main().
 Splitting the code across two files shows how separate C source files can be compiled and linked into one executable named output_program.
third i made simple_program.c 
This program includes stdio.h and prints "This is a simple program." from main(). After compiling it with gcc, running ldd simple_program shows the shared libraries the executable depends on.
fourth answers.txt: Has my written answers explaining the Lab 5 code examples
what the linker does, and what the loader does.
Sfifth Makefile: Lets you build (make), run (make run), and clean up (make clean) the programs with simple commands.
last LICENSE: An open-source license (like MIT) for the project.



