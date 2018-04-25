
[Ctrl]+[Alt]+[F1] or [F2] etc  - switch between different terminals  
  
[[https://github.com/charlesfinney/0000_schedule/blob/master/images/PuTTY_configuration.png|alt=configruring PuTTY set up]]
  
`login as:`yourname  
`password:`yourpassword  
`finney@PneumaToken:~$ ` = username@servername:~$  

`finney@PneumaToken:~$ tty`  
`/dev/pts/0`  

`finney@PneumaToken:~$ who` or `w`  
`finney   pts/0        2018-04-24 22:18 (100.2.81.42)` - (100.2.81.42) = IP of client  
`finney@PneumaToken:~$ exit or logout or [Ctrl]+[D]`  - to end your session  
  
To start another duplicate session (right click) on top left corner PuTTY icon for dropdown menu 
[[https://github.com/charlesfinney/0000_schedule/blob/master/images/PuTTY_right_ckick.png|alt=right click PuTTY]]

`finney@PneumaToken:~$ who`  
`finney   pts/0        2018-04-24 23:13 (100.2.81.42)`  
`finney   pts/1        2018-04-24 23:14 (100.2.81.42)`  
  
the smaller the command w the grater the output
     
`finney@PneumaToken:~$ w`   
`23:22:05 up 3 days,  9:48,  2 users,  load average: 0.06, 0.05, 0.00`  
`USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT`  
`finney   pts/0    100.2.81.42      23:13    8:05   0.13s  0.13s -bash`  
`finney   pts/1    100.2.81.42      23:14    1.00s  0.20s  0.01s w`  
`finney@PneumaToken:~$`  
  
[Ctrl]+[L] = clear screen  
  
[Tab] = auto complete after typing the first letter [T]  
  
`finney@PneumaToken:~$ echo $SSH_TTY`  
`/dev/pts/0`  
`finney@PneumaToken:~$`  
  
[UPARROW] key = toggles through previous commands that you can then edit  
   
`finney@PneumaToken:~$ echo $SSH_CONNECTION`  
`100.2.81.42 59265 165.227.96.238 22` = your IP & port 59265 and servers IP & port  
`finney@PneumaToken:~$`  
  
`finney@PneumaToken:~$ echo $SSH_CLIENT`  
`100.2.81.42 59265 22` = just your IP & port  
`finney@PneumaToken:~$`  
 ***
#### Different Shells
Bash is not the only shell there are more command-line environments for you  
  
`finney@PneumaToken:~$ cat /etc/shells`  
`# /etc/shells: valid login shells`  
`/bin/sh`  
`/bin/dash`  
`/bin/bash`  
`/bin/rbash`  
`/usr/bin/tmux`  
`/usr/bin/screen`  
`finney@PneumaToken:~$`  
  
installing Zshell  
  
`finney@PneumaToken:~$ sudo apt-get install zsh`  
`[sudo] password for finney:`  
`Reading package lists... Done`  
  
After install check shell list with just "!ca" to recall your cat command  

`finney@PneumaToken:~$ !ca`  
`cat /etc/shells`  
`# /etc/shells: valid login shells`  
`/bin/sh`  
`/bin/dash`  
`/bin/bash`  
`/bin/rbash`  
`/usr/bin/tmux`  
`/usr/bin/screen`  
`/bin/zsh`  - here Zshell
`/usr/bin/zsh`  
`finney@PneumaToken:~$`  
  
`finney@PneumaToken:~$ chsh -s /usr/bin/zsh`  
`Password:`  
  
`finney@PneumaToken:~$ grep finney /etc/passwd`  
`finney:x:1001:100::/home/finney:/usr/bin/zsh` - now shell changed to Zshell    
`finney@PneumaToken:~$`  
  
`finney@PneumaToken:~$ chsh - s /bin/bash` - to change it back to bash  
  
`finney@PneumaToken ~ % prompt -l`  - to list prompt colour schemes  
`Currently available prompt themes:`  
`adam1 adam2 bart bigfade clint elite2 elite fade fire off oliver pws`  
`redhat suse walters zefram`  
`finney@PneumaToken ~ %`  
  
`finney@PneumaToken ~ % prompt adam1` - to change the colour scheme 
  
  
***
####Bash History
`finney@PneumaToken ~ % `mkdr dir1  
  
`finney@PneumaToken ~ % pwd` - shows in which folder you are  
`/home/finney`  
  
`finney@PneumaToken ~ % ls` - lists the folder contents  
`EthereumCourse  Inbox  node_modules  package.json  package-lock.json`  
  
`finney@PneumaToken ~ % ls -a`- lists the folder contents & hidden files (.filename)  
`.              EthereumCourse  node_modules               .zcompdump`  
`..             .gitconfig      .npm                       .zsh_history`  
`.bash_history  Inbox           package.json               .zshrc`  
`.cache         .nano           package-lock.json`  
`.config        .node-gyp       .sudo_as_admin_successful`  
  
`finney@PneumaToken ~ %`  !?usr - finds in the history the directory the command was associated with regardless of where you currently are  
  
`finney@PneumaToken ~ % mkdir fun ` - create a directory named fun  
`finney@PneumaToken ~ % cd !$` - !$ uses bash history to recall the name fun  
`cd fun`  
`finney@PneumaToken ~/fun % `  
  
'finney@PneumaToken ~ % history' - displays your command history  
  
`finney@PneumaToken ~ % HISTCONTROL=erasedups` erases duplicates in your command history  

`finney@PneumaToken ~ % history -c` - clears your command history  

`finney@PneumaToken ~ % history -w` - then writes blank over your cleared your command history  
  
[Ctrl]+[R] - reverse search command history then either [Enter] to run the command [Esc] to edit the command
  
***
#### Summary
* Physical & Pseudo consoles
* Remote connections with SSH & telnet
* Shells
* Bash History
  