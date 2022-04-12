This wiki file will be updated in weekly basis.


# W1 -- Learning GitHub environment

Git & GitHub Crash Course for Beginners

This document is based on learning in YouTube channel: https://www.youtube.com/watch?v=SWYqp7iY_Tc

What is GIT?

Version Control System for tracking changes in computer files

* enables distributed version control
* coordinates work in btw. multiple developers
* shows who made what changes and when
* enables to revert back at any time
* local & remote repos

Concepts of GIT

* keeps track of code history
* takes "snapshots" of files
* able to give decision when to take a snapshot by making a "commit"
* able to visit any snapshots at any time
* able to stage files before committing

Basic commands

* `git init` -- initialize local git repository
* `git add <file>` -- add file(s) to index
* `git status` -- check status of working tree
* `git commit` -- commit changes in index
* `git push` -- push to remote repository
* `git pull` -- pull latest from remote repository
* `git clone` -- clone repository into a new directory

Use of GIT

* `git config --global user.name 'Sabahattin Erdem Turanlioglu'`
* `git config --global user.email 'erdem.turanlioglu@boun.edu.tr'`
* `git add index.html` -- adds the "index.html" to the staging area
* `git status` -- to check to see the staging area
* `git rm `--cached index.html -- both files are untracked
*` git add *.html `-- adds all file with extension .html
* `git add .` -- adds all files into staging area
* `git commit` -- opens "vim editor", then to activate the typing need to click "I" to open insert mode

Git For Ages 4 and Up

**The first topic ** is to understand the git environment, which is clearly well defined in "Git For Ages 4 and Up"(https://www.youtube.com/watch?v=1ffBJ4sVUb4)

Main words to familiar with: "init", "clone", "diff", "log", "status", "add", "commit", "checkout", "branch", "merge", "push" and "pull"

Directed Acyclic Graph

Simply it means, a conceptual representation of a series of activities.

`git init` 

when you in a repository, git has done created .git/ (git directory) it is the empty git repository

`git add`

add writes things to the repository

`git commit`

has taken what it is already written to the repository and created a commit object, which has an ID and it puts a label on it: "HEAD" and "MASTER"

"What get has stored is the copy is file, and when edit and save it, git still has original file The difference is what's on the disk and what's in the repository. So, when add functions is used, it generates a new node in the system. Later, commit function add labels in this node."

`git branch`

adds new label in the node

`git merge`

carries the labels into the most upper node

`git reset`

moves the current label arbitrary

`rebase`

moving a sequence of commits to a new base of commits

`git push`

to upload local repository content to a remote repo capable of overwriting changes; caution (!) should be taken when pushing. git push <option> [<Remote URL><branch name><refspec>...]

`git fetch`

to download contents from a remote repo

`git pull`

to fetch and download from a remote repo and immediately update the local repo to math with the latest content

`git clone`

a local copy of remote repository it accesses the repo through a remote URL

`tag`

are references that point to specific points generally used to capture a point in history that is used for marking the version

Difference btw. clone and pull?

clone --> making copy of the repo in used system
fork --> copying repo from GitHub account
pull --> fetching latest version repository


# W2 -- First project with Django

Start using Django

Django enables to take web applications from concept to launch in a matter of hours.

* fast paced
* enables to work with different sources
* secure
* scalable
* versatile

Documentation for MacOS

creating environment -- `python3 -m vent .`
activating the environment -- `source bin/activate`
installing Django -- `pip install django` (it installs the necessary version for the env 'generally 4 or higher')
database set up (PostgreSQL) 
* in created env, the env should be activated firstly. 
* Then, any project should be started in the env. 
* control for the env with `python manage.py runserver`
* open pgAdmin4 for creation of DB in the PostgreSQL
* setting.py update with relative PostgreSQL needs
   * NAME
   * USER 
   * PASSWORD 
   * HOST
   * POST

* migrate the table `python manage.py make migrations`
* `pip install psycopg2-binary` for the PostgreSQL connection
* `python manage.py migrate` -- to update the server with changes

# W3 -- Requirements elicitation

Project topic: creating co-learning platform

For this purpose there will be need to know the requirements of the web application.

* Will it work with any device?
* Is it secure?
* Is it accessible?
* Does platform provide analytics?
* Does platform provide user feedbacks on a specific course?
* Does platform provide recommended courses for the user?
* Is the system be reliable?
* Will the system be free?
* Will users can create learning rooms to enhance their learnings?
* Does platform provide forums for discussions?
* Will courses be in video format?
* Will courses have subject related exercises to increase the learning?
* Can user take notes into the platform while having lecture?
* Can user import/export files?
* Will system provide to course instructor to update the course material?
* Will system provide to download the course material?
* Will system show users to progress in that course?
* Will system send notification to user as a reminder to continue that course?
* Will courses have any due date to finish it?
* Will courses have curriculum of subjects?
* Will platform have any designed courses for any professions?
* Will platform sustain any certificate as a proof of course has finished?
* Will course have any graduation exam on regarding to achieve a certificate?

# W4 -- Requirements analysis & scenarios & basic mockup designs

Requirements:

* The system shall support web.
* The system shall have an easy registration.
* The system shall have scheduling future for meetings.
* The system shall provide users to ask & answer to the questions.
* The system shall provide voting feature.
* The system shall have user profiles that users can edit with informations.
* The system shall have crowd filtering for false information and harassment.
* The system shall have collaborative editing in the channels.
* The system shall have searching system for to search specific subject in the main page.
* The system shall have searching system for to search subjects in the channel.
* The channels shall support file sharing with the limit of 25 MB.
* The channels shall have multimedia message sharing.
* The channels shall have unlimited member.
* The web application shall have a learning tracking system by personnaly created quizzes.
* The web application shall enable users to create badges on achievements.


Scenarios that can be observed in the created co-learning platform:

1. Source sharing
In room, people may share unrelated sources with the others. And this may create a complexity on searching the needed source
or every added source may notify people too much.

2. Spams
Some people, who are unrelated with the space, may enter the area for advertisement purposes.
These kind of people just different kind of announcement, which may affect the working in the environment.

3. Silent users
In room, the participation is important to sustain and when it is a co-learning platform, people contribute the space with 
their knowledge to help other people to learn & understand more on the space subject.

4. Room creation
There won't be any room beside than learning

5. Document sharing / file extensions
The files should be unchangeable format, while the information should be remain for others who will use in future.
Also, source should have some important features, such as DOI number, type of paper before share. It is important to have trustful information.

6. Link sharing
Platform should enable to share links, but of course links should not contain any corrupted information

7. Mapping tools for to save the discussion notes
Tools should be added to the space and these tools should have different kind of features to highlight important notes, such as different use of colors, different typing styles, diagrams, bulletins etc.

8. Team meeting scheduler
One of the most effective way to learn is to have group discussions, so that the group members should set a weekly meetings to gather and discuss on week's subject, for that reason there may be need of a scheduler and a video chatting extensions.
While video chatting, there may be need to screen sharing, note taking tools to save the ideas or show it to the others.
Meanwhile, the chatting feature is also important to discuss not just with a voice or also in text.
Finally, polling can be necessary to get member feedback on specific discussions to see what is the general idea on the subject.

There will be potential updates on the mock-ups...
Main diagram:
![MockUp1](https://user-images.githubusercontent.com/75537017/161258029-c24f92fe-fe6e-438f-a3fb-87a1dc191c84.png)
First update:
![MockUp_updated](https://user-images.githubusercontent.com/75537017/161258033-ef35711f-d428-4778-95a1-c473f1c5814b.png)
Additional mockup design, Notification page:

![MockUp_notifications](https://user-images.githubusercontent.com/75537017/162019851-daa634cd-4ed5-43b7-a643-1da46644bf9b.png)

Messaging page:

![MockUp_messagingpage](https://user-images.githubusercontent.com/75537017/162020050-5f640f32-83cf-4f10-abb6-0caebb69405a.png)

Help desk page:

![MockUp_helpdesk](https://user-images.githubusercontent.com/75537017/162020115-cd0a20d0-3985-4b99-abbe-3f382ad10480.png)

# W5 -- Software designs / Use case, Class and Sequence diagrams

* Milestone submission.
* Previous work has been summarized in the milestone report.
* Additionally, the software design document is created. 

***

* Use case diagram of co-learning platform

![UseCaseDiagram](https://user-images.githubusercontent.com/75537017/162016388-cc532edc-6ce1-436f-bf5f-c5d0c3e4b3eb.png)

* Class diagram

![ClassDiagram](https://user-images.githubusercontent.com/75537017/162016464-9061ea3e-add5-401f-b349-d3d4dd90e11a.png)

* Sequence diagrams with related all actions explained

1. Registration

![SequenceDiagram_registration](https://user-images.githubusercontent.com/75537017/162016555-1b69570e-928a-4b4c-bba6-ed550f5aa19a.png)

2. Log-in

![SequenceDiagram_login](https://user-images.githubusercontent.com/75537017/162016755-0fea350f-0e50-4fc0-9ba6-ff0d7527efb2.png)

3. Log-out

![SequenceDiagram_logout](https://user-images.githubusercontent.com/75537017/162016796-31beea6c-f6ad-41fd-b02c-401202d5e497.png)

4. Request to follow users

![SequenceDiagram_requestToFollow](https://user-images.githubusercontent.com/75537017/162020824-f7d0bb98-e37e-438f-b418-77b9d89cbadf.png)

5. Posting new message

![SequenceDiagram_postcomment](https://user-images.githubusercontent.com/75537017/162020922-3888d86b-2db6-490d-8e1a-7427a209eea2.png)

6. Answering messages

![SequenceDiagram_answercomment](https://user-images.githubusercontent.com/75537017/162021089-63c9baa8-6fc6-4e2d-ad18-13f0e7a8810a.png)

7. Open user profile pages

![SequenceDiagram_openprofilepages](https://user-images.githubusercontent.com/75537017/162021132-145d342e-2191-4c52-bd60-244dd045a20a.png)

8. Create tasks & add tagsSequenceDiagram_assigntask_addtag

![SequenceDiagram_assigntask_addtag](https://user-images.githubusercontent.com/75537017/162021312-ed3196f8-180f-4620-a936-05ba2e94c78c.png)

9. Schedule meetings

![SequenceDiagram_scheduler](https://user-images.githubusercontent.com/75537017/162021402-29246c26-e02e-4ddd-998d-91d0af291935.png)

10. Vote

![SequenceDiagram_vote](https://user-images.githubusercontent.com/75537017/162021470-5ce01042-7ed8-435f-a619-3dd1135a0829.png)

11. Messaging & answering

![SequenceDiagram_sentmessage](https://user-images.githubusercontent.com/75537017/162021613-bffbdc73-f6f3-44fe-86ec-8d39e95f2f92.png)


![SequenceDiagram_returnmessage](https://user-images.githubusercontent.com/75537017/162021586-04288bc1-6db3-4d43-882b-c2cccdaf78e2.png)

12. Create ticket

![SequenceDiagram_ticket](https://user-images.githubusercontent.com/75537017/162021693-b266cd66-369f-4c20-a907-8073a6cf103c.png)

