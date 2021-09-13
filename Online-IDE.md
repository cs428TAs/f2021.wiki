## Description
A simple web app to write and run code. We'd probably target Python first, but we should build it in such a way that we could easily add additional languages.



## Features
* Write and run Python code in browser
* [Optional] Add additional languages
* [Optional] Add accounts and the ability to save code



## Technologies?
* Frontend: Typescript or Javascript with vanilla HTML/CSS (no framework necessary)
* Backend: Spinning up a pre-configured language-specific Docker container for each user connection, knowing the "run" command for the language (i.e. `python3 main.py`), with a web socket connection to the client in order to return the output. 



## Interested
* Jared Huch
* Curtis Larsen
* Megan Thornton
* Chris Kitras
* Jason Smith