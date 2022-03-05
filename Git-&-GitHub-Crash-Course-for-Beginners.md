This document is based on learning in YouTube channel: https://www.youtube.com/watch?v=SWYqp7iY_Tc

# What is GIT?

Version Control System for tracking changes in computer files
* enables distributed version control
* coordinates work in btw. multiple developers
* shows who made what changes and when
* enables to revert back at any time
* local & remote repos

# Concepts of GIT

* keeps track of code history
* takes "snapshots" of files
* able to give decision when to take a snapshot by making a "commit"
* able to visit any snapshots at any time
* able to stage files before committing

# Basic Commands

* `git init` -- initialize local git repository
* `git add <file>` -- add file(s) to index
* `git status` -- check status of working tree
* `git commit` -- commit changes in index
* `git push` -- push to remote repository
* `git pull` -- pull latest from remote repository
* `git clone` -- clone repository into a new directory

# Use of GIT
* `git config --global user.name 'Sabahattin Erdem Turanlioglu'`
* `git config --global user.email 'erdem.turanlioglu@boun.edu.tr'`
* `git add index.html` -- adds the "index.html" to the staging area
* `git status` -- to check to see the staging area
* `git rm --cached index.html` -- both files are untracked
* `git add *.html` -- adds all file with extension .html
* `git add .` -- adds all files into staging area
* `git commit` -- opens "vim editor", then to activate the typing need to click "I" to open insert mode

