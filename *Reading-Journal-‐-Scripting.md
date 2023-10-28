Command Prompt Overview
-

- The majority of problems a computer faces are software related because even hardware functions require software to run. The command prompt is used to troubleshoot and potentially fix any issue the software may have encountered. It may also be used to operate tools to automate a function or to perform any other function a software program can do within an operating system. 

- You can access command prompt by hitting the windows key and typing “cmd” 

Command Prompt Basics
-

- Drive letters let the user know what partition they are functioning from and the first one to be used is usually the C: drive. 
A command prompt will most likely look like:
    - C:\Windows>
Files can be organized through the command prompt from a selected directory and the starting point is usually the Root Directory (the drive you are accessing). Other files in the root directory are called subdirectories.
- The ‘tree’ command can be used to better observe the directory structure and the subdirectories used to access a file
- The command ‘cd’ (change directory) allows the user to change which file or subdirectory is being accessed for the command prompt. This would look something like:
	- “cd File1\SubFile2” which would output “C:\File1\SubFile2“
- The ‘dir’ command lists all the files and directories from wherever you are at the prompt. 


____________________________________________________________________________


Homework questions and answers for scripting:
-

1. What is a command shell?


Command shell is the text based version of a file manager. It is similar to Windows Explorer and Finder on MacOS


2. What is a script?


A script is a series of commands in a file that automates an action or task. For example, it could be used to delete thousands of files at once without having to do it manually. 


3. What is Powershell?


Windows Powershell is a tool that helps to automate functions or tasks using various scripts and commands. Every command that is typed in a command window can be executed in powershell.


4. What is the RD command and what is it used for?


The RD command is a function used for removing directories or subdirectories. If a file exists in these locations, an error will appear 


5. What is the MD command and what is it used for?


The MD command is used for creating (rather making) directories within the directory structure the user is already in.  


6. What does the del command do? 


The del command is simply one that removes files. It cannot be used to remove a directory. A sample command would look like:
- F:\Classes\CTS1133>del homework1.docx


7. What is the type command and what does it do?


The type command is another helpful tool that displays text (.txt) or batch (.bat) files on screen. A README file will most likely be a part of a software download which can be viewed using the type command. One example of this is:
- type readme.txt | more    (allows viewing the text file called readme.txt one page at a time)


8. What is the attrib command?


The attrib command performs the function of setting, removing, or showing the attribute of a file or a directory. Attributes change how a file or directory is displayed on the screen or what can be done with the file or directory. 


9. What does the xcopy command do and what is its syntax?


This command copies and backs up the directories and files which is very useful for storing and securing data. The syntax looks like:
- xcopy	source    [destination]    [/e]    [/h]


Example: 
- xcopy c:\users\me\Documents\file1\thing.docx d:\file_folder\thing_subdir

    #(note how it takes the file from one directory and backs it up to another specified location)


