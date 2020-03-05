[Portfolio Home Page](Home)

### Problem Statement
To make things easier for cashiers and also to minimize errors, most modern cash registers automatically calculate the change to be given. In this problem, you will be creating a program to support this feature. In this problem, you must create a program that allows the user to enter in price of an item and the amount the customer paid, and then displays the amount of change to be given.  The program must also display how many of each unit of currency must be given in change. The cash register contains the following currency units:
```
20 Dollar bills
10 Dollar bills
5 Dollar bills
1 Dollar bills
Quarters
Dimes
Nickels
Pennies
```
Initialize the number of available currency units to be random numbers between 0-15.  In this case, you may not always be able to give change in the most efficient manner.  If your program is unable to give the correct amount of change, your program must display an appropriate error message.  Your program must allow the cashier to input many transactions, thus increasing and decreasing the number of each currency unit that exists in the cash register.  Your program must display the current amounts of each currency unit before each transaction so that the user knows how many of each is in the cash register.

### User Documentation

### Developer Documentation

UML Diagram: ![UML Diagram](https://class-git.engineering.uiowa.edu/swd2020/wsimpson_swd/raw/master/oral_exam1/S4_ChangeComputation_Medium/doc/UML.png)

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

[Click Here to View JavaDocs](http://localhost:8000/wsimpson_swd/oral_exam1/S4_ChangeComputation_Medium/doc/)

### Source Code

[Link to the source code](https://class-git.engineering.uiowa.edu/swd2020/wsimpson_swd/tree/master/oral_exam1/S4_ChangeComputation_Medium/src)