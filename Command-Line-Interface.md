Being comfortable with the command line can often be an essential skill when working in the developer world. It is not only easier to develop an application with out a graphical display, but it will often run faster without the overhead of creating the display needed for the user while the program is running. 

Along with these bonuses, programs can much more easily interact with programs on the command line than trying to emulate a human mouse click, thus it makes using the cli program in other programs much easier as well (On all OS's there are even "scripting languages" that are based solely off of turning a set of command line calls in to a program of their own).

# Different OS's, different CLI's

One thing to note is that, while many of the concepts will be the same, the programs and cli tools on every OS may be different just like the gui's will differ. We will cover common commands and their differences on both windows and linux/macOS(macOS is based on linux and as such will run these same commands unless otherwise noted).

# Setting up the CLI

## Linux/MacOS

No specific set up is needed, your default terminal will be easy to use and set up as the bash terminal. You can find it by searching for 'terminal' in your programs.

## Windows

On windows it is important to note a few things about your cli tools:

- You have two different tools that offer a terminal, cmd and powershell.
  - Powershell is the more modern of the two and should be the preferred option unless the command is specific to cmd
- Microsoft has created a new program for the cli that is not installed by default. You can find it on the microsoft store named [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab)
  - You can then open it by searching for the "terminal" program on your system
  - It will by default open a tab with powershell running and you can open more within the program.
- If a program requires administrator privileges (e.g. installing a program to the system) you will have to open a new copy of the terminal by right clicking it and selecting "Open as Administrator" in order to run the command

# Terminal vs Shell

There is a difference between the "shell" and the "terminal" program itself. A terminal (such as windows terminal or the terminal program on linux/mac) is just a program that handles communications and text input, it does not actually interface with the underlying os or execute commands itself. Shell programs are what take the input, process it, and return output to the user different shells will take in commands in different ways. On linux and mac the common shell run by terminal programs is called bash (Bourne Again Shell), on windows this is the powershell or cmd programs. This is why the windows terminal can run powershell in each new tab, each one is a separate running instance of the powershell cli program. For windows, we will always be speaking about commands that can be run in powershell in this tutorial going forward. Many will not work if you decide to open a cmd prompt instead.

# Current Working Directory

A fundamental thing to understand about the cli is that you start in and run programs from a "working directory" consider this your current location inside of your own file system. Using the cli often involves moving around in and manipulating your file system using common programs. Your cli will always display a small prompt before your cursor for input the last part of this prompt will display the name of the current directory you are in in your system. On linux this looks like:

```bash
[mfallon@localhost ~]$
```

The `~` (tilde) symbol in this is a special symbol that corresponds to your **home directory** (This will be the root folder for your user on your system). When inputting commands, typing `.` also serves as a quick shorthand for the current directory you are in and `..` is a link to the parent folder of this one. 

Open your terminal and we will try some basic commands.

## Looking at a directory

**Commands** are a program whose name can be called from the cli. They are the first word you input, and are separated from any options or arguments to the command by a space between each one and run by pressing enter after the full command is input. 

 On any OS, the command `ls` will **list** out the "visible" contents of the current directory you're in. After opening the terminal, run ls and you will see a list of all of your files print below the command like this on linux, give it a try:

```bash
[mfallon@localhost ~]$ ls
 access_token                 johnfallonsite
 ace-milwaukee-mysql          Music
 anaconda3                   'New document 1.2020_03_16_09_09_55.1.svg'
 autosave.xmi                'New document 2.2020_03_16_09_09_55.0.svg'
 canvas-analytics             OneDrive
 CLionProjects                opt
 curl_canvas                  out.json
 Desktop                      Pictures
 Development                  Postman
 Documents                    Public
 Downloads                    Templates
 Dropbox                      tmp
 IdeaProjects                 Untitled.CpBIrF
 Indoor-Navigation-Vue.wiki   Untitled.SqGXZs
 iwc.txt                      Videos
```

 For convenient viewing, operating systems have defined patterns for files to make some hidden by default. To show these files you will have to provide **flags** or **options** to the ls command. In general, these will modify how the program acts but not what it acts upon like **arguments** will, which we will discuss later on.  

**Flags** come after a command are preceded by a character to show they are options. Often one or two '-'s are used (Often pronounced as 'dash' or sometimes 'tack' due to a carryover of an old military term). 

The way options are written and files are hidden will differ between OS's as described here.

### Linux/Mac

On linux/mac putting a dot at the beginning of a file or directory will make it **hidden** by default, this is why you will see files like .gitignore or .env in the future which are important when you first set up a directory but can be hidden otherwise. 

It is common practice that options that are a full word have two -'s (--help) or one - for one letter option shortcuts (-h). With ls you can use the `-a` or `--all` option after ls to show all files including hidden ones like this:

```bash
[mfallon@localhost ~]$ ls -a
 .                            .jdks
 ..                           johnfallonsite
 access_token                 .jupyter
 ace-milwaukee-mysql          .lesshst
 .anaconda                    .lmmsrc.xml
 anaconda3                    .local
 .android                     .m2
 .angular-config.json         .mozilla
 .atlauncher                  Music
 autosave.xmi                 .mysql
 .bash_history                .mysql_history
 .bash_logout                'New document 1.2020_03_16_09_09_55.1.svg'
 .bash_profile               'New document 2.2020_03_16_09_09_55.0.svg'
 .bashrc                      .npm
 ...
```

I've shortened the output, but you can see a lot more files are displayed from the same folder as before.

### Windows

On windows, files are marked in the system as hidden and will then be hidden in the file explorer and terminal by default.

The way to denote **options** varies per command. Many system commands like ls will use one - or one / to denote them whether they are a full word or a shortened alias, on Powershell it is usually one - for all options, and then other programs you install will use - for shortened options and -- for full word options, like with linux for consistency.

The option `-Force` will cause ls to show all files in a directory.

## Changing directory

The command for changing the directory you're in is `cd` this command is run with an **argument**. Unlike options, the **argument** to a command or to another option does not need a special character to signal it. Think of an argument as the main option or choice to give to a command. If an option needs you to specify something it will take the next input after a space to mean that specification. Likewise, after all options are entered the next input is the argument for the whole command. 

### Path

For cd, this argument is the **path** (A description of a location in the file system) to change directories to. A path is made up of each of the folders or directories to go into to get to a file or directory separated by a separator character (\\ for windows and / for linux/mac). The path for cd can be **relative** or **absolute**. 

Relative paths will not start with a separator character, they will start with the name of the folder you want to go to instead. The path `folder` will point to the folder named that inside of the folder you are in. The path `./folder` (linux/mac) or `.\folder` (windows) is the same, starting at the current directory denoted by `.` and moving in. 

Absolute paths start at the the **root** (On windows this will be a drive like C:\\ or D:\\ or on linux/mac it will be the absolute root of /) and will contain every folder to get from that root to the file or folder you want.

Try moving to a directory in the folder you are in using `cd folder-name` and then run ls to see it lists the contents of that folder instead now.

# Administrator Privileges

In order to make system changes (system wide installs) you will need the shell you are running to have admin privileges. **Be very careful**. When running commands as the administrator, you can do irreversible damage to your OS, but it is also something you will need to use whenever making installs, try to only use it during the install. The process is very different between windows and linux/mac for these privileges

## Windows

In windows, the terminal you are using will need to be opened differently to use as an admin. Instead of clicking on the terminal program when you search it, you will instead right click it and select "Run as Administrator." The shell inside will now have administrator privileges.

## Linux/MacOS

Inside of the terminal you can first type the command `sudo` and then type the rest of the command you want to run as normal. It will prompt you for your password and then run that one command as administrator. It may prompt for your password again when doing this every once in a while.

# Other Common Tips

These are the two most common commands you will use in your terminal. The knowledge of how these work should help you to learn new commands by their documentation. Here are some common commands you might use going forward.

- Any time you have typed part of a command or a path you can press `[tab]` and it will auto-complete the rest of what you were typing as best as possible, this can make it much faster to use. (windows commands will often have a .exe, .bat, or .cmd extension after, that is ok they will still work correctly)

- To open a folder in vscode you can run `code folder-name` (aka `code .` to open the current folder in code right away)
  - To open the folder in any jetbrains projects (intellij idea, webstorm) you will simply type the name of it and it should also work the same (aka `idea .` or `webstorm .`)
- Every platform will have a package manager that can help you install programs on the command line, many will even have online sites to help searching for new programs. We will give commands to install new programs you need through these.
  - Windows has [chocolatey](https://community.chocolatey.org/) which you can install with admin privileges.
  - Mac has [homebrew](https://brew.sh/) which can be installed by your user.
  - Linux comes with a package manager pre-installed (dnf or apt). Also, using these you can install [flatpak](https://www.flatpak.org/) and [snap](https://snapcraft.io/) which may be installed by default depending on your distribution.
  - [Python](https://www.python.org/) and [Nodejs](https://nodejs.org/en/) (javascript) will both come with a package manager (pip and npm respectively) that can install programs for you as well later on. We will cover npm later as you will need it for working with firebase.

[Return Home](./#command-line-interface)