Welcome to the VHDL coding style wiki!
# Why should you be interested?
* Be kind to your future self!
One day you will need to open an old code and use it, remember do to something or one of punch of other reasons in the end you will do and when you do you will hate that old foul who didn't prepare for this day.
* Be kind to others!
We all worked in teams. we all suffered from code integration or solving conflicts. don't make the process harder on others than it already is.
* Who doesn't like elegant code!!

# Important Notes
* VHDL has a lot of style guides because simply it is not a matter right or wrong there is no **"Convention"** just people try to make their code look nice and be readable.
* What we will try here is present the options and give a general guide lines to follow. You have to choose what do you think will work with you the most important this is to be **Consistent** in your code.

# What we will talk about?
* What your project should looks like
* What your source code files should look like
* Naming conventions

# What your project should looks like
The project's structure can help you organize your work, your thoughts and even help your collaboration with others.
One suggested structure which is used in some sense in almost every software framework around.  
.\
|-- Src\
|&nbsp;&nbsp;&nbsp;&nbsp;|-- source_code_files.vhd\
|-- Test\
|&nbsp;&nbsp;&nbsp;&nbsp;|-- test_benches.vhd\
|&nbsp;&nbsp;&nbsp;&nbsp;|-- do_files.do\
|-- Resources\
|&nbsp;&nbsp;&nbsp;&nbsp;|-- files used by the project like RAM initialization files\
|&nbsp;&nbsp;&nbsp;&nbsp;|-- documents needed by the project\

This kind of structure will help you organize your data very nicely.

# What your source code files should look like
## File Header
* Header comment should contains any information the reader must know about this file
** Name of the developer
** Contact information (Email) of the developer
** The project or assignment goal e.g. Apertus task 1, PWM Chip using I2C interface
* License
** Even if you added a LICENSE file to your project you should include copyright comment in the header of the source file e.g. [Apache 2.0 license header](https://www.apache.org/legal/src-headers.html)
 
