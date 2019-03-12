At the moment, everything related to hamstall is stored in ~/.hamstall . 

This folder is broken down into 2 additional folders: bin (for storing programs) and temp (for use during program installation).

hamstall uses the file ~/.hamstall/database for storing a list of installed programs and ~/.hamstall/config for storing configuration information.

hamstall also edits the file ~/.bashrc for PATH, adding to the file and removing the lines it added (even if they change their place in the file) and for creating an alias to let hamstall be run from any directory.