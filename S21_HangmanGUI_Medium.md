[Portfolio Home Page](Home)

### Problem Statement
The GUI must include the following:
* A place to enter the word to be guessed.  This needs to be hidden in some way so the guesser cannot see it.
* The number of guesses the guesser has left
* The incorrect letters guessed so far
* Place for the guesser to enter in letters
* Readout for displaying the number of characters in the word and which ones the guesser has guessed.
* Indication of when the game is over.
* The GUI must progressively draw the hangman diagram as the guesser guesses wrong letters.  You must use either the Java Graphics or Graphics 2D class (see Chapter 13 in the 10th edition). At a minimum, this needs to be a simple stick diagram as [shown here](https://en.wikipedia.org/wiki/Hangman_(game)).


### User Documentation

### Developer Documentation
UML Diagram:

### JavaDocs

The java documents are served from a local web server on this machine. To start the web server, navigate to the directory immediately above where the source code is checked out (i.e. \~/git ) and then use "python -m SimpleHTTPServer" in that directory.

```shell
cd ~/git
python -m SimpleHTTPServer&
```

Note: if you are running python 3 (which you can check via opening a terminal and typing: python --version), then the command is:

```shell
python3 -m http.server
```

[Click Here to View JavaDocs](http://localhost:8000/wsimpson/IntellijProjects/wsimpson_swd/oral_exam2/S21_HangmanGUI_Medium/doc/)

### Source Code

[Link to the source code](https://class-git.engineering.uiowa.edu/swd2020/wsimpson_swd/tree/master/oral_exam2/S21_HangmanGUI_Medium/src)