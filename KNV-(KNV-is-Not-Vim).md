KNV (KNV's Not Vim)
===
It's the 21st century, and what did we learn from the last several decades? 

*People. Love. Text editors.* 

The why
-------
With the advent of VS Code, it would seem the the development world has long forgotten the bliss that is being able to code in a well organized, low profile, purely terminal-focused text editor. While `vi` and `vim` are powerful and effective, their architecture is a little outdated seeing as it doesn't support multi-threading. Not to mention the learning curve of understanding the keymapping for functional use can be a little intimidating. `nano` and `emacs` on the other hand are either too simple or too bulky, eventually leaving developers to turn to the GUI side to get more bang for their bulk. 

The what
--------
KNV will be a lightweight text editor with the simplicity of `nano` and the elegance of the most plugin-packed version of `vim` you've ever seen. It will include:
- an open source linter for syntax checking 
- syntax highlighting
- support for multithreading the editing of large files 
- intuitive keyboard shortcuts will a gentle learning curve

The interface would be: 
- a TUI (terminal user interface) developed in either `urwid` or just plain old `ncurses`. 

The development language would be:
- Python 3.x

The who
-------
* Chris Kitras
* Jared Huch
* Stephanie Ashby