There is an issue with some applications in linux not communicating a copy or paste event to the vncserver correctly. To resolve this and make the clipboard work as you expect install autocutsel. Then add the following line to your .vnc/xstartup file. 

autocutsel -s PRIMARY -fork 

