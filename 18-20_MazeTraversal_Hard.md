[Portfolio Home Page](Home)

### Problem Statement
The gird of #'s and dots (.) in figure below are a two-dimensional array representation of a maze. The #s represent the walls of the maze, and the dots represent locations in the possible paths through the maze. A move can be made only to a location in the array that contains a dot. Write a recursive method `mazeTraversal` to walk through mazes like the one in figure below. The method should receive as arguments a 12-by-12 character array representing the maze and the current loaction in the maze (the first time this method is called, the current location should be the entry point of the maze.) As `mazeTraversal` attempts to locate the exit, it should place the character x in each sqaure in the path. Program the method to display the maze after each move so the user can watch as the maze is solved. The final output of the maze should display only the path needed to solve the maze--if going in a particular direction results in a dead end, the x's going in that direction should not be displayed.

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

[Click Here to View JavaDocs](http://localhost:8000/wsimpson/IntellijProjects/wsimpson_swd/oral_exam2/18-20_MazeTraversal_Hard/doc/)

### Source Code

[Link to the source code](https://class-git.engineering.uiowa.edu/swd2020/wsimpson_swd/tree/master/oral_exam2/18-20_MazeTraversal_Hard/src)