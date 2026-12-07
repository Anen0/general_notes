
## `Create a new repository on the command line`
	echo "# hello_world" >> README.md
	git init
	git add README.md
	git commit -m "first commit"
	git branch -M main
	git remote add origin https://github.com/Anen0/hello_world.git
	git push -u origin main
					
	…or push an existing repository from the command line
	git remote add origin https://github.com/Anen0/hello_world.git
	git branch -M main
	git push -u origin main

	pull from a repository
	git pull origin main

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Putting Personal Access Token`:
	git remote add origin https://<username>:<token>@github.com/<repo>.git
	   
------------------------------------------------------------------------------------------------------------------------------
	git config --global user.name 'Nomad'
	git config --global user.email "yur email"

	see the signed in user
	git config --global --list

        
## Ubuntu VM: `add shared folder`
	sudo usermod -aG vboxsf userName
_src_ : https://askubuntu.com/questions/161759/how-to-access-a-shared-folder-in-virtualbox

------------------------------------------------------------------------------------------------------------------------------
## `Set/change origin URL`
	git remote set-url origin (https://git-repo/new-repository.git)

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Renaming branches`
If you have a local clone, you can update it by running the following commands.

	git branch -m main_2 main
	git fetch origin
	git branch -u origin/main main
	git remote set-head origin -a

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Verify origin`
	git remote -v

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Delete a repo locally` 
	rm -rf .git*

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Show the URL to repo is taken from`
	git remote get-url origin

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Choose / make a branch`
	git checkout -b (name of branch)

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## Deleting `Branches`
-	Local branch
		
		git branch -d <branch>

-	Delete a branch that is not fully merged
	
		git branch -D <branch>

-	Remote branch
		
		git push <remote> --delete <branch>


<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## Exclude file or directory with `.gitignore`
-	Add .gitignore
		
	example :

		__pycache__/

-	If file/directory already tracked (already in GitHub)

		git rm -r --cache __pycache__

	-	`git rm -r` :	Removes the specified directory and its contents recursively
	-	`--cached` 	:	Specifies that the removal should only happen in the Git index (the repository history), not from your local filesystem 

	another example to ignore all of `__pycache__`:

		**/__pycache__/



<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `How can I remove a commit on GitHub?`
https://stackoverflow.com/questions/448919/how-can-i-remove-a-commit-on-github

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Forcing a push on unrelated branches`
	
	git pull origin branchname --allow-unrelated-histories

## `Force pull`
source: https://www.codecademy.com/article/force-git-pull

>`Option 1`:

step 1

	git fetch origin <branch name>

This command updates our remote-tracking branches (like origin/main) without modifying our working directory or current branch. Notably, it doesn’t merge or rebase anything—it simply downloads the latest commits from the remote repository and stores them in the local repository.

>step 2

	git reset --hard origin/<branch name>
>
This command:
- Moves the HEAD pointer and the current branch pointer to origin/main.
- Updates the working directory to match the state of the remote branch.
- Discards all local commits and changes that haven’t been pushed to the remote.

_Note_: The git reset --hard command will permanently remove any uncommitted and unpushed changes. Make sure you either commit or back them up if needed.

This approach is useful when:
- Our local branch has diverged due to experimental changes.
- We’re dealing with merge conflicts we don’t want to resolve.
- We simply want to reset to the remote state and start clean.

>`Option 2`:

If we don’t want to lose our local changes entirely but still need to force a `git pull`, `git stash` can be useful. The `git stash` command allows us to temporarily save our local changes, apply a force `git pull`, and then reapply our stashed changes

step 1

	git stash

This command:
- Saves all modifications in our working directory and staging area.
- Returns our branch to a clean state that matches the last commit.
- Does not affect committed changes—only uncommitted ones.

Step 2

With our working directory clean, we can now safely pull changes from the remote branch without any risk of conflict:

	git pull origin main

Step 3

Once the pull is complete and our local branch is updated, we can reapply the saved changes using this command:

	git stash pop

This command:
    - Reapplies the most recent stash entry to our working directory.
    - Removes the stash from the stash list after applying.

If the popped changes don’t overlap with the changes from the remote pull, then everything will be fine. If it does, then it will result in a merge conflict. In that case, we need to manually resolve it before we can proceed.

This approach is useful when:
    - We’re working on local edits but need to sync with the latest changes in the remote branch.
    - We want to avoid merge conflicts during the pull process.
    - We’re not ready to commit our changes, but also don’t want to lose them.

We’re now done covering the different methods for forcing git pull. In the next section, we’ll navigate through a list of best practices that we can apply while forcing the git pull command.

`Best practices for forcing git pull`

While forcing git pull can be useful, it’s important to follow these best practices to ensure we don’t accidentally lose our work:

- **Commit the local changes**: Always commit the local changes before forcing `git pull`, even if we don’t plan to keep them. This gives us a backup in case we need to retrieve them later.
- **Use git stash for safety**: If we’re not sure whether we want to discard the local changes, we can use `git stash` to save the changes before proceeding with a forced `git pull`.
- **Understand the consequences**: Forcing a `git pull` (especially with `git reset --hard`) can overwrite local changes permanently. Hence, we need to make sure we’re okay with that before proceeding.
- **Work in feature branches**: If we’re working on a feature, we can ideally do all our changes in a dedicated branch. This makes it easier to manage local changes without affecting the main branch.


<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Force a push` 
	git push origin <your_branch_name> --force

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->


## `Syncing a fork` 
_source_:
https://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository

The ***Setup***  
Before you can sync, you need to add a remote that points to the upstream repository. You may have done this when you originally forked.
Tip: Syncing your fork only updates your local copy of the repository; it does not update your repository on GitHub.

	$ git remote -v
	# List the current remotes
	origin  https://github.com/user/repo.git (fetch)
	origin  https://github.com/user/repo.git (push)

	$ git remote add upstream https://github.com/otheruser/repo.git
	# Set a new remote

	$ git remote -v
	# Verify new remote
	origin    https://github.com/user/repo.git (fetch)
	origin    https://github.com/user/repo.git (push)
	upstream  https://github.com/otheruser/repo.git (fetch)
	upstream  https://github.com/otheruser/repo.git (push)

***Syncing***  
There are two steps required to sync your repository with the upstream: first you must fetch from the remote, then you must merge the desired branch into your local branch.

***Fetching***  
Fetching from the remote repository will bring in its branches and their respective commits. These are stored in your local repository under special branches.

	$ git fetch upstream
	# Grab the upstream remote's branches
	remote: Counting objects: 75, done.
	remote: Compressing objects: 100% (53/53), done.
	remote: Total 62 (delta 27), reused 44 (delta 9)
	Unpacking objects: 100% (62/62), done.
	From https://github.com/otheruser/repo
	 * [new branch]      master     -> upstream/master

We now have the upstream's master branch stored in a local branch, upstream/master

	$ git branch -va
	# List all local and remote-tracking branches
	* master                  a422352 My local commit
	  remotes/origin/HEAD     -> origin/master
	  remotes/origin/master   a422352 My local commit
	  remotes/upstream/master 5fdff0f Some upstream commit

***Merging***
Now that we have fetched the upstream repository, we want to merge its changes into our local branch. This will bring that branch into sync with the upstream, without losing our local changes.

	$ git checkout master
	# Check out our local master branch
	Switched to branch 'master'

	$ git merge upstream/master
	# Merge upstream's master into our own
	Updating a422352..5fdff0f
	Fast-forward
	 README                    |    9 -------
	 README.md                 |    7 ++++++
	 2 files changed, 7 insertions(+), 9 deletions(-)
	 delete mode 100644 README
	 create mode 100644 README.md

If your local branch didn't have any unique commits, git will instead perform a "fast-forward":

	$ git merge upstream/master
	Updating 34e91da..16c56ad
	Fast-forward
	 README.md                 |    5 +++--
	 1 file changed, 3 insertions(+), 2 deletions(-)
 

<!-- ------------------------------------------------------------------------------------------------------------------------------   -->

## `Install GIT in Ubuntu`
	
	sudo apt install git-all


<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `RESET to a previous version of a branch`

	git reset --hard <commit hash_key>

<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `REVERT to a previous commit`
	
	git revert <commit hash_key>

_If you get the an error like:_

	commit <hash> is a merge but no -m option was given


this means merge commit has more than one parent. 
Git doesn’t know which side of the merge should be considered the “main” history.
	
_To see the parents of that merge commit:_

	git show --no-patch --pretty=raw <commit_hash>

you'll see something like:

	commit a297 
	tree f18f 
	parent b361 	<----   parent #1
	parent b36c		<----	parent #2
	....

_choose the mainline parent:_

	git revert -m 1 <commit hash>
	or
	git revert -m 1 <commit hash>





<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `Rebase/merge/ pro & con`

	GIT REBASE
		pro	-	allwos for a cleaner commit history
			-	provides a linear commit timeline
		con	-	reduces traceability	

	GIT MERGE
		pro	-	preserves commit history
		con	-	make the history messy	


<!-- ------------------------------------------------------------------------------------------------------------------------------ -->
## `GIT LOOSE OBJECT`
_src_ : https://stackoverflow.com/questions/4254389/git-corrupt-loose-objects

Your best bet is probably to simply re-clone from the remote repository (i.e., GitHub or other). 
Unfortunately you will lose any unpushed commits and stashed changes, however your working copy should remain intact.

First make a backup copy of your local files. Then do this from the root of your working tree:

	rm -fr .git
	git init
	git remote add origin [your-git-remote-url]
	git fetch
	git reset --mixed origin/master
	git branch --set-upstream-to=origin/master master

Then commit any changed files as necessary.


<!-- ------------------------------------------------------------------------------------------------------------------------------ -->


## `Missing credentials when logging in VSCode terminal`:
src : https://stackoverflow.com/questions/62860280/git-push-missing-or-invalid-credentials-fatal-authentication-failed-for-http

You are trying to use git from a terminal in vscode. The problem comes from the authentication handler of vscode. To solve the problem:

-	Open vscode File > Preferences > Settings
-	Search for git.terminalAuthentication
-	Uncheck the option

You have to re-open the terminal to make it work.




<!-- ------------------------------------------------------------------------------------------------------------------------------ -->


## `SSH into a Git repo`
_link_ : https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
_link 2_ : https://dev.to/bryanprimus/using-ssh-to-connect-local-git-to-remote-repositories-501d

_Check existing SSH keys :_

	ls -al ~/.ssh

> Note: If you're unsure if your local key is being used, you can also inspect the `SSH_AUTH_SOCK` variable on your server:

	 echo "$SSH_AUTH_SOCK"
	 
	# Print out the SSH_AUTH_SOCK variable
	> /tmp/ssh-4hNGMk8AZX/agent.79453

_Generate keygen :_

	ssh-keygen -t ed25519 -C "your_email@example.com"

_Start the SSH-agent :_

	eval "$(ssh-agent -s)"

_Add the private key to the SSH-agent :_

	ssh-add ~/.ssh/id_rsa

_Add the public key to your GitHub account :_

	1.) copy the contents of the public key on GitHub
	2) In the upper-right corner of any page on GitHub, click your profile picture, then click Settings
	3) In the "Access" section of the sidebar, click SSH and GPG keys
	4) Click New SSH key or Add SSH key

_then test the connection :_

	ssh -T git@github.com

_Additional : Convert your existing repo_

	git remote set-url origin git@github.com:username/repo.git

verify:

	git remote -v

then:

	git push

No username or password prompts should appear

__If you encounter error: Permission denied (publickey)?__

_link_ : https://www.geeksforgeeks.org/git/how-to-fix-error-permission-denied-publickey/

Check if:
- No SSH key is associated with your account. (generate a new pair)
- The SSH key is not added to the SSH agent.
- The SSH key is not added to your Git hosting service (e.g., GitHub, GitLab).
- Incorrect SSH configuration.

_Add Your SSH Key to Your Git Hosting Service :_

	for MacOS:
	pbcopy < ~/.ssh/id_rsa.pub
> 
	for Linux:
	xclip -sel clip < ~/.ssh/id_rsa.pub
>
	for Windows (Git Bash):
	cat ~/.ssh/id_rsa.pub | clip
