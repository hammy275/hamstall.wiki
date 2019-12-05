Assuming you already have hamstall installed, these following commands will actually let you use hamstall!

`hamstall -i` or `hamstall --install`: Installs an archive onto your system.
Ex. `hamstall -i ~/archive.tar.gz`

`hamstall -d` or `hamstall --dirinstall`: Installs a directory onto your system.
Ex. `hamstall -d ~/MyProgram/`

`hamstall -g` or `hamstall --gitinstall`: Installs a remote git repository onto your system. Ex. `hamstall -g https://github.com/hammy3502/scrcpy-gui.git`

`hamstall -r` or `hamstall --remove`: Removes an installed program from your system.
Ex. `hamstall -r archive`

`hamstall -l` or `hamstall --list`: Lists all installed programs.
Ex. `hamstall -l`

`hamstall -f` or `hamstall --first`: Runs first time setup.
Ex. `hamstall -f`

`hamstall -e` or `hamstall --erase`: Erases hamstall from your system along with any installed programs.
Ex. `hamstall -e`

`hamstall -v` or `hamstall --verbose`: Enables/disables verbose mode.
Ex. `hamstall -v`

`hamstall -u` or `hamstall --update`: Updates hamstall to the latest version.
Ex. `hamstall -u`

`hamstall -m` or `hamstall --manage`: Allows you to add a program to PATH, create binlinks, create and remove .desktop files, remove all binlinks and PATHs, or remove a program.
Ex. `hamstall -m my_program`

`hamstall -k` or `hamstall --remove-lock`: Removes lock that hamstall places when in use (should only be used if hamstall crashes).

`hamstall -c` or `hamstall --configure`: Allows you to configure hamstall.