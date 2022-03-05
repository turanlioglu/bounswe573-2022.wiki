Welcome to the bounswe573-2022 wiki!

**The first topic ** is to understand the git environment, which is clearly well defined in "Git For Ages 4 and Up"(https://www.youtube.com/watch?v=1ffBJ4sVUb4)

Main words to familiar with: "**init**", "**clone**", "**diff**", "**log**", "**status**", "**add**", "**commit**", "**checkout**", "**branch**", "**merge**", "**push**" and "**pull**"

Directed
Acyclic 
Graph

Simply it means, a conceptual representation of a series of activities.

## get started

### init
`git init`
> when you in a repository, git has done created .git/ (git directory)
> it is the empty git repository

## get stuff done

### add
add writes things to the repository

# commit
has taken what it is already written to the repository and created a commit object, which has an ID
and it puts a label on it: "HEAD" and "MASTER"

"What get has stored is the copy is file, and when edit and save it, git still has original file
The difference is what's on the disk and what's in the repository. So, when add functions is used, it generates a new node in the system. Later, commit function add labels in this node."

### branch
adds new label in the node

### checkout
switches which branch it's going to advance when committed


***

* Every ID is unique
* Every commit is unique

## Stating area or Index or Cache

the area when add something, it allows commit(s) function.


***

Basic "git" flow

* branch feature
* checkout feature
--> --> --> --> --> --> -->
edit - test - add - commit - merge master - test
<-- <-- <-- <-- <-- <-- <--
* checkout master
* merge feature

### merge
carries the labels into the most upper node

### reset
moves the current label arbitrary

***

## Branching model
merging can vary in this situation, because it is diverged. And now it is two different things (branches)
So, it cannot merge as previous
> "git notices the difference, and asks for the commitment" 
> Earlier, the process was fast-forward. Easily merge "Feature, Master, Head"
> But now, "Feature" and "Master, Head" are in different levels.
> Commit cannot change, due to it is a new log.

## rebase
moving a sequence of commits to a new base of commits

## work with others

### push
> to upload local repository content to a remote repo
capable of overwriting changes; caution (!) should be taken when pushing.
`git push <option> [<Remote URL><branch name><refspec>...]`

### fetch
> to download contents from a remote repo

### pull
> to fetch and download from a remote repo and immediately update the local repo to math with the latest content

### clone
a local copy of remote repository
it accesses the repo through a remote URL

Difference btw. clone and pull?

* clone --> making copy of the repo in used system
* fork --> copying repo from GitHub account
* pull --> fetching latest version repository

### tag
are references that point to specific points 
generally used to capture a point in history that is used for marking the version







