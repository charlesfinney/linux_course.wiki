### Lets Grok Command Line Fundamentals!
Step by Step tutorial  
  
Commands Covered  
[GitHub]  
[[my internal link|#### Bash History]]  
  

there are two ways to connect to a server via;  
  
**Physical Consoles** - if your in front of the actual computer which is the server  
use `[Ctrl]+[Alt]+[F1]` or `[F2]` etc  - switch between different terminals  
  
**Pseudo Consoles** - connecting to a server over the internet  
after downloading and installing [Putty](https://putty.org/) or cool and wise kids use [Bitvise](https://www.bitvise.com/ssh-client-download)  
  
set it up like this  
  
  
1. First fill out your Host name with your **IP Address**, and add **22** as your port.  
     
1. Next in the Saved Session input box give your session a **session name** of the server your connecting to.  
     
1. then hit the `[Save]` your session button, so you can select and `[Load]` it next time you PuTTY.
  
[[https://github.com/charlesfinney/0000_schedule/blob/master/images/PuTTY_configuration.png|alt=PuTTY configuration]]
  
##### Please Note once at the Command prompt: use `[right click]` on your mouse to `[Ctrl]+[V]` or paste  
  
Lets login shall we  
>login as:`yourname`  
>password:`**********`  
  
##### Please Note finney@PneumaToken:~  = username@servername:~  the tilde key "~" indicates you are in your home directory and "$" abbreviates the type of shell interface you are using, more on that later.  
  
`tty` - is a regular terminal device (the console on your server, for example)
>finney@Pneumaoken:~$ `tty`  
>/dev/pts/0  
  
`who` shows you who is on the server with you
>finney@PneumaToken:~$ `who`  
>finney   pts/0        2018-04-24 22:18 (100.2.81.42)  
(100.2.81.42) = IP Address of client  
  
`exit` or `logout` or `[Ctrl]+[D]`  - to end your session 
>finney@PneumaToken:~$ `exit` or `logout` or `[Ctrl]+[D]`  
  
To start another duplicate session `right click` on top left corner PuTTY icon for dropdown menu  
  
[[https://github.com/charlesfinney/0000_schedule/blob/master/images/PuTTY_right_ckick.png|alt=right click PuTTY]]
  
from this new session you can now login again 
  
Now the same `who` command shows your logged in twice.  
  
>finney@PneumaToken:~$`who`  
>finney   pts/0        2018-04-24 23:13 (100.2.81.42)  
>finney   pts/1        2018-04-24 23:14 (100.2.81.42)  
  
the smaller the command `w` the greater the output
     
>finney@PneumaToken:~$`w`  
>23:22:05 up 3 days,  9:48,  2 users,  load average: 0.06, 0.05, 0.00  
>USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT  
>finney   pts/0    100.2.81.42      23:13    8:05   0.13s  0.13s -bash  
>finney   pts/1    100.2.81.42      23:14    1.00s  0.20s  0.01s w   
  
`[Ctrl]+[L]` = clears your screen  
  
`[Tab]` = auto complete after typing the first letter of a file or directory  
  
>finney@PneumaToken:~$`echo $SSH_T` then hit `[Tab]` to autocomplete `echo $SSH_TTY`  
>/dev/pts/0  
  
`[UPARROW]` key = toggles through previous commands that you can then execute or even edit  
   
`echo $SSH_CONNECTION` = displays your IP Address & port 59265 and servers IP Address & port  
  
>fnney@PneumaToken:~$ `echo $SSH_CONNECTION`    
>100.2.81.42 59265 165.227.96.238 22  
  
`echo $SSH_CLIENT`= just your IP Address & port  
  
>finney@PneumaToken:~$`echo $SSH_CLIENT`   
>100.2.81.42 59265 22    
    
___
#### Different Shells
Bash is not the only shell there are more command-line environments for you  
  
`cat /etc/shells` - lists your shells 
>finney@PneumaToken:~$`cat /etc/shells`  
>\# /etc/shells: valid login shells  
>/bin/sh  
>/bin/dash  
>/bin/bash  
>/bin/rbash  
>/usr/bin/tmux  
>/usr/bin/screen    
  
installing [Z shell](http://www.zsh.org), Zee cool kids get the [Oh-My-Zsh](https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH/_edit) shell framework.    
  
`sudo apt-get install zsh` - this command gets and installs Z shell 
>finney@PneumaToken:~$`sudo apt-get install zsh`  
>[sudo] password for finney:`*******` 
>Reading package lists... Done  
>etc...  
  
After install check shell list with just `!ca` to recall your `cat` command  

>finney@PneumaToken:~$`!ca`  
>cat /etc/shells  
>\# /etc/shells: valid login shells  
>/bin/sh  
>/bin/dash  
>/bin/bash  
>/bin/rbash  
>/usr/bin/tmux  
>/usr/bin/screen  
>/bin/zsh  - here Zshell
>/usr/bin/zsh  
  
`chsh -s /usr/bin/zsh`  - changes your shell to Zshell  
  
>finney@PneumaToken:~$`chsh -s /usr/bin/zsh`  - changes your shell to Zshell  
>Password:`********`  
  
`grep finney /etc/passwd` - is used to search text. It searches the given file for lines containing a match to the given strings or words.   
  
>finney@PneumaToken:~$`grep finney /etc/passwd`  
>finney:\x:1001:\100::/home/finney:/usr/bin/zsh` - now shell changed to Zshell    
 
`chsh - s /bin/bash` - to change shell back to bash  
  
>finney@PneumaToken:~$`chsh - s /bin/bash`    
  
`prompt -l`  - to list prompt colour schemes  
>finney@PneumaToken ~ %`prompt -l`  
>Currently available prompt themes:  
>adam1 adam2 bart bigfade clint elite2 elite fade fire off oliver pws  
>redhat suse walters zefram   
  
`prompt adam1` - to select and change your colour scheme  
>finney@PneumaToken ~ %`prompt adam1` 
  
  internal-ref
***
#### Bash History
>finney@PneumaToken ~ %`mkdr dir1`  
  
>finney@PneumaToken ~ %`pwd` - acronym for _p_rint _w_orking _d_irectory shows you in which folder you are  
>/home/finney  
  
>finney@PneumaToken ~ %`ls` - lists the folder contents  
>EthereumCourse  Inbox  node_modules  package.json  package-lock.json  
  
>finney@PneumaToken ~ %`ls -a-` lists the folder contents & hidden files (.filename)  
>.              EthereumCourse  node_modules               .zcompdump  
>..             .gitconfig      .npm                       .zsh_history  
>.bash_history  Inbox           package.json               .zshrc  
>.cache         .nano           package-lock.json  
>.config        .node-gyp       .sudo_as_admin_successful  
  
>finney@PneumaToken ~ %`!?usr` - finds in the history the directory the command was associated with regardless of where you currently are  
  
>finney@PneumaToken ~ %'mkdir fun`  - create a directory named fun  
>finney@PneumaToken ~ %`cd !$` - !$ uses bash history to recall the name fun  
>cd fun`  
>finney@PneumaToken ~/fun %  - now showing you directory "fun"
  
>finney@PneumaToken ~ %`history` - lists your command history  
  
>finney@PneumaToken ~ %`HISTCONTROL=erasedups` erases duplicates in your command history list  

>finney@PneumaToken ~ %`history -c` - clears your command history  

`finney@PneumaToken ~ %`history -w` - then writes blank over your cleared your command history  
  
`[Ctrl]+[R]` - reverse search command history then either `[Enter]` to run the command `[Esc]` to edit the command
  
***
#### Summary
* Physical & Pseudo consoles
* Remote connections with SSH & telnet
* Shells
* Bash History
  