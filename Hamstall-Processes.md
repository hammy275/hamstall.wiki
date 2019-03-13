What hamstall does when installing a program:

1. Remove and re-create the directory ~/.hamstall/temp
2. Extract the archive to ~/.hamstall/temp
3. Creates directory for program in ~/.hamstall/bin
4. Moves the contents of ~/.hamstall/temp/NameOfArchive (or ~/.hamstall/temp/NameOfArchive/NameOfArchive if it exists) to ~/.hamstall/bin/NameOfArchive (note that NameOfArchive does not include its extension)
5. Add program to list of programs in ~/.hamstall/database
6. Add the line `export PATH=$PATH:~/.hamstall/bin/NameofArchive` to ~/.bashrc.

What hamstall does when uninstalling a program:

1. Remove the program directory
2. Remove the program from ~/.hamstall/database 
3. Remove the PATH line for the program (see step 6 of program installation) from ~/.bashrc

What hamstall does when listing programs:

1. Open the file located at ~/.hamstall/database and print each line in it.

What hamstall does when removing itself:

1. Remove each program from PATH like as done in step 3 of removal of a program. This step does not remove the program itself.
2. Remove the ~/.hamstall directory. This includes all programs installed with hamstall.