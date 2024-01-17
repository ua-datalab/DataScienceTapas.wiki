# The Command Line Interface Shell

***

## The Command Line Interface (CLI)

The [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) is the standard way of interacting thru a [shell](https://en.wikipedia.org/wiki/Shell_(computing)) (command line interpreter) with an [Operating System](https://en.wikipedia.org/wiki/Operating_system) ([UNIX](https://en.wikipedia.org/wiki/Unix), [Linux](https://en.wikipedia.org/wiki/Linux), [MacOS](https://en.wikipedia.org/wiki/MacOS),and others). There are several shell options in the Unix/Linux systems environments, which are used in diverse applications:

<img width="512" alt="Screen Shot 2022-02-24 at 16 46 50" src="https://user-images.githubusercontent.com/97635720/155626381-e75384a0-515b-43b1-b8bb-ad4bc160a633.png">

* [Bourne Shell - /bin/sh](https://en.wikipedia.org/wiki/Bourne_shell)
* [**Bourne Again Shell - /bin/bash**](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) - Most used by default.
* [C Shell - /bin/csh](https://en.wikipedia.org/wiki/C_shell)
* [Debian Almquist Shell - /bin/dash](https://en.wikipedia.org/wiki/Almquist_shell#dash)
* [Korn Shell - /bin/ksh](https://en.wikipedia.org/wiki/KornShell)
* [Tcsh - /bin/tcsh](https://en.wikipedia.org/wiki/Tcsh)
* [Z shell - /bin/zsh](https://en.wikipedia.org/wiki/Z_shell)

Many Linux systems users use _/bin/bash_, that comes configured by default. To find out which _shell_ you are using in a terminal session type: _echo $SHELL_.

The _Shell_ or _command line interpreter_, is the intermediary between the user and the operating system. It interprets what we type. If the typed command is not recognized by the interpreter it will generate a warning or help us complete the posible commands. 

 
<img width="640" alt="Screen Shot 2022-02-24 at 17 28 25" src="https://user-images.githubusercontent.com/97635720/155630461-86cb5a80-9c2c-4da5-8373-08eecb6c3837.png">


It's possible to change the Shell program, simply we can run a Shell on top of another. To finish a user session in that Shell, we type _exit_.

Most shells are equivalent, they have many characteristics in common. The differences are noted when we try to write [Sell command scripts](https://en.wikipedia.org/wiki/Shell_script), called [Shell Scripting](https://en.wikipedia.org/wiki/Scripting_language) which is done to automate repetitive tasks. 


***

### CLI Options

There are several options to access a CLI on a local computer:

* **Linux Terminal** that is included in every Linux system.
* **MacOS Terminal** included in every MacOS system, under _Applications/Utilities_.

If the previous local options are not available, there are cloud accessible CLI options:

* [**Github Codespaces**](https://github.com/features/codespaces), requires a Github account.
* [**Google Cloud Shell**](https://shell.cloud.google.com/), requiring a Google account.
* [**Cyverse Cloud Shell**](https://de.cyverse.org/apps) for CyVerse users.  
* [**UA HPC Interactive Desktop**](https://ood.hpc.arizona.edu/pun/sys/dashboard/batch_connect/sys/bc_desktop/desktop/session_contexts/new), for UA HPC users.  

***

### Github Codespaces

<img src="https://github.com/workshops-UAD7/CLI-shell/blob/main/images/VSCodeTerminal.png?raw=true" width=512>

Codespaces terminal within VSCode is a pre-configured, cloud-based, efficient, secure, and easy-to-use environment that is integrated with VSCode and uses a virtual machine, making it accessible from anywhere and requiring less resources on the user's computer. 

***

### Google Cloud Shell

<img width="512" alt="Google Cloud Shell" src="https://user-images.githubusercontent.com/97635720/155621942-aae78491-e26f-4981-a7f4-b6a4f60d8d06.png">

(Image credit: Author, CC)


Google offers a Shell for a Command Line Interface. We can connect to it using a Google Account via a Web Browser. Recommended browsers are _Firefox_, _Google Chrome_, but does not exclude others (?). 

The URL for launching a Google Cloud Shell is: https://shell.cloud.google.com

(You can watch an **Introduction to Google Cloud Shell** in this [6 min video by Diane K. Patterson](https://arizona.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=0b928f13-61d5-4cc2-9adb-add50123d4a8)).

Also, it is important that you read this [Basic Tutorial about Google Cloud Shell Setup](https://github.com/clizarraga-UAD7/Workshops/blob/main/Google_cloudshell_setup.pdf) by Dianne K. Patterson.
 
***

### CyVerse CLI

<img width="512" alt="Cyverse VICE CLI" src="https://github.com/clizarraga-UAD7/Workshops/blob/main/CyverseVICE_CLI.png?raw=true">

(Image credit: Author, CC)

If you are a CyVerse user, you can launch a _CLI Cloud Shell_ instance, via the [Discovery Environment Dashboard](https://de.cyverse.org/dashboard), under _Apps_, and then access it thru the _Analyses_ option. This is an Ubuntu Linux terminal. 

When you are done, type _exit_ in the terminal, and then go to _Analyses_, select the _running Cloud Shell_ and go to _More actions_ and _Terminate_ the Shell.
***

### UA HPC Interactive Desktop

<img width="512" alt="UA HPC Interactive Desktop" src="https://github.com/clizarraga-UAD7/Workshops/blob/main/HPC_InteractiveDesktop.png?raw=true">

(Image credit: Author, CC)

If you are a UA HPC user, then you can access via web the [ood.hpc.arizona.edu](https://ood.hpc.arizona.edu/) dashboard and request an _Interactive Desktop_, that offers you a virtual Centos 7 Linux system. Use the default values, specify your HPC group and launch the instance. You may need to wait in the queue, until the Desktop is ready and open it. 

When you are done, you can select System/Shutdown the Interactive Desktop. 

***


## UNIX Shell


<img src="https://github.com/clizarraga-UAD7/Workshops/blob/main/UNIXShell_image.png?raw=true" width="840" alt="Unix Shell">


The [command line interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface) or [Shell](https://en.wikipedia.org/wiki/Shell_(computing)), is inherited from the [UNIX shell](https://en.wikipedia.org/wiki/Unix_shell), and it includes a family of user and system administration commands.

In the following table we present a minimum set of commands to get started.

| Command |   Description |
| :-:     |   :--         |
| [`man command1`](https://www.man7.org/linux/man-pages/man1/man.1.html) | Show manual entry for `command1` |
| `command1 --help` | Will show the syntax on how to use `command1` |
| [`apropos keyword`](https://www.man7.org/linux/man-pages/man1/apropos.1.html) | Search the manual pages and descriptions that include `keyword` |
| [`pwd`](https://www.man7.org/linux/man-pages/man1/pwd.1.html) | Present working directory |
| [`cd`](https://www.man7.org/linux/man-pages/man1/cd.1p.html) | Change to directory |
| `cd` or `cd ~` | Change to _Home_ directory |
| `cd ..` | Change to parent directory |
| `cd -` | Change to previous visited directory | 
| [`ls -al`](https://www.man7.org/linux/man-pages/man1/ls.1.html) | List all files in directory |
| `ls -alR`    | List all files recursively |
| [`cat file1`](https://www.man7.org/linux/man-pages/man1/cat.1.html) | Concatenate `file1` and display contents to screen |
| `cat file1 file2 > file3` | Concatenates `files1` and `file2` and writes to `file3` |
| `cat file4 >> file3`    | Appends `file4` contents to existing `file3` |
| [`cp`](https://www.man7.org/linux/man-pages/man1/cp.1.html) | Copy files and directories |
| `cp file1 dir1` | Make a copy of `file1` into directory `dir1` |
| `cp -r dir1 dir2` | Copy recursively directory `dir1` into directory `dir2` |
| [`mv`](https://www.man7.org/linux/man-pages/man1/mv.1.html) | Rename files |
| `mv file1 new_file` | Renames `file1` to `new_file` |
| [`rm`](https://www.man7.org/linux/man-pages/man1/rm.1.html) | Remove or delete files (Use with Caution) |
| `rm file1` | Removes `file1` permanently |
| `rm -r dir1` | Removes the directory `dir1` and all its contents permanently | 
| [`rmdir`](https://www.man7.org/linux/man-pages/man1/rmdir.1p.html) | Removes an empty directory | 
| [`history`](https://www.man7.org/linux/man-pages/man3/history.3.html) | Show command line history |
| [`clear`](https://www.man7.org/linux/man-pages/man1/clear.1.html) | Clear the terminal screen |
| [`touch newfile`](https://www.man7.org/linux/man-pages/man1/touch.1.html) | Create an new empty file if it does not exist |
| [`head -n 5 filename`](https://www.man7.org/linux/man-pages/man1/head.1.html) |  Show the first 5 lines of a file |
| [`tail -n 5 filename`](https://www.man7.org/linux/man-pages/man1/tail.1.html) | Show the last 5 lines of a file |
| [`more filename`](https://www.man7.org/linux/man-pages/man1/more.1.html) | Show the contents of a file, one page at a time in the forward direction (SPACE BAR). Type 'q' to quit.|
| [`less filename`](https://www.man7.org/linux/man-pages/man1/less.1.html) | `less` is opposite of `more`. Show the contents of a file, one page at a time, forward (SPACE BAR) and backward ('u'). To end of file ('G'), and beginning of file ('p'). Type 'q' to quit. The `manages uses `less`to show the manual contents. |
| [`wc filename`](https://www.man7.org/linux/man-pages/man1/wc.1.html) | Prints number of lines, words and characters in a text file | 
| [`find ./ -name 'a*.txt' -print`](https://www.man7.org/linux/man-pages/man1/find.1.html) | To search for files in the file hierarchy |

Other useful commands 

| Command | Description |
| :-: | :-- |
| [`echo`](https://www.man7.org/linux/man-pages/man1/echo.1.html) | Display a line of text |
| `echo abcd > file1` | Echo `abcd` and write to `file1` |
| `echo $SHELL` | Display the value of the `SHELL` variable |
| `echo $PATH`  | Display `PATH` environment variable |
| [`file`](https://www.man7.org/linux/man-pages/man1/cp.1.html) | Return the type of file |
| [`tar cvf dir1.tar dir1`](https://www.man7.org/linux/man-pages/man1/tar.1.html) | Archive a whole directory and contents |
| `tar xvf dir.tar` | Will unarchive tar file and restore its contents and directory structure | 
| [`gzip file.tar`](https://linux.die.net/man/1/gzip) | Will produce compressed  `file.tar.gz` |
| [`gunzip file.tar.gz`](https://linux.die.net/man/1/gzip) | Will uncompress file and return `file.tar` |

## Special characters

The UNIX/Linux Shell handles special symbols:
```
 `~`  the Home directory
 `.`  the current working directory
 `..` the parent directory
 `*`  wildcard that matches any character
 `?`  wildcard that matches exactly one character 
 TAB  will autocomplete command/filename, given initial sequence of characters
```
***

### Taking advantages of cursor motion in terminal

One of the advantages of working with these Shells is that, they inherit the some editing commands from the [GNU Emacs Editor](https://en.wikipedia.org/wiki/GNU_Emacs). This allows us to move our cursor to move and "edit" the command line text.

For completeness we [summarize these commands](https://ccrma.stanford.edu/guides/package/emacs/emacs.html), because we will be using them extensively:

| Command | Action |
| :--     | :--    |
| **Positioning** |   | 
| `Ctrl+f`  | Moves the cursor one character **forward** |
| `ESC`, `f`    | Moves the cursor one word **Forward** |
| `Ctrl+b`  | Moves the cursor one character **backward** |
| `ESC`, `b`    | Moves the cursor one word **Backward** |
| `Ctrl+a`  | Moves the cursor to the **beginning of line** |
| `Ctrl+e`  | Moves the cursor to the **end of line** |
| `Ctrl+p`  | Moves the cursor to the **previous line** in commands history|
| `Ctrl+n`  | Moves the cursor to the **next line** in commands history|
| **Memory buffer** |         |
| `Ctrl+k`  | Sends contents of right region after cursor to memory (a.k.a. _Kill_. Memory keeps only last contents if overwritten) |
| `Ctrl+y` | Flushes the contents in memory into cursor position (a.k.a. _Yank_) |

Having these commands in mind, will ease our job of command line editing when needed. 

Also, take advantage of the _word completion_ capability offered by the Shell, for example in the case of long file/directory names. 


***
## File ownership & permissions.

<img src="https://pbs.twimg.com/media/FcWdtXLWQAAZwY1?format=jpg" width=640 alt="File permissions">

| Command | Description |
| :-: | :-- |
| [`chown username filename`](https://www.man7.org/linux/man-pages/man1/chown.1.html) | Change ownership of a file |
| [`chgrp group name filename`](https://www.man7.org/linux/man-pages/man1/chgrp.1.html) | Change group name of a file |
| [`chmod +x filename`](https://www.man7.org/linux/man-pages/man1/chmod.1.html) |  Making a file executable | 
| or `chmod 755 filename` | 

<details>
  <summary>:memo: More on file permissions: Click to expand!</summary>
  
#### File permissions

When executing a list file command: `ls -al`, a list of 10 characters (_octal bits_) will appear at the beginning of a line.
```
drwxr-xr-x   5 user  group       160 Oct 11 09:37 dir1
-rw-r--r--   1 user  group      7080 Apr 15 19:20 TheRaven.txt
-rwxr-xr-x   1 user  group        92 Oct 11 09:54 script.sh
```
they are related with file type and permissions. 
* The first character defines if it is a directory ('d'), or an ordinary file ('-').
* The next 3 characters (2nd thru 4th), defines if the **user** has permissions to read it ('r'), write or modify it ('w'), and execute it ('x'). A missing permission is denoted by the empty character ('-'). 
* The following 3 characters starting at the 5th one, defines the permissions to the **group** the **user** belongs to.
* The last 3 characters starting at the 8th place defines the permissions to **other** (the rest of the world).  

To turn on/off the permission octal bits, use the [`chmod`](https://www.man7.org/linux/man-pages/man1/chmod.1.html) command. 

Numeric octal bits (0-7):
```
7 = 2^2 + 2^1 + 2^0 = 4 + 2 + 1 -> ('rwx')
6 = 2^2 + 2^1 +   0 = 4 + 2 + 0 -> ('rw-')
5 = 2^2 +   0 + 2^0 = 4 + 0 + 1 -> ('r-x')
4 = 2^2 +   0 +   0 = 4 + 0 + 0 -> ('r--')
0 =   0 +   0 +   0 = 0 + 0 + 0 -> ('---')
```
Examples 

  1. Text files: `chmod 644 filename`, gives 'rw' permission to _owner_, 'r' permissions to the _group_ and _other_ ('-rw-r--r--')
  3. Text files: `chmod 600 filename`, the _owner_ has 'rw' permissions. No one else can read, write or execute that file.
  2. Executable file: `chmod 755 filename`, gives 'rwx' permissions to _owner_, 'r-x' permissions to the _group_ and _other_ ('-rwxr-xr-x')
  4. Executable file: `chmod 700 filename`, the _owner_ has 'rwx' permissions. No one else can read, write or execute that file.

In UNIX/Linux files and directories are equivalent. In the case of a directory: 'r' means you can read the contents of a directory, 'w' means you can create/delete files in that directory and 'x' means you can enter into a directory.   

By default, the system will create directories with '755' permissions and regular files with '644' permissions.  
 
:warning: **WHAT NOT TO DO:** `chmod 000 filename`. You will deny all 'rwx' permissions to yourself and everyone else.

 
</details>

## Process/Job control
| Command | Description |
| :-: | :-- |
| [`exit`](https://www.man7.org/linux/man-pages/man1/exit.1p.html) | Finish user session in terminal | 
| `Ctrl-C`| Abort job execution |
| `Ctrl-Z`| Suspend job execution |
| [`jobs -l`](https://www.man7.org/linux/man-pages/man1/jobs.1p.html)| List jobs of current session |
| [`fg %Number`](https://www.man7.org/linux/man-pages/man1/fg.1p.html) | Run job in foreground |
| [`ps ax`](https://www.man7.org/linux/man-pages/man1/ps.1.html)| List system processes |
| `ps u`| List user processes |
| `program &` | Execute program in background  |
| [`kill -9 PID](https://www.man7.org/linux/man-pages/man1/kill.1.html) | Terminate process with ID number |
| `kill %1` | Will kill the first process in background mode (use `jobs -l` to list jobs) 
| [`w`](https://www.man7.org/linux/man-pages/man1/w.1.html) | Show who is connected and what process is running, uptime, CPU load |
| [`who`](https://www.man7.org/linux/man-pages/man1/who.1.html) | Show who is logged in |
| [`top`](https://www.man7.org/linux/man-pages/man1/top.1.html) | Show top processes running | 
| [`printenv`](https://www.man7.org/linux/man-pages/man1/printenv.1.html) | Prints user environment variables |

## Other utilities
| Command | Description |
| :-: | :-- |
| [`df -h`](https://www.man7.org/linux/man-pages/man1/df.1.html) | Available system disk space, human readable | 
| [`du -h`](https://www.man7.org/linux/man-pages/man1/du.1.html) | Approximate disk use of current directory, human readable | 
| [`cal 10 2022`](https://www.man7.org/linux/man-pages/man1/cal.1.html) | Displays a calendar for October 2022 |
| [`date`](https://www.man7.org/linux/man-pages/man1/date.1.html) | Displays system date and time | 
| [`bc -il (ENTER)`](https://www.man7.org/linux/man-pages/man1/bc.1p.html) | Arbitrary precision calculator |

## Text editors.

If you need to create/edit/modify a text file or source code, most systems include a family of basic editors. 

Please explore the possible text editors included in your system:

* [vim text editor](https://en.wikipedia.org/wiki/Vim_(text_editor)): [vim help](https://readthedocs.org/projects/vimguide/downloads/pdf/latest/) | [vim 101](https://www.linux.com/training-tutorials/vim-101-beginners-guide-vim/). Vim is a free and open-source, screen-based text editor program.
* [pico text editor](https://en.wikipedia.org/wiki/Pico_(text_editor)): [pico editor manual](https://documentation.its.umich.edu/node/241). Pico is a text editor for Unix and Unix-like computer systems. 
* [GNU nano text editor](https://en.wikipedia.org/wiki/GNU_nano): [Nano documentation](https://nano-editor.org/dist/latest/nano.html). GNU nano is a small and friendly text editor. [Nano emulates the Pico editor](https://nano-editor.org/dist/latest/nano.html#Pico-Compatibility).
* [Emacs](https://en.wikipedia.org/wiki/Emacs) : [Basic Emacs](https://www.cs.colostate.edu/helpdocs/emacs.html) | [Emacs HowTo](https://tldp.org/HOWTO/pdf/Emacs-Beginner-HOWTO.pdf). Emacs or EMACS is a family of text editors that are characterized by their extensibility. 
* [Atom text editor](https://en.wikipedia.org/wiki/Atom_(text_editor)) | [Atom basics](https://flight-manual.atom.io/getting-started/sections/atom-basics/). Atom is a free and open-source text and source code editor for macOS, Linux, and Microsoft Windows with support for plug-ins written in Node.js, and embedded Git Control, developed by GitHub. 
* [Visual Studio Code](https://code.visualstudio.com/) | [Docs](https://code.visualstudio.com/docs). Visual Studio Code, also commonly referred to as VS Code, is a source-code editor made by Microsoft for Windows, Linux and macOS. Features include support for debugging, syntax highlighting, intelligent code completion, snippets, code refactoring, and embedded Git.


***

## Resources

**Online Help**
* [Explain Shell](https://explainshell.com/#). Explains a Linux command.
* [Online Linux Man Pages](https://www.man7.org/linux/man-pages/index.html). Man7.org.
* [Linux Commands Cheat Sheet. Option 1](https://www.guru99.com/linux-commands-cheat-sheet.html) 
* [Linux Commands Cheat Sheet. Option 2](https://linuxconfig.org/linux-commands-cheat-sheet)


**Other resources**

* [Introduction to Command Line for Bioinformatics](https://ucdavis-bioinformatics-training.github.io/2021-March-Introduction-to-the-Command-Line-for-Bioinformatics/cli/command-line-intro1). UC Davis Bioinformatics Core. 
* [Introduction to Linux](https://www.bu.edu/tech/files/2018/05/2018-Summer-Tutorial-Intro-to-Linux.pdf). Augustine Abaris. Boston University.
* [Neuro Imaging Workshop](https://bitbucket.org/dpat/neuro4rii/src/main/). Dianne K. Patterson, UofA
* [UNIX Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/). M.Stonebank@surrey.ac.uk.
* [UNIX Camp for Neuroimagers. Openclass.ai.](https://arizona.openclass.ai/classes/unix-camp-for-neuroimagers).  Dianne K. Patterson, UofA. 


***

Created: 02/24/2022 (C. Lizárraga); 
Updated: 01/17/2024 (C. Lizárraga).


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)