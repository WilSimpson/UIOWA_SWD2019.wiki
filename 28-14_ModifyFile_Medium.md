[Portfolio Home Page](Home)

### Problem Statement
Modify Exercise 28.13 to allow the client to modify the contents of the file and send the file back to the server for storage. The user can edit the file in a JTextArea, then click a save changes button to send the file back to the server.

### User Documentation
To start the file editing application compile and run `ModifyFileClient`. To start the server compile and run `ServerTest` for an example file server. Start typing what you would like to save in the file editor. If you would like to open an existing file select *File -> Open..." and select a file you would like to open. To start a new file without saving select *File -> New*. To save the file to the server select *File -> Save* and the file will be stored locally in memory on the server.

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

[Click Here to View JavaDocs](http://localhost:8000/wsimpson/IntellijProjects/wsimpson_swd/oral_exam2/28-14_ModifyFile_Medium/doc/)

### Source Code

[Link to the source code](https://class-git.engineering.uiowa.edu/swd2020/wsimpson_swd/tree/master/oral_exam2/28-14_ModifyFile_Medium/src)