# Github
This section covers the code repository GitHub. GitHub is one of the most popular code repositories used.  

First you will need to go to GitHub.com and create a new account if you have not already done so. After that you can get to the main page of GitHub by clicking the <img src="./resources/octicon-mark-github.png" width="25"> icon at the top left side of the page.

You will also need to install git on your machine. Install Git from their [official site](https://git-scm.com/downloads)

## Creating repositories
You create new repositories from the main page of github.

click the "New Repository" button:  
<img src="./resources/new-repo.png" width="200">  

On the next page you want to make up a new name, select if it will be public or private and also initialize the repository with a read-me file. In this case we don't want to have to pay for a private repository so choose public, create a new name for your repo, and check the box for "initialize with a read-me".
here is an example:  

----
<img src="./resources/new-repo-form.png" width="600">

----

now click on Create repository to create your repository. This will bring you to your new repositories home page.  
At this point your repository is only located on the remote (inside github.com). What we want to do is sync our computers to the remote repository so that we can start making changes and adding files.

## Cloning a repository
Cloning a repository means you are copying over all the information for that repository to another machine (such as your local machine). This will allow us to start contributing code/files.  

Looking at your repository home page click on the green "clone or download" button: <img src="./resources/clone_button.png" width="125">  
Then copy the https link for this repository.  

Now we need to switch to our console so we can start making git commands.

Create a folder on your machine for you to store all of your git repos in. I like to create a folder on my home directory called `git-repos` but its up to you. Create that location and navigate to it on your console.  

Now we can clone the repo at this location with (remember to replace the URL with your URL):
```
git clone https://github.com/mongoos2006/newRepositoryName.git
```
and then we can change directory into the new repository:
```
cd newRepositoryName
```
You will also need to set up your credentials with Git so that it knows who is pushing changes when the time comes.  
Fill this in with the information you used for your github account:
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

Okay, at this point you are ready to start contributing to this repository.


## Branching
Branching in git is extremely useful and is used extensively to synchronize the work of many developers into the same code base. A branch is basically a copy of the code that only one developer has access to that has the ability to be merged into a shared branch later once the developer is finished with whatever they were working on. In this section we will only talk about branching and we will get into merging and pull requests later.  
<img src="./resources/branches.png" width="500">  

Right now on our repository we only have one branch. Enter this command to list all of the branches:
```
git branch --all
```
You should see an output like this:
```
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
```
This indicates that you have 2 remote branches (under remotes) and you have one local branch "master". Generally you do not need to keep track of all the branches listed here, this can actually be impossible in large development groups. All you need to worry about is the remote shared branch you merge your code with and your current local and remote branches.

The master branch is a very commonly used shared branch and so for this tutorial we will assume this branch is the shared branch. It is important to realize that because it is shared with other developers there is the possibility that your code may conflict with others (even though right now it is just you). This means we will follow the right practices to avoid committing bad code.

So back to our `git branch --all` output. The star is next to the master branch meaning our local machine is on the master branch. This is dangerous because that means we are looking at the code that is in the shared branch. This opens up the possibility of accidentally changing something and creating confusion so lets switch to another branch that only you will be keeping track of (remember we are pretending that we are on a development team and you have others teammates merging code into the master branch).

Create a new branch from the current branch and switch to it with:
```
git checkout -b myNewBranch
```
now run `git branch --all` and you should see your new branch with the star indicating you are only looking your personal copy of the code.  

To switch between different branches you would use `git checkout $BRANCH_NAME` so if we do `git checkout master` we will switch back to the master context and `git checkout myNewBranch` will switch us back. This becomes useful for example if another developer is working on something and they need your help. You can save your changes, switch to their branch, take a look at their code and make some notes, then switch back to your branch and continue working. Another use case is some environments can be built using specific branches.


## Committing, Pushing, Fetching and Pull Requests
Now on to actually making some changes.  
So far everythign we have done with our repo is local. None of it has made its way to the remote repository yet. This means if you look for your new branch on the github website you will not see it. This is because we have not pushed any changes yet. So lets do that.  

### Committing
First thing lets switch to the branch we know is safe `git checkout myNewBranch`. Then Lets load up the source code in a text editor. I Like to use Atom or Sublime but completely up to you. Open up the `README.md` file.  

Inside the readme file should only be.
```
# newRepositoryName
```
Lets make a change to this file to simulate a code change or some addition to the repository. Lets modify my `README.md` like so:
```
# newRepositoryName
with change number 1
```
be sure to save your work.  

At this point we have made a change to an existing file. Git should be aware of this change and to check that lets do a status check.
```
git status
```
you should see an output that includes:
```
modified:   README.md
```
Which means we changed that file, which we did. We want to now tell git that we are happy with this change and we want to save this change to the branch. This is called committing. Think of committing as saving to git. We use the `commit` command to save this change to git. In this case we are only saving one file so it seems trivial but sometimes you have made many changes to many files and maybe you don't want to save all of them. For this reason git requires you to first indicate which files you will be committing with the `add` command.
```
git add README.md
```
This will "stage" the `README.md` file (prepare to be committed). and then we use `commit` to commit to our changes. teh `-m` flag means you will be including a commit message. This is a short messaging indicating what you are changing to the other people in your development team.
```
git commit -m "updated the readme file"
```
and then you should see some kind of output similar to:
```
[myNewBranch ce55026] updated the readme file
 1 file changed, 2 insertions(+), 1 deletion(-)
```

Great! now we have added to our repository. Remember we made this change on `myNewBranch` and not on the master branch. To show this lets quickly switch back to the master branch with `git checkout master`. Open up the `README.md` file and your change should disappear. This is because we did not make the change on the master branch we only did it on the `myNewBranch` branch. Anyway, switch back to your branch with `git checkout myNewBranch` and the change should come back.

### Pushing

At this point we have made a change to our local branch. Again, none of these changes are available to any other machines or located on the github.com site. This is because we have not yet pushed our changes from the local machine to synchronize it with the remote git system.

Pushing our commits from the local computer to git is simple enough. `git push` means we are uploading, `origin` specifies it is a remote branch, and `myNewBranch` means we want the remote branch to be called "myNewBranch":
```
git push origin myNewBranch
```
now run `git branch --all` and you should see an output like:
```
master
* myNewBranch
remotes/origin/HEAD -> origin/master
remotes/origin/master
remotes/origin/myNewBranch
```
Now we see `remotes/origin/myNewBranch` meaning our local branch has been uploaded to the remote git.

Now lets go back to the git repo home page and see if we can see these changes so open this up in your browser.

You should be viewing your README.md file. Around the middle of the page there should be a button for branch: <img src="./resources/branch_button.png" width="100">  
Click that button and "myNewBranch" should be listed, click on that. Now the page should switch to your branch, and you should see your new README.md file "with change number 1". This shows that your code has made its way to the remote system and it is available for others to view or be merged to other branches.

### Fetching
This section covers pulling code changes from the remote onto your machine. To do this we will need to play the role of 2 people. For the sake of simplicity we will make changes through the github UI to simulate the other developer, and then use the console and your text editor to simulate yourself. In this scenario lets assume you are continuing to work on `myNewBranch` and the other developer is working on `theirBranch`. This branch doesn't exist yet so lets make it. On the repo home page switch to the master branch using the branch button <img src="./resources/branch_button.png" width="100">. After that click on the branch button again <img src="./resources/branch_button.png" width="100"> and type in `theirBranch` and click create branch:
<img src="./resources/create_branch.png" width="200">  

This should automatically switch to the new branch. Click on the README.md file listed in the repo, then click on the edit icon <img src="./resources/edit_file.png" width="200"> . Now we can make changes as if we are the other developer. An important thing to note here is that we created a branch based off the master branch (switched to master first) so our changes are not visible to their branch. They have been working parallel to you so this makes sense. Now as the other developer (in the git UI) lets add something to the README.md file:
```
# newRepositoryName
with change from the other developer
```
At the bottom of the page click on the "Commit changes" button. Now the other developer has added a piece of code to their person branch. And because we made this change directly in the UI this branch is automatically in the remote git.

Lets switch back to your command line and take a look from your perspective.
First run:
```
git branch --all
```
You should not see the other developers branch yet because we need to update our local git information. This can be done with the `fetch` command this basically download all the information from the remote git without overwriting anything on your local branches:
```
git fetch --all
```
you should see an output like:
```
From https://github.com/mongoos2006/newRepositoryName
 * [new branch]      theirBranch -> origin/theirBranch
```
so now run
```
git branch --all
```
and you should see `origin/theirBranch`.  
We can now switch to theirBranch:
```
git checkout theirBranch
```
this will do two things: checkout the code from the remote branch, and create a local version of the branch also called "theirBranch". So now `git branch --all` will show a new local branch "theirBranch" with a star next to it.  
Take a look at the README.md file and you should see:
```
# newRepositoryName
with change from the other developer
```
Perfect! now we can see the other developers code.  
Lets switch back to our own code so we don't get confused.
```
git checkout myNewBranch
```

### Pull Requests
Okay so now we have 2 developers both working on separate branches `theirBranch` and `myNewBranch`. Also remember we have a shared branch called master. the master branch in this case is the single source of truth. Only finished code makes its way to the shared branch. In a lot of development teams there are procedures to follow before your code is allowed anywhere other than your own personal branch (local or remote). Lets assume in this case YOU ARE finished with your code ("with change number 1") and you want to move this into the master branch (publishing more or less). This is done with a Pull Request. I find this term a little misleading but basically its a request to pull code from YOUR branch INTO the shared/master branch. There are many ways to do this but generally it is done through the Git UI. So lets go to the repo home page and take a look.  

Around the middle of the page click on new pull request: <img src="./resources/pull_req_button.png" width="150">  
Set the base to `master` and compare to `myNewBranch`. You should see:
```
 Able to merge. These branches can be automatically merged.
```
Then click on "Create pull request" <img src="./resources/create_pull_req.png" width="150">  

At this point there is the option to do a lot of things like assign the request to a supervisor or ask other developers to peer review. This also allows for other to comment on the code in case any changes need to be made.  
We will assume all procedures have been followed and you are ready to merge your code.  
Click on "Merge pull request" and then "Confirm merge" to merge the code from "myNewBranch" into the Master branch. You can now go to the home page of the repo, switch to the master branch, and you will see "with change number 1". It is important to note that at this time this merge only exists in the remote version of this branch and ti does not exist on your local machine.

There are a few gotchas here. The code was successfully merged but this assumes that nothing in the master branch has changed since you first started working on your branch. Remember at the beginning we made your branch FROM the original master branch. This means we got a snapshot of master at the time `myNewBranch` was created. What if since then a lot of changes have occured? Well lets simulate that.  

We already merged the code from `myNewBranch` into `master` with a pull request. So lets now do another pull request with `theirBranch` into the master branch. This means the master should have both changes from both developers. Back at the home page click on "New Pull Request", then compare to `theirBranch`. Here you will see
```
Can’t automatically merge. Don’t worry, you can still create the pull request.
```
This is happening because you changed a line in the README.md file on the same line that the other developer changed, then this was put into master. During the time that the other developer was working the master branch has changed. Github is unsure which change it should keep so it errors out. Github allows you to resolve conflicts within the UI so lets give that a shot first.

Click on "Create pull request", and then on the next page click on "Resolve Conflicts". You should see something like this:
```
# newRepositoryName
<<<<<<< theirBranch
with change from the other developer
=======
with change number 1
>>>>>>> master
```
It shows both changes and asks what to do. If this was a source file, the compatibility of these two lines may be critical. Lets adjust this file to look the way we want with both lines:
```
# newRepositoryName
with change from the other developer
with change number 1
```
Now click "Mark as resolved" <img src="./resources/resolved.png" width="150">   
Then click Commit changes. This will commit the changes needed to resolved the changes. Sometimes a conflict requires additional code to make lines compatible so this commit includes these changes.  
From here you can "Merge pull request" and "Confirm". go back to the repos home page, switch to the master branch. and you should see both the changes in the readme file.  

Okay! That worked but it isn't always this easy to do conflict resolution. There are many times when you need to have your IDE to effectively correct a merge conflict. So lets do this again but all from the console.

### Pulling/Merging
This part will once again mean we will be playing the part of two developers. The "other" being the on in the github UI and "you" will be from your github CLI console.

On your console lets switch to our branch:
```
git checkout myNewBranch
```
Open up the README.md file in your local text editor. it should still look like:
```
# newRepositoryName
with change number 1
```
This is the change we made and then we submitted the first pull request. Not to be confused with the second pull request where we had the merge conflict.  
As far as this branch is concerned that second change ("with change from the other developer") was never there. We only took changes FROM this branch (`myNewBranch`) and added to the master branch. Then the other developer put their changes into the master branch afterwards which this local branch never received. So right now their branch still has their change and yours still only has your one change. but the remote master has both changes because we merged them. Also note that your local master still has no changes! This is because we never downloaded the changes we made through the UI.
```
git checkout master
```
Open up the README.md file in your local text editor. it should still look like:
```
# newRepositoryName
```
Switch back to your personal branch so we can continue to make changes.
```
git checkout myNewBranch
```

So lets get started. The first thing we need to do is synchronize what is in the remote master with our local master as you just saw that it is outdated. If you want to see the status of how outdated your branches are without overwriting `checkout` the branch you want to download updates for, `fetch` the info from the remote git repo, get get the `status` of the current branch:
```
git checkout master
git fetch --all
git status
```
This should show that your copy of master is behind the remote master by some number of commits. We can update our local version of master using `pull`
```
git pull origin master
```
This will updates all the files on the master branch to match those in the remote. Now open your README.md file and you should see both changes.

Okay now we need to switch back to our personal branch and continue working.
```
git checkout myNewBranch
```
We also want to make sure we are in sync with the master branch. You can use the `pull` command here to take all the commits from the master branch and put them into your current branch.
```
git pull origin master
```
this time instead of updating master it updated myNewBranch because that is the branch we are currently on. Now all of our local branches are in sync with what is in the remote repo. We can continue working.

Now we are going to switch to the other developer so simulate the branch changing and fixing the merge conflict before we make the pull request.
Go to the repo UI in your browser and switch to the master branch. (we are going to edit directly on the master branch, this is not always acceptable in most real world scenarios, we are only doing this for times sake).  
Click the README.md file and then the edit icon. Then add in another change to the bottom so that it looks like this:
```
# newRepositoryName
with change from the other developer  
with change number 1  
other developers change #2
```
At the bottom select commit changes. This simulates the master branch changing in the middle of our work.  

Back to "you" now.  
Switch to you local text editor and lets make another change.
Make the README.md file look like this:
```
# newRepositoryName
with change from the other developer
with change number 1
with another one of my changes
```
Save your work, `add` the file to stage for commit, check the `status` to make sure you have the correct files listed, `commit` your changes to save them on the branch
```
git add README.md
git status
git commit -m "my second change"
```
At this point in time we have created another conflict between the master branch and myNewBranch because the two bottom lines in the readme file have both been added with different content. At this point we could push our branch, make the pull request and then do a conflict resolution through the UI in the browser but lets say we want to be able to use our text editor or our IDE. To be sure that we will not have any merge conflicts we need to merge with master BEFORE we push our code and do the pull request.  
So first lets pull in whatever is in the remote master, and put it into our branch.
```
git pull origin master
```
You should see a message that looks like:
```
* branch            master     -> FETCH_HEAD
  20f5b7c..9322340  master     -> origin/master
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```
Open your README.md file in your text editor and you should see where the conflict is in a similar format we saw on the git UI. Fix the file so that it looks like:
```
# newRepositoryName
with change from the other developer
with change number 1
with another one of my changes
other developers change #2
```
Which includes both changes.  
If we are happy with our merge resolution we can then commit, and push to our remote branch (git `-am` flag means automatically add all changed files and take the input message).
```
git commit -am "merging the readme file"
git push origin myNewBranch
```
At this point the conflicts have been corrected before making its way to git, and your code is all up to date. Now you can continue to create the Pull Request into the master branch and you should not see any errors. Go ahead and do this pull request and see for yourself.





















##


# Resources
[Github Cheat Sheet](resources/github-git-cheat-sheet.pdf)

