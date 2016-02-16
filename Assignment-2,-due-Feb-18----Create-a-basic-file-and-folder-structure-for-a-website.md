## Assignment

Create a new git and Github repository for a website. Build a basic website file and folder structure  ***using the command line***, including a css and javascript folder, along with an index.html at the root of the main directory. Within the js folder, create an app.js file. Within the css folder, create a style.css file. In the README file of the repository, post the commands you used to create the basic folder and file structure using the command line.

Folder structure should look like:
```

├── js
|    - app.js
├── css
|    - style.css
├── index.html
├── README.md
```

Here's an [example](https://github.com/aaackerman/new_repo_test) of what this should look like.

Once you've finished making your files, initialize a new github repository. Add your files, then create a commit and push it up to a new remote repository on GitHub. I've included a few references to help you get going below. All notes and slides from last class can be found at the url listed on the main page of this repository.


## Resources & Commands
```
pwd
=> User/AAAckerman/new_school 
=> prints the working directory, or where you are in your file system

ls 
=> index.html images css
=> list directory contents, see what folders and files are in your current location

cd path/to/folder 
=> change directory, moves you from one directory to another

cd .. 
=> ".." stands for going 'up a level', it takes you one step out of the folder you are in

cd ~ 
=> "~" is a shortcut for taking you to your user (main root) folder

cp file_to_copy.html file_to_create.html 
=> copies the first file to the one with the second name

mv file_to_move.html where/to/move 
=> moves the specified file to the specified directory

rm file_to_remove.html 
=> removes the file (dangerous!)

Git commands

git init
=> initializes a git repository (not on github yet)
=> only need to do this once per project/main folder

git status
=> displays files that have changes, or are untracked

git diff
=> displays exactly what changed within the files you altered

git add .
=> adds all changed files in your current directory (.)
=> if you only wanted to add files in the images directory, you would do something like: git add images/

git commit -m "A commit message, to specify what changed"
=> Takes a snapshot, or commit, of your revisions

git log
=> displays a list of all of your revision history

Git Hub commands

git add remote origin GITHUB'sURL.github.com
=> Associates your local git repository with a remote location

git push origin master
=> Pushes all of your commits to your GitHub repository
```

## To get your repo on GitHub:
- Click "New repository" on GitHub.com
- Go through the initial setup steps
- If you have not done so already, `git init` to initialize your local code repository
- When it prompts you, enter the commands listed under "push an existing repository from the command line"
![](http://i.imgur.com/MLjTZ1V.png)
- `git add .` (add all of the files you changed, or specify individual files)
- `git commit -m "Message in quotes here"` (commit your changes, take a snapshot!)
- `git push origin master` every time you make a commit


- [Creating Project Pages Manually](https://help.github.com/articles/creating-project-pages-manually/)
- [Stack overflow explanation of making a gh-pages branch](https://stackoverflow.com/questions/20411849/push-local-master-into-gh-pages-branch-on-github)
- [Command Line Cheat Sheet](https://www.git-tower.com/blog/command-line-cheat-sheet/)
- [Try Git CodeSchool course](https://www.codeschool.com/courses/try-git)
- [Git Cheat Sheet](https://www.git-tower.com/blog/git-cheat-sheet/)
- [Practice Git](https://github.com/grayghostvisuals/practice-git)
