<html>
<body>
<!--StartFragment-->


---
  |   |   |   | gitea: none
  |   |   |   | include_toc: true
  |   |   |   | ---
  |   |   |   | # Git Cheat Sheet
  |   |   |   | This is a cheat sheet with common git commands. It is intended for you to have beside you while developing so you can quickly look up commands if you forget. It is not intended to be a guide or to teach you, thus it does not contain much explanation.
  |   |   |   |  
  |   |   |   | Explanations about notation used:
  |   |   |   | * [text] symbolizes something that needs to be replaced by you
  |   |   |   | * \* marks a command that is more advanced but still important to master
  |   |   |   |  
  |   |   |   | ## Config
  |   |   |   | Configuring user information across all repositories (omit --global to configure just for the repository you're currently in)
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | ```
  |   |   |   | git config --global user.name "[your name]"
  |   |   |   | ```
  |   |   |   | <small>Set username associated with your git commits</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | ```
  |   |   |   | git config --global user.email "[your email]"
  |   |   |   | ```
  |   |   |   | <small>Set email address associated with your git commits</small>
  |   |   |   |  
  |   |   |   | ## Init
  |   |   |   | Making or cloning a repository
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | ```
  |   |   |   | git clone [url]
  |   |   |   | ```
  |   |   |   | <small>download a repository from an URL</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | ```
  |   |   |   | git init
  |   |   |   | ```
  |   |   |   | <small>Create a new local git repository in your current directory</small>
  |   |   |   |  
  |   |   |   | ## Working locally
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git status
  |   |   |   | ```
  |   |   |   | <small>Show changed files and files staged for next commit</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git add [file]
  |   |   |   | ```
  |   |   |   | <small>Add a file to the group of files to be committed (also called 'staging' a file)</small>
  |   |   |   | <small>Can be used to add whole directories (e.g. `git add .` for current directory) and also wildcards (e.g. *.elm for all .elm files)</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git reset [file]
  |   |   |   | ```
  |   |   |   | <small>unstage a file (undo git add)</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git commit -m "[commit message"]
  |   |   |   | ```
  |   |   |   | <small>create a commit with the staged (added) changes</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git commit -am "[commit message]"
  |   |   |   | ```
  |   |   |   | <small>stage all changed (tracked) files and immediately create a commit</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | \*
  |   |   |   | ```
  |   |   |   | git commit --amend
  |   |   |   | ```
  |   |   |   | <small>add currently staged changes to last commit. Warning: generally only do this with unpublished (non-pushed) commits because you are changing commits</small>
  |   |   |   |  
  |   |   |   | ## Dealing with Branches
  |   |   |   | *Note: Many online resources refer to "git checkout" instead of "git switch". "git switch" has been introduced to remove some confusion about git checkout, so usage of git switch is preferable.*
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | ```
  |   |   |   | git switch [branch-name]
  |   |   |   | ```
  |   |   |   | <small>switch to a different branch</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git switch -c [branch-name]
  |   |   |   | ```
  |   |   |   | <small>create a new branch from the current comit and switch to it</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git merge [branch-name]
  |   |   |   | ```
  |   |   |   | <small>merge the specified branch into the current one</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   | \*
  |   |   |   | ```
  |   |   |   | git rebase [branch-name]
  |   |   |   | ```
  |   |   |   | <small>rebases current branch onto last commit of specified branch.</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git log --oneline
  |   |   |   | ```
  |   |   |   | <small>show all commits in the current branch history (omit --oneline for more details or add other options)</small>
  |   |   |   |  
  |   |   |   | ## Sharing Changes with Teammates
  |   |   |   | ```
  |   |   |   | git fetch
  |   |   |   | ```
  |   |   |   | <small>checks for updates from other people (downloads changes from gitea, but does not merge it into your local work yet)</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git pull
  |   |   |   | ```
  |   |   |   | <small>updates your current branch (fetches changes from gitea and immediately merges them into your current branch)</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git push
  |   |   |   | ```
  |   |   |   | <small>uploads (pushes) your commits on the current branch to gitea for other teammembers to pull</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git push -u origin [branch-name]
  |   |   |   | ```
  |   |   |   | <small>after locally creating a new branch, push this branch for the first time. (links local branch to gitea so git pull and git push work without specifying remote)</small>
  |   |   |   |  
  |   |   |   | ## Rewriting History / Undoing Stuff
  |   |   |   | ```
  |   |   |   | git restore [file]
  |   |   |   | ```
  |   |   |   | <small>restores file to state of last commit, undo of uncommited changes in file</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | \*
  |   |   |   | ```
  |   |   |   | git reset --hard [commit]
  |   |   |   | ```
  |   |   |   | <small>resets current branch to the specified commit. Attention: gets rid of all local changes and just sets it exactly to the state of the specified commit. (for alternatives to --hard see docs)</small>
  |   |   |   |  
  |   |   |   | ---------------
  |   |   |   |  
  |   |   |   | \*
  |   |   |   | ```
  |   |   |   | git rebase -i HEAD~[n]
  |   |   |   | ```
  |   |   |   | <small>Move to the state n commits ago and apply those n commits again. Git asks you what you want to do for each commit, you can keep them as is, delete them or merge commits together. Powerful command that is a bit complicated!</small>
  |   |   |   |  
  |   |   |   | ## Git LFS
  |   |   |   | [Git LFS Setup]([Students]-Doc%3A-Introduction-to-Git#git-lfs)
  |   |   |   |  
  |   |   |   | ```
  |   |   |   | git lfs track "*.jpg"
  |   |   |   | ```
  |   |   |   | <small>use lfs for files with some ending (in this example .jpg)</small>
  |   |   |  

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>