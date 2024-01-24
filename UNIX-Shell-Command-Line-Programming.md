## Introduction to Command Line Programming.
 
![Nautilus Pompilius](https://upload.wikimedia.org/wikipedia/commons/6/64/Nautilus_pompilius_%28YPM_IZ_022690%29_002.jpeg)

(Image: Nautilus Pompilius. Wikimedia Commons, CC)

***

[UNIX](https://en.wikipedia.org/wiki/Unix)/[Linux](https://en.wikipedia.org/wiki/Linux)/[MacOS](https://en.wikipedia.org/wiki/MacOS) or any [other Unix-like Operating systems](https://en.wikipedia.org/wiki/Unix-like), include a [Command Line Interface](https://en.wikipedia.org/wiki/Command-line_interface) via a [Terminal emulator program](https://en.wikipedia.org/wiki/Terminal_emulator). 

The user can interact with the [Operating System](https://en.wikipedia.org/wiki/Operating_system) via a [Shell or Command Line Interpreter](https://en.wikipedia.org/wiki/Command-line_interface#Command-line_interpreter) or also known as Shell, that interprets a sequence of lines of text entered by a user. 

For a full tutorial, see Software Carpentry: https://swcarpentry.github.io/shell-novice/01-intro.html
***

### Requirements
- Mac or Linux- simply find and open the `Terminal` application on your system
- Windows- set up Git for Windows. Instructions: https://carpentries.github.io/workshop-template/install_instructions/#shell
- Cloud- Please see your options for cloud shell access here: https://github.com/ua-datalab/DataScienceTapas/wiki/Command-Line-Interface#cli-options

***

#### Introduction

A shell is a system program where users can type commands to control their computer. This is analogous to using the Graphical User Interface for pointing and clicking. Shell uses text inputs from the keyboard in order to move to different directories, delete or create files, perform search and use many other useful tools.

There is a wide family of available of [UNIX shells](https://en.wikipedia.org/wiki/Unix_shell). We mention the most current used ones that come by default in Linux and MacOS systems:

* [Bourne Again Shell: `/bin/bash`](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) (Linux systems default)
* [Z shell: `/bin/zsh`](https://en.wikipedia.org/wiki/Z_shell) (MacOS systems default)

The Z Shell has backward compatibility with the Bash Shell have similar functionality. To find out which Shell your Terminal is running on, please type:

> `echo $SHELL` (ENTER)

Or to find if `bash` is in your predefined PATHs, you can type `which bash` to see if you have available from your environment variables. 

Some useful keyboard commands for navigating your shell. We [summarize these commands](https://ccrma.stanford.edu/guides/package/emacs/emacs.html), because we will be using them extensively:

| Command | Action |
| :--     | :--    |
| **Positioning** |   | 
| `Ctrl+f`  | Moves the cursor one character **forward** |
| `ESC`, `f`    | Moves the cursor one word **Forward** |
| `Ctrl+b`  | Moves the cursor one character **backward** |
| `ESC`, `b`    | Moves the cursor one word **Backward** |
| `Ctrl+a`  | Moves the cursor to the **beginning of line** |
| `Ctrl+e`  | Moves the cursor to the **end of line** |

Some other commands:
| Command | Action |
| :--     | :--    |
| `Ctrl+p`  | Moves the cursor to the **previous line** in commands history|
| `Ctrl+n`  | Moves the cursor to the **next line** in commands history|
| **Memory buffer** |         |
| `Ctrl+k`  | Sends contents of right region after cursor to memory (a.k.a. _Kill_. Memory keeps only last contents if overwritten) |
| `Ctrl+y` | Flushes the contents in memory into cursor position (a.k.a. _Yank_) |

Having these commands in mind, will ease our job of command line editing when needed. 

Also, take advantage of the word completion capability offered by the Shell, for example in the case of long file/directory names.

***

***
#### Some simple commands and points to start off our Shell journey:

The structure of a shell command:

<img src="[Assets/icon.png](https://github.com/ua-datalab/DataScienceTapas/blob/main/images/shell_command_structure.png?raw=true)" width="200">

[Image from [Software carpentries](https://swcarpentry.github.io/shell-novice/02-filedir.html)]

Some commands to know: 
- `pwd`: prints the name of the working directory. Useful to double check one's current location
- `man`: opens up the General Command Manual. Type `q` to escape
- `ls`: lists all contents of the directory you are in. Some useful flags:
    - `-F`
    - `--help`
    - `-a`
    - `-d`: list directories, not their contents
- `cd`: allows us to change directories
- CLI uses both absolute and relative paths.
    - `.` or period stands for the current directory, 
    - `..` for its parent directory. 
    - `~` stands for home. You can use relative paths while navigating the shell.
- `clear`: to remove all printed statements from your shell window
- `history`: lists all previous commands used in the session
- `whoami`: prints out the name of the user

***

#### Pipes and redirecting output

| Command | Action  |
| :--     | :--     |
| `cat file \| less`   | Redirects standard output as standard input to next command [_less_](https://www.linuxcommand.org/lc3_man_pages/less1.html) |
| `ls -al \| tee out.txt` | Sends output to screen and at the same time writes output to _out.txt_ | 
| `echo 'Hello Word!' > hello.txt` | Redirects standard output and writes it to a file _hello.txt_ |
| `echo 'Hello back!  >> hello.txt` | Appends the phrase to the end of the file _hello.txt_ | 


***

#### Text processing in the Shell

The Shell includes at least the following tools for text processing:
* [`cut`](https://en.wikipedia.org/wiki/Cut_(Unix)):  A command-line utility that allows you to cut parts of lines from specified files or piped data and print the result to standard output.
* [`grep`](https://en.wikipedia.org/wiki/Grep). A command-line utility for searching plain data texts for [regular expressions](https://en.wikipedia.org/wiki/Regular_expression)
* [`sed`](https://en.wikipedia.org/wiki/Sed). It is a stream editor command-line tool, that parses and transforms text.  
* [`awk`](https://en.wikipedia.org/wiki/AWK). Is a programming language for text processing and data extraction. 
* [`perl`](https://en.wikipedia.org/wiki/Perl). Is a general-purpose UNIX [scripting language](https://en.wikipedia.org/wiki/Scripting_language) for making reporting easier. 

In this tutorial we will focus on: `cut`, `grep`, `sed` and `awk` only. Perl is out of the scope of this workshop. 

*** 

##### Downloading a common text file. 

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48">

For this purpose, we will download a free text file from the [Gutenberg Project](https://www.gutenberg.org/ebooks/17192): [The Raven](https://www.gutenberg.org/cache/epub/17192/pg17192.txt), a Poem by Edgar Allan Poe.

We will download this files using the command `wget` on our CLI.
- First, let's create a new directory: `mkdir dstapas`
- Change directories to navigate to `dstapas`
- Next download the text file [from Github](https://github.com/clizarraga-UAD7/Datasets/blob/main/TheRaven.txt)
    - You can use the `wget https://raw.githubusercontent.com/clizarraga-UAD7/Datasets/main/texts/TheRaven.txt` to save this file to your current directory if `wget` is available.
- Ensure that your text file is stored in `dstapas`. You can do this by moving `mv` or copying `cp` the file
- Let's check the file with `less` and `find`
    - `find ~/Downloads -name TheRaven.txt`
    - `less 10 TheRaven.txt`
*** 

#### Cut - A command-line utility for extracting sections of a line.

Reading the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): : [`man cut`](https://www.linuxcommand.org/lc3_man_pages/cut1.html)

```
Syntax:
cut OPTION... [FILE]...

Options description:
-f (--fields=LIST) - Select specifying a field, set of fields, or range of fields (Separated by "TAB").
-b (--bytes=LIST) - Select by specifying a byte, a set of bytes, or a range of bytes.  
-c (--characters=LIST) - Select by specifying a character, set of characters, or range of characters.

You can use one, and only one of the options listed above.

Other options are:
-d (--delimiter) - Specify a delimiter that will be used instead of the default “TAB” delimiter.   
--complement - Display complement the selection. 
-s (--only-delimited) - By default cut prints the lines that contain no delimiter character. 
--output-delimiter - The default of cut is to use the input delimiter as the output delimiter. 

The cut command can accept zero or more input FILE names. When FILE is -, cut reads the standard input.

```

| Examples |  
| :-- |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f 1,3` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f 3-9` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -c 3-9` |
| `echo "Lorem ipsum dolor sit amet consectetur" \| cut -d ' ' -f -3`  |
| `echo "Lorem, ipsum, dolor, sit, amet, consectetur" \| cut -d ',' -f 3-`  |
| (Execute next 3 lines) |
| `echo "Lorem:ipsum:dolor:sit:amet:consectetur" > lorem.txt`           |
| `echo "urna:consequat:felis:vehicula:class:ultricies:mollis:dictumst" >> lorem.txt` |
| `cut -d ':' -f 3-5 lorem.txt` |


***

#### Grep - print lines that match patterns 

The `grep` filter searches file contents for a particular pattern of characters, and displays all lines that contain that pattern. The pattern that is searched is referred to as the _regular expression_. (`grep` = "global search for regular expression and print out")

We can check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man grep`](https://www.linuxcommand.org/lc3_man_pages/grep1.html)

```
 Syntax: 
 `grep` [options] "pattern" [files]
 
 Options Description: 
 -c : This prints only a count of the lines that match a pattern. 
 -h : Display the matched lines, but do not display the filenames. 
 -i : Ignores, case for matching. 
 -l : Displays list of a filenames only. 
 -n : Display the matched lines and their line numbers. 
 -v : This prints out all the lines that do not matches the pattern. 
 -e exp : Specifies expression with this option. Can use multiple times. 
 -f file : Takes patterns from file, one per line. 
 -E : Treats pattern as an extended regular expression (ERE) 
 -w : Match whole word. 
 -o : Print only the matched parts of a matching line, 
      with each such part on a separate output line.

 -A n : Prints searched line and nlines after the result. 
 -B n : Prints searched line and n line before the result. 
 -C n : Prints searched line and n lines after before the result. 

```
Let's give this a try by searching for the word "raven" in TheRaven.txt. We will use different flags and compare behaviour:
| Examples | Description |
| :--      | :--         |
|`grep -c raven ~/datasciencetapas/TheRaven.txt` | search for "raven", case sensitive, and print no. of instances |
|`grep -h raven ~/datasciencetapas/TheRaven.txt` | search for "raven", case sensitive, and print lines |
|`grep -hi raven ~/datasciencetapas/TheRaven.txt` | search for "raven", ignore case |
|`grep -hin raven ~/datasciencetapas/TheRaven.txt` |search for "raven", ignore case, print the line and line number |
|`grep -win raven ~/datasciencetapas/TheRaven.txt` | search for whole word matches for "raven", ignore case, print line number |

##### Learning common regex metacharacters

Square brackets can be used to define a list or range of characters to be found. So:

`[ABC]` matches A or B or C.<br>
`[A-Z]` matches any upper case letter. <br>
`[A-Za-z]` matches any upper or lower case letter. <br>
`[A-Za-z0-9]` matches any upper or lower case letter or any digit. <br>

Try: `grep -hin "[q]"  ~/TheRaven.txt`

Then there are:

`.` matches any character. <br>
`\d` matches any single digit. <br>
`\w` matches any part of word character (equivalent to `[A-Za-z0-9]`). <br>
`\s` matches any space, tab, or newline. <br>
`\` used to escape the following character when that character is a special character. So, for example, a regular expression that found `.com` would be `\.com` because `.` is a special character that matches any character. <br>
`^` is an “anchor” which asserts the position at the start of the line. So what you put after the caret will only match if they are the first characters of a line. The caret is also known as a circumflex. <br>
`$` is an “anchor” which asserts the position at the end of the line. So what you put before it will only match if they are the last characters of a line. <br>
`\b` asserts that the pattern must match at a word boundary. Putting this either side of a word stops the regular expression matching longer variants of words. So:
- the regular expression `mark` will match not only _mark_ but also find _marking_, _market_, _unremarkable_, and so on. <br>
- the regular expression `\bword` will match _word_, _wordless_, and _wordlessly_.
- the regular expression `comb\b` will match _comb_ and _honeycomb_ but not _combine_.
- the regular expression `\brespect\b` will match _respect_ but not _respectable_ or _disrespectful_.

Use case: how many lines in the poem end with the 'nevermore."'? Try `grep -ni 'Nevermore..$'  ~/TheRaven.txt`

Other useful special characters are:

`*` matches the preceding element zero or more times. For example, `ab*c` matches _ac_, _abc_, _abbbc_, etc. <br>
`+` matches the preceding element one or more times. For example, `ab+c` matches _abc_, _abbbc_ but not _ac_. <br>
`?` matches when the preceding character appears zero or one time. <br>
`{VALUE}` matches the preceding character the number of times defined by VALUE; ranges, say, 1-6, can be specified with the syntax `{VALUE,VALUE}`, e.g. `\d{1,9}` will match any number between one and nine digits in length. <br>
`|` means or. <br>
`/i` renders an expression case-insensitive (equivalent to `[A-Za-z]`).<br>


| Examples | Description |
| :--      | :--            |
| `grep -i Raven TheRaven.txt` | Print lines having the string `Raven` ignoring case  |
| `grep -ivc Raven TheRaven.txt`| Find the lines not containing the string `Raven` ignoring case and count lines, words and characters  |
| `grep -n '^The' TheRaven.txt`| Print line number and lines beginning with `The`  |
| `grep 'en!$' TheRaven.txt` | Print lines ending with `en!` |
| `grep -in '\bsmil' TheRaven.txt` | Print the line number and line starting with word `smil` | 
| `grep -c '\bthe\b' TheRaven.txt` | Count the number of lines that include the word ` the ` |
| `grep -c 'ing\b' TheRaven.txt` | Count the number of lines that include a word ending with `ing` |
| `grep -E -w -i 'Raven\|night' TheRaven.txt` | Does a multiple search for lines that contain the word _Raven_ and _night_ |

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> You can try this [regular expressions online tool](https://grep.js.org) or [this other](https://regex101.com) 

You can also use `grep` with `history`, to search through all the commands you've used:

`history | grep <keyword>`  

GREP can also be used for all files in a directory:

`grep -i raven ~/datasciencetapas`
***

### Sed (stream editor). 

The `sed` command in UNIX stands for stream editor and it can perform many functions on file like searching, find and replace, insertion or deletion. 

We can check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man sed`](https://www.linuxcommand.org/lc3_man_pages/sed1.html)

```
Syntax:
sed OPTIONS... [SCRIPT] [INPUTFILE...] 

-n, --quiet, --silent. Suppress automatic printing of pattern space
-e script, --expression=script. Add the script to the commands to be executed
-f script-file, --file=script-file. Add the contents of script-file to the commands to be executed
--follow-symlinks. Follow symlinks when processing in place
-i[SUFFIX], --in-place[=SUFFIX]. Edit files in place (makes backup if extension supplied)
-l N, --line-length=N. Specify the desired line-wrap length for the `l' command
--posix. Disable all GNU extensions.
-r, --regexp-extended. Use extended regular expressions in the script.
-s, --separate. Consider files as separate rather than as a single continuous long stream.
-u, --unbuffered. Load minimal amounts of data from the input files and flush the output buffers more often

```

If no `-e`, `--expression`, `-f`, or `--file` option is given, then the first non-option argument is taken as the sed script to interpret.  All remaining arguments are names  of  input  files;  if  no  input  files  are specified, then the standard input is read.

First, let's make a copy of our file. We will then try the following commands:

| Examples | Description |
| :--      | :--         |
|  `sed -n 's/raven/omen/p' TheRaven.txt` | Substitute the first occurrence of word _raven_ with _omen_. |
|  | `-n`suppresses printing lines that do not match  | 
| `sed -n 's/floor/ground/gp' TheRaven.txt` | Do a global substitute of word _floor_ with _ground_ |
| `sed -n 's/[Ff]loor/ground/gp' TheRaven.txt` | Do a global substitute of word _Floor_ or _floor_ with _ground_ |
| `sed -n 's/floor/ground/gip' TheRaven.txt` | Do a global case insensitive substitute of word _floor_ with _ground_  | 
| `sed -n 's/floor/ground/gip;s/raven/omen/gip' TheRaven.txt` | Do a double global case insensitive substitutions (using `;`) |
|  `sed -n '5,9p' TheRaven.txt`       | Print lines 5 thru 9. | 
| `sed -n -e '5,10p' -e '19,24p' TheRaven.txt` | Prints lines 5-9 and 19-24 |
|                                     | `-e`allows adding multiple selections |
| `sed -n '1~3p' TheRaven.txt` |  Starting from line 1, print every third line | 
| `sed -n '/^And /p' TheRaven.txt` | Prints all lines that begin with the word _And _ |
| `sed 's/^\(.*\),\(.*\)$/\2,\1 /g' poets.txt` | Will invert word order on a _last name, first name_ file | 
| `gsed '/Di/a --> Inserted!' poets.txt`       | Will append a line with text `--> Inserted!` if the line contains the expression _Di_ |
| `sed 's/.*/--> Inserted &/' poets.txt`  | Will insert `--> Inserted!` before matched text | 
| `sed 'G' poets.txt` | Will insert a blank line after each line of text |
| `sed '3d' poets.txt` | Will delete the 3rd. line | 
| `sed '4,5d' poets.txt` | Will delete a range of lines |
| `sed -i'.bak' '/^.*Di.*$/d' poets.txt` | Will delete all lines with expression _Di_ and create a backup of original file |
| `sed -i'.bak' '/^.*Di.*$/d' poets.txt > new_poets.txt` | Similar as above, but the modified file is _new_poets.txt_ | 
                                
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> Try this [sed (stream editor) online tool](https://sed.js.org). 

**Note on MacOS sed:** Since `/bin/bash` in MacOS is `/bin/zsh`, the MacOS `sed` is not 100% the same as Linux `sed`. Use [Brew](https://brew.sh) to install [gnu-sed](https://formulae.brew.sh/formula/gnu-sed#default), then use `gsed`. [Brew.sh](https://brew.sh) is a [GNU software package](https://www.gnu.org/software/) installation system for MacOS and Linux. 

***

### AWK (pattern scanning and processing language)

AWK is a full scripting language, as well as a complete text manipulation toolkit for the command line. The awk command was named using the initials of the three people who wrote the original version in 1977: Alfred Aho, Peter Weinberger, and Brian Kernighan. 

Check the [Man Pages](https://www.linuxcommand.org/lc3_man_pages/man1.html): [`man awk`](https://www.linuxcommand.org/lc3_man_pages/awk1.html). 

What is possible to do with AWK.
1. AWK Operations: <br>
 (a) Scans a file line by line  <br>
 (b) Splits each input line into fields  <br>
 (c) Compares input line/fields to pattern  <br>
 (d) Performs action(s) on matched lines  <br>

2. Useful For:  <br>
 (a) Transform data files  <br>
 (b) Produce formatted reports  <br>

3. Programming Constructs:  <br>
 (a) Format output lines  <br>
 (b) Arithmetic and string operations  <br>
 (c) Conditionals and loops  <br> 

```
Syntax:
awk options 'selection _criteria {action }' input-file > output-file

Options:  
-f program-file : Reads the AWK program source from the file 
                  program-file, instead of from the 
                  first command line argument.
-F fs : Use fs for the input field separator

```

| Examples | Description |
| :--  | :-- |
| `who \| awk '{print $3, $4, $5}'`| Prints fields 3, 4 and 5 of 'who' command output |
|      | Field `$0` represents whole line, and `$NF`is the number of fields and it represents the last one |
| `date \| awk '{print $2,$3,$NF}'`| Extracts the day, month and year of `date` command | 
| `date \| awk 'OFS="/" {print$2,$3,$6}'` | Will insert an _output field separator_ in `date` command output |
| `awk 'BEGIN {print "The Dickinson Family of Poets"} {print $0}' poets.txt` | Adds a text at the beginning |
| `date \| awk 'BEGIN {print "Today is:"} {print $2,$3, $NF}'` | Prints Today is ... date |
| `awk -F, '{print $1,$2}' poets.txt` | Prints the two fields of the file, with field separator `,` |
| `awk 'BEGIN { print sqrt(625)}'`  | AWK can compute mathematical expressions | 
| `awk '/^And/ {print $0}' TheRaven.txt`| Print all lines starting with the word `And` |
| `awk '/eyes/{print}' TheRaven.txt` | Print all lines containing the word `eyes`|
| `awk 'NR==5, NR==11 {print NR ".- ",$0}' TheRaven.txt` | Prints from line 5 thru 11, with line number followed with ".- " |
| `awk 'BEGIN { for(i=1;i<=6;i++) print "square of", i, "is",i*i; }'` | Prints the squares of 1 thru 6 |


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> Try this [awk online interpreter](https://awk.js.org). 

***

### <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/62/Info_black.png/240px-Info_black.png" width="48"> References

* [`man cut`](https://www.linuxcommand.org/lc3_man_pages/cut1.html)
* [`man grep`](https://www.linuxcommand.org/lc3_man_pages/grep1.html)
* [16 grep Command Examples to Help You in Real-World](https://geekflare.com/grep-command-examples/). Abhishek Nair. GeekFlare.com.
* [How to Use the grep Command on Linux](https://www.howtogeek.com/496056/how-to-use-the-grep-command-on-linux/). Dave McKay. HowToGeek.com. 
* [`man sed`](https://www.linuxcommand.org/lc3_man_pages/sed1.html)
* [How to use the sed command on Linux](https://www.howtogeek.com/666395/how-to-use-the-sed-command-on-linux/). Dave McKay. HowToGeek.com. 
* [`man awk`](https://www.linuxcommand.org/lc3_man_pages/awk1.html)
* [How to use the awk command on Linux](https://www.howtogeek.com/562941/how-to-use-the-awk-command-on-linux/). Dave McKay. HowToGeek.com.
* [Linux Man Pages](https://www.linuxcommand.org/lc3_man_page_index.php#other)

***

Some other cool command line based tools:
- `mogrify`: https://imagemagick.org/script/mogrify.php
- `ffmpeg`: https://ffmpeg.org
- `scp`: https://www.man7.org/linux/man-pages/man1/scp.1.html
- `rsync`: https://linux.die.net/man/1/rsync
***

Created: 04/13/2022 (C. Lizárraga); 
Last update: 01/24/2024 (C. Lizárraga)


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA](https://creativecommons.org/licenses/by-nc-sa/4.0/)


[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)
  
