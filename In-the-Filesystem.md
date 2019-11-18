At the moment, everything related to hamstall is stored in `~/.hamstall`. 

This folder contains a `bin` folder for storing programs, and a `database` file for storing hamstall options, installed programs, etc. The database file is kept in JSON.

hamstall also edits the file `~/.bashrc` (or `~/.zshrc` on systems using the zsh shell) to reference `~/.hamstall/.bashrc`, which is used for adding/removing programs from PATH and any binlinks the user may have created with it.

Desktop files are created and removed from `~/.local/share/applications/`.