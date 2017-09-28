# Version Control: Git ja GitHub

Git is a version control system, which enables storing and publishing code. It remembers the state of the code in different steps of the project, so that one can return to a previous state, if something goes wrong in development. Git does not only keep a backup of one's code but also facilitates participating in other people's projects according to the open-source principles, which emphasise openness and collaboration. GitHub is a service which stores Git-projects. Git and GitHub are used in our university in solo and group projects and are also common in the working life.

# 1. [GitHub]
If you didn't create a GitHub account on the first week or install Git, do it now. Git is already on all of the department's computers as well as all Ubuntu installs. You will be building a sort of portfolio on GitHub, so make sure to choose a neat username.

# 2. [ssh-git]
If you didn't do the [ssh-key-task](https://github.com/HY-TKTL/lapio-2017/wiki/Computing-Tools-for-CS-studies-exercises-week-3:-Remote-access-&-shell-scripts-in-Linux#ssh-keys) in week 3, do it first. GitHub also has good [instructions](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) for generating a ssh-key

Add your public key to GitHub, if you haven't already, so using Git gets easier.[Instructions by GitHub](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

You can also print the contents of a file to the terminal with the command `cat filename` and copy it from there if you do not want to install the program suggested in the first part of the GitHub-instructions.

# 3. [email]
Configure your name and email address to Git, so the changes you make can be associated with your account. GitHub has [instructions]( https://help.github.com/articles/setting-your-commit-email-address-in-git/) for that as well. If you want to keep your email private, GitHub offers a special [noreply-email]( https://help.github.com/articles/about-commit-email-addresses/).

 **Read the Note!** The form of you noreply-email depends on when you created your account. If you signed up on this course you have to set your email to private in your settings to get your noreply-email.

# 4. [git-init]
Let's create our own project and learn more about Git.
Open the terminal and create a new folder.
Then run `git init` inside the folder, which creates a hidden subfolder `.git`. When you now run `git status` you should have the words `On branch master` printed out.

If you're not used to using the vim-editor, switch nano to be the default editor: `git config --global core.editor nano`.

In Windows use notepad instead of nano.

# 5. [git-repo]
Create a new project (a repo) on GitHub. If haven't gotten your [student-pack](https://education.github.com/)(which you probably should, it's a good deal), or you're not paying for using GitHub, your repo has to be public. **Don't initialize a README or a license.** You should have a these two in all your code projects, but in this example they would just cause problems when configuring the remote.

[Instructions once again from GitHub](https://help.github.com/articles/creating-a-new-repository/). 
Add your GitHub-remote to your project [like this](https://help.github.com/articles/adding-a-remote/).

If your SSH key is connected to GitHub, you can use `
git@github.com:USERNAME/REPOSITORY.git` instead of the HTTPS URL when setting your remote. Then you will use your SSH-key passphrase to use GitHub from the command line.

# 6. [add-to-commit]
Information is added to Git in commits. A commit as a sort of package of changes. One can think of it as a new step towards a finished project. For example in programming, adding a new functionality is natural to wrap up in a single commit.

Create a new file `lapio_week4.txt` in your project. See `git status` afterwards. If the file is in red (`Untracked files` or later `Changes not staged for commit`), changes in it is not being added to the next commit. A change can be added to the next commit with the command `git add [file here]` (don't forget to fill your filenames with the tabulator).

After adding the file, by running `git status` you'll see the file under the header `Changes to be commited`.

Next, add at least 3 rows of text to your `lapio_week4.txt`. With the command `git add -p` you can choose which changes will be added to the next commit. Unfortunately the command does not detect changes in `Untracked files` (as shown in `git status`) such as new files, so you should make sure to add them manually. Once a file has been added to github, its changes are tracked. Add your changes.

`git status` is an extremely useful command, which tells you the current state of your project. Keep running it to check what you have already added to the next commit (they'll be shown in green). **Don't add anything secret to Git. Even if you remove it in the next commit, it stays in Git's history and can be seen on GitHub**

If you've added something to Git by accident, how do you get it out of a commit? Hint: `git status` helps.

# 7. [git-commit]
In the last exercise we chose what to add to the next commit. Next we'll wrap up the commit to a neat bundle. Every commit has a header, which describes shortly what was done after the last commit. Create a commit with `git commit -m "this is my header" and describe clearly (in under 50 char) what you did since the last commit. By leaving out the `-m`, a text editor will open and you'll be able to write a longer message under the header.

# 8. [git-push]
Once your commit is created, you can publish it by pushing it to GitHub.
Run `git push -u origin master` to share your changes. The command configures that you push to and fetch from the master-branch of the remote `origin` (which you defined in [git-repo]). From now on `git push` is enough. Check that your changes are shown in GitHub.

# 9. [git-pull]
There are now two versions of the same project: the one one your computer (local) and the one on GitHub (remote). Let's see what happens, if these to states don't always stay exactly the same.

Let's start by making changes to the project via GitHub. You can edit your files with by pressing their names and the pen icon on your right. Add a new line of text to `lapio_vko4.txt`, for example tell, which was your favorite week, and create a commit by pressing the green button (you can also customize a message). Can you see these changes on your computer? Run
```
git fetch
git status
```
`git fetch` gets the most recent state of the project from GitHub, but doesn't make any local changes, **From now on, if `git status` seems to print out-of-date information, run `git fetch` first.**

The changes are not on your computer, but Git can tell, that there are some changes on GitHub, that you don't have yet (hence the `Your branch is behind 'origin/master'`).

Get the changes from GitHub with `git pull`.

# 10. [stash]
Let's see what happens, if there is some information on GitHub that you don't have locally, and some local info that is not on GitHub.

Again, add text to `lapio_week4.txt` via GitHub. Add some changes locally as well, and tell this time which has been your favorite exercise. However, don't create a commit or edit the same lines in GitHub and locally.

Try pulling from GitHub. It won't work, because you have **uncommited** local changes. In these situations you can put your changes away momentarily in the stash with `git stash`. Open `lapio_week4.txt` without changing anything, can you see your favorite exercise? Also run `git status`, are there any staged changes? All local, uncommited changes are hidden in the stash, and you can pull. You can retrieve your changes with `git stash pop`. Check that your fave exercise is back in `lapio_week4.txt`.

If "CONFLICT" is printed out, you'll get help from the exercise 12.

To stash untracked files, the command must be run with the option `-u`.

# 11. [merge]
We'll keep on playing with two parallel states.

Commit your local changes.

Create a new file `new_file.txt` in GitHub and write just about anything you please inside. Edit the file `lapio_week4.txt` on your computer and commit the changes.

Try pushing your commit. That won't do (`failed to push`), the hint tells why. You cannot push because GitHub has some changes, that you don't on your computer. Pull to update your local state.

Running the command works differently than before: a text editor opens with the text `Merge branch 'master' of ...`.

Git has compared your local commit to the one on GitHub, and concluded that they can be both be used at the same time (i.e. they don't exclude each other). This is an automatic merge commit. Now Git wants you to give the commit a message and is offering you a suggestion. Finish your commit by saving the message.

Now the command `git status` prints that you have made 2 commits (`ahead by 2 commits`). There's the one where you wrote about your favorite exercise, and the other is the merge commit. If creating an additional commit seems ugly to you, you can run the command with the option `--rebase`, when the local commit will be placed on top of the local one, an no merge commit is created.

# 12. [merge-conflict]
When working on a group project, sometimes two coders change the same row. How will Git then know, which change should be kept? Well, it doesn't, and that's why someone has to resolve these conflicts.

Make changes to the file `lapio_week4.txt` on the line 3. To be absolutely clear, you can write something along the lines of `greetings from GitHub`. Then edit the _exact_ same row on your own computer (maybe `reporting from your computer`) and commit.

What does `git status` print now? Try pulling the changes from GitHub.

You get:
```
Auto-merging ...
CONFLICT (content): Merge conflict in lapio_week4.txt
Automatic merge failed; fix conflicts and then commit the result.
```

`CONFLICT` tells which files contain the conflicting changes. Open the file, and you'll see something weird:

```
<<<<<<< HEAD
reporting from your computer
=======
greetings from GitHub
>>>>>>> baaf2c96cw031e11138d42c1a35065b9bf8b4400b
```

Mutually exclusive commits are separated with the characters <, > and =. HEAD means the current commit, and the suscpicious character-combination is a hash identifying the commit fetched from the remote. More sophisticated editors such as VSCode allow resolving conflicts with a single click, otherwise the only option is to remove the rows you don't want to keep. Choose whatever you please or add some new text, but in all cases, remove the lines starting with  <, > or =.

Then run `git status`.

Git will remind you that you are currently resolving conflicts. Add your solution, check `git status` and commit (Git will once again suggest a header). What does `git status` print? Push your changes.

# 13. [issue-fork-pull-request]
Some problems are best noticed by the end users. GitHub enables creating an issue for a project, where you can tell about the problems you've encountered when using the software. However, if you know a solution to the problem, you can suggest it to the project owner.

During the first week we cloned an existing repo. To be able to publish (push) changes to the project, the project owner should add the cloner as a [collaborator](https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/).

However there is antoher way to suggest changes: forks. When you fork a project, you add a copy of it as your own repository. You can clone and push to this clone as you please, independently from the original owner.

If the changes you make to your own fork are so good you would like them to be a part of the original project, you can make a [pull request](https://help.github.com/articles/about-pull-requests/). Then the original owner can merge your changes, if they wish.

Find some open source project (for example [Google's Guava](https://github.com/google/guava) tai [VarjoCafe](https://github.com/orfjackal/varjocafe)) and dig inside it. Find its README and license, and see what they contain. Check out the issues, commits and pull requests of the project as well as the statistics on the collaborators.


This was just a scratch on the surface of all the possilibities of Git. If you are an accustomed user of Git, make sure to dig even [deeper](https://github.com/git-tips/tips). As a beginner when working in groups with Git it's easy to lose and break code - if you're lost, don't hesitate to ask for help, and don't run commands without knowing what they do! You learn Gith best by using it, so don't give up and delete your repo after every fail.

# 14. [Feedback]

Give out anonymous [course feedback](https://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta?kieli=en)!!  You’ll get an exercise point!

This is the end of the exercises.

There's no course exam, only a mandatory self assessment. Do it [here](https://goo.gl/forms/wUqHELEcab9EaeUu1) in order to get a grade from the course. The deadline is 1.10.!

# Checkpoint

Last week we had a couple of risky exercises. It is possible that you have abandoned cronjobs running around paja computers & some shady unprotected ssh keys in your home dir. Or maybe your .htaccess file has slipped into the wrong dir and prevents the world from seeing your website. Let us get these fixed.



1. Check that you have applied a passphrase to your ssh key.
2. Check that you have no cronjobs running.
3. Check that your home dir is not gigantic due to the wget-images script. If you have large files / directories that are not useful to you, delete them all.
4. Check that your cs home folder's rights are OK according to last week's exercise [chmod-redux]

Check your points on https://lapiostats.herokuapp.com and tell a paja-instructor or email the course lecturer if something is off.

Have a very lovely autumn and cheers for your other ongoing studies! Remember to thank the paja instructors if they were of assistance.
