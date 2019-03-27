At the moment, everything related to hamstall is stored in ~/.hamstall . 

This folder is broken down into 2 additional folders: bin (for storing programs) and temp (for use during program installation).

hamstall uses the file ~/.hamstall/database for storing a list of installed programs and ~/.hamstall/config for storing configuration information.

hamstall also edits the file ~/.bashrc to reference ~/.hamstall/.bashrc, which is used for adding/removing programs from PATH and any binlinks the user may have created with it.