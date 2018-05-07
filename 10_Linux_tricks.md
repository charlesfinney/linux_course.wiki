## Linux Tricks
install the following 
# z
`$ vim ~/.zshrc  `  
`plugins=(brew git mercurial mvn osx sbt scala vi-mode z)`  
  
https://github.com/rupa/z  
  
# youtube-dl
A cross-platform tool to download videos from YouTube and Vimeo
  
`sudo pip install --upgrade youtube_dl`  
  
# shellcheck
shellcheck my-script warns of bad code
[Gallery of bad code](https://github.com/koalaman/shellcheck/blob/master/README.md#user-content-gallery-of-bad-code)  
  
# multitail
`apt-get install multitail`  
  
[Multitail features](https://www.vanheusden.com/multitail/features.php)  
  
`multitail -CS apache "$TOMCAT_HOME/logs/catalina.out" "$HOME/.jrebel/jrebel.log"`  
  
# tree
displays dirtory tree  
[tree](http://mama.indstate.edu/users/ice/tree/)  
  
`apt-get install tree`  
  
`tree -ah --du.`  
  
# HTTPie
https://httpie.org/  
  
`apt-get install httpie`  

# Pandoc
 a universal document converter  
[Pandoc](https://pandoc.org/)  
  
`pandoc -f markdown -t html blogpost.md &gt; blogpost.html`  
  
# Moreutils
collection of cool tools  
[moreutils](https://joeyh.name/code/moreutils/)  
  
* chronic: runs a command quietly unless it fails
* combine: combine the lines in two files using boolean operations
* ifdata: get network interface info without parsing ifconfig output
* ifne: run a program if the standard input is not empty
* isutf8: check if a file or standard input is utf-8
* lckdo: execute a program with a lock held
* mispipe: pipe two commands, returning the exit status of the first
* parallel: run multiple jobs at once
* pee: tee standard input to pipes
* sponge: soak up standard input and write to a file
* ts: timestamp standard input
* vidir: edit a directory in your text editor
* vipe: insert a text editor into a pipe
* zrun: automatically uncompress arguments to command  
  
