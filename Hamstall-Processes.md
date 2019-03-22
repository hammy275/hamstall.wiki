What hamstall does when installing a program:

1. Remove and re-create the directory ~/.hamstall/temp
2. Extract the archive to ~/.hamstall/temp
3. Creates directory for program in ~/.hamstall/bin
4. Moves the contents of ~/.hamstall/temp/NameOfArchive (or ~/.hamstall/temp/NameOfArchive/NameOfArchive if it exists) to ~/.hamstall/bin/NameOfArchive (note that NameOfArchive does not include its extension)
5. Add program to list of programs in ~/.hamstall/database
6. Add the line `export PATH=$PATH:~/.hamstall/bin/NameofArchive` to ~/.hamstall/.bashrc (if the user wants to)
7. Adds for each user specified program: `alias NameChosenByUser='cd ~/.hamstall/bin/NameofArchive/ && ./NameChosenByUser' to ~/.hamstall/.bashrc`

What hamstall does when uninstalling a program:

1. Remove the program directory
2. Remove the program from ~/.hamstall/database 
3. Remove all lines containing the program name with spaces on each side from ~/.hamstall/.bashrc (If you were uninstalling "adb" any lines containing " adb " (without quotes) would be removed)

What hamstall does when listing programs:

1. Open the file located at ~/.hamstall/database and print each line in it.

What hamstall does when removing itself:

1. Remove its line from ~/.bashrc that points to source-ing ~/.hamstall/.bashrc
2. Remove the ~/.hamstall directory. This includes all programs installed with hamstall, the database of installed programs, and the PATH and alias changes hamstall makes.

What hamstall does during first time setup:

1. Create the directories ~/.hamstall, ~/.hamstall/temp, and ~/.hamstall/bin
2. Create the files ~/.hamstall/database, ~/.hamstall/config, and ~/.hamstall/bin
3. Create a default config in ~/.hamstall/config
4. Copy the hamstall Python file to ~/.hamstall/
5. Copy version file to ~/.hamstall/
6. Add the line `source ~/.hamstall/.bashrc` to ~/.bashrc and adds an alias for hamstall to ~/.hamstall/.bashrc