hamstall's feature set can be broken down into three categories: program installations, program configuration, and hamstall configuration. These are all documented below.

## Program Installations

**NOTE:** The below command line options are shown for CLI usage of hamstall. All usage of hamstall below is achievable from the GUI without needing to specify command line options.

Programs can be installed from archives with `hamstall -i path/to/archive` or `hamstall --install path/to/archive`
Programs can be installed from directories with `hamstall -d path/to/dir` or `hamstall --dirinstall path/to/dir`
Programs can be installed from git repositories with `hamstall -g https://example.com/repo.git` or `hamstall --gitinstall https://example.com/repo.git`.

Any program can be uninstalled with `hamstall -r program_name` or `hamstall --remove program_name`

Programs can be listed with `hamstall -l` or `hamstall --list`

## Program Configuration

Once a program is installed, it can be managed in many, many different ways.
`hamstall -m program_name` or `hamstall --manage program_name` can be used to manage programs installed through hamstall.

### Management Options
Running the command above (or choosing to manage a program from the GUI), will bring you to a wizard to select how you would like to manage said program. As of v1.3.0, these options include:
* Binlink creation (see the [Binlink page of the wiki](https://github.com/hammy3502/hamstall/wiki/What's-a-Binlink%3F) for more information.
* Adding the program's directory to PATH
* Renaming a program
* Uninstalling a program
* Removal of binlinks and any PATH entries for a program
* Creation and removal of .desktop files for a program
* The ability to launch a shell inside of the directory of the program
* The creation of upgrade scripts for programs. Upgrade scripts are scripts run when you tell hamstall to upgrade the install program. It will automatically run in the program's directory after updating the program through git (if it was installed through git), or it will just run the script if it wasn't installed with git.
* The ability to upgrade an individual program.

`hamstall -q` or `hamstall --upgrade-programs` can be used to upgrade all installed programs that have the capability to be upgraded.

## hamstall Configuration

If hamstall crashes, `hamstall -k` or `hamstall --remove-lock` can be used to remove the lock hamstall places to make sure multiple instances don't run at the same time.

If you would like to enable/disable verbose output, `hamstall -v` or `hamstall --verbose` can be used.

If you would like to update hamstall itself, `hamstall -u` or `hamstall --update` can be used.

`hamstall -c` or `hamstall --configure` can be used to open a wizard to configure hamstall.

### Configuration options
* Toggle hamstall's ability to automatically check for and perform upgrades when run
* Enable/disable verbose output
* Change whether to use the "master" branch (more stable) or the "beta" branch (features much sooner but less stable) of hamstall.
* Change between CLI and GUI mode