## Introduction
The command line allows users to interact with the programs on a computer through a sequence of linear commands. It is found through the terminal on Mac, or the Ubuntu app for the Windows subsystem for Linux.

Some basic terminology:
- Directory: another name for a folder
- Bash: The command language used on Unix based computers

Commands have the form:
```
$ command -flag(s) argument(s)
```
The `$` indicates that you are working in the command line of a Unix based system and is not part of the command.

Here's some examples:
```
$ ls -la
$ mkdir myfolder
$ rm -r myfolder
```

## Basic Commands
`ls` allows you to see  the contents of a directory:
```
$ ls
myfolder1  myfolder2  myfolder3  mytext.txt
```

`cd` changes your directory, and `pwd` prints your working directory:
```
/home$ pwd
/home
/home$ cd myname
/home/myname$ cd ..
/home$
```
## Outside Resources
- [Intro to Linux Terminal](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal)

