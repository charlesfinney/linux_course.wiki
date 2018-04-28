## Command Line fundamentals II
02 Reading Text Files  
[[my internal link|internal-ref]]
First there are many ways to read files in Linux.  
Cat Head Tail  
Cut Less Sort  
  
### Right tool for the right Job  
  `Head` - Display the top **n** lines Example: `Head -n3` shows the top three lines.   
`tail` - Displays the bottom **n** lines - Example: `tail -n3` shows the bottom three lines.  
`cat`- Displays  
`cut` - Displays by removing certain columns Example:  
`less` - to page through a longer file.  
`sort` - organize our data into columns Example in Alphabetical or numerical format or even reverse order
  
### `cat` & `tac` commands
  
to read and anaylyse the context of text files.  
Lets login shall we  
>login as:`yourname`  
>password:`**********`  
  
After logging on to an SSH, lets find ourselves, with **pwd** or **p**rint **w**orking **d**irectory. We are in our user folder inside the home directory  
>finney@PneumaToken ~ % `pwd`  
>/home/finney  
  
>finney@PneumaToken ~ % `ls`  
>EthereumCourse         Inbox         package.json       test.html  
>grokking-command-line  node_modules  package-lock.json  
>finney@PneumaToken ~ % `cd grokking-command-line`  
>finney@PneumaToken ~/grokking-command-line % ls  
>docs  files  
>finney@PneumaToken ~/grokking-command-line % `cd files`  
>finney@PneumaToken ~/grokking-command-line/files % `ls`  
>testfile.txt  
  
`[Ctrl]` & `[l]` - clears your screen
>finney@PneumaToken ~/grokking-command-line/files % `[Ctrl]` & `[l]`
internal-ref