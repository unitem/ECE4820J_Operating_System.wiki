---
gitea: none
include_toc: true
---

# Introduction to Git

## What is Git

A version control system.

- Keep track of your project.
- Easy to access historical versions.
- Parallel workflow with branches.

## Set Up

1. Download Git and install it, and in fact you can use it already

2. According to your editor ...
   - VSCode: extensions > `Git Graph` or `Git Lens` (`Git Graph` is friendly and concise, and you can have them both)
   - WebStorm: integrated (no action needs to be done)
   - VIM / EMACS: just use CLI (in your terminal, but requires a better understanding of Git)

## Why Git

Think about these scenarios:

1. You accidentally deleted part of your source code.
2. You and your colleague are working in parallel on different features of the same project.
3. You tried out a brand new idea, but it’s actually a bad idea and you want an “undo”.

As you start coding, you’ll find these demands reasonable, and all of them can be covered by Git. We’ll see how to deal with them later.

## Basic, Basic Workflow

This more of a guiding map; Come back later if you can’t understand it now.

<!-- ```flow
st=>start: Start
initc=>condition: local / remote
init=>operation: git init
clone=>operation: git clone
add=>operation: git add
commit=>operation: git commit
pushc=>condition: push / more commit
push=>operation: git push
e=>end: End

st->initc
initc(yes)->init->add
initc(no)->clone->add
add->commit->pushc
pushc(yes)->push->e
pushc(no)->add
``` -->

![Workflow Diagram for Git](figures/git.svg)

## Git Repository

Suppose you have a project that is managed by Git. The main folder containing all your project files is called a Git `Repository`, or `repo` for short. To start working with Git, go inside your project folder and perform:

```bash
cd my-project/   # go inside the project folder
git init         # initialize
```

In this way you’ve created a new local `repo`.

However, your target `repo` could be remote, e.g. on GitHub, and you have to download it. Perform

```bash
git clone <url> [local name]
```

and the `repo` will show up in your folder.

Here `<term>` means you should replace `<term>` with what it means, and `[term]` means it’s optional.

## Git Commit

Git saves your work bit by bit using `commit`. A `commit` contains a `patch` and a commit message. A `patch` can be understood as “the additional work done since last `commit`”, while the commit message summarizes what work was done exactly. Note that the `commit`s can be cascaded, together they can represent how your work adds up.

For _Scenario 1_, Git works by creating a `.git` folder in your project. As long as you committed the work and didn’t delete `.git` folder, your history is recoverable.

To commit, you have to follow two steps:

1. `git add <files>` which selects what will be committed this time
2. `git commit -m <message>` which performs the commit and adds the message

Note that:

1. `<files>` could be `*` if you just want everything to be included.
2. `<message>` can be quoted like `git commit -m “I did this.”`, which generates the message “I did this.”.

### Commit is not Save - Make Commits Meaningful

Now you may have the impression that a commit saves your work. That’s true, but it’s very different from pressing `Ctrl+S` / `Cmd+S`. A commit must be meaningful overall. You have to tell the reader (your colleague or your future self) what is done in this commit.

- commits should be atomic (small, doing only one thing, e.g. belong to only 1 feature or fix)
- it should not prevent your game from compiling
- the commit message should be only a few words but describe everything you did (if you can't do that, then you're doing too much in this commit)

Following these guidelines will make it easier to find the commit in which a bug was introduced, and also find the problematic change in that commit quickly.

If you did too much and can’t tell what specific task you’ve done in a commit, then it should be separated into several commits by

```bash
git add a.elm
git commit -m "Did a." # perhaps making the snake moving
git add b.elm
git commit -m "Did b." # perhaps deciding the endgame condition
```

An advanced usage is you can `add` not the whole file, but only a part of it, by

```bash
git add a.elm -p
```

and follow the instructions to select only some of the lines in a file.

## Git Push & Pull

We won't go into details about these two commands.

Basically, `git pull` will download the new commits from the Gitea server, which includes the code that your collaborators recently wrote. So, you need to run this command when you start your coding every day.

`git push` is command that can upload your commits to the Gitea server, so that your collaborators can pull it.

## Git Branch

Now that we’ve got many `commits`, how can we manage these commits? Git creates the concept `branch`. A `branch` is a string of `commit`s in a certain order. As your project continues receiving `commit`s, it’s `branch` gets longer. You can create a new `branch` at any commit. **Every branch has a `head` indicating where the next commit will be applied.**

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 --> 3((C3))
3 -.- main
1 --> 4((C4))
4 -.- new
```

In this example, you start from `C0` at branch `main` and commits `C1` - `C3` step by step. Then you have a new idea and creates a new branch at `C1` called `new`, and commits `C4`. The head of branch `main` points to `C3`, and the head of `new` points to `C4`.

You can imagine `branch` as the “branch” in the parallel universe theory. Every time we make a binary decision, the universe divides into two branches indicating two possibilities. The `head` of a `branch` points to the latest moment, ensuring that time grows linearly - your path is set on a certain branch, but your current alteration may change the future.

The final piece of this system is `HEAD`, which is similar to the `head` of a branch, but it indicates where your _current_ location is. In the example above, your `HEAD` now points to branch `new`, meaning you’re at branch `new`. `HEAD` is just like “your working directory in git”.

To change your `HEAD`, use

```bash
git checkout <branch/commit>
```

which travels in Git history and revert your project to a certain time point (commit).

To create a new `branch` at current `commit`, use

```bash
git branch <name>
```

More usage can be found by `git branch --help` (so does all other `git <subcommand> --help`).

Now we can try to solve the scenarios.

For _Scenario 2_, you and your colleague are working together, perhaps even changing the same file. Suppose you are using `main` in the example above. Your colleague can checkout `C1`, create a branch called `new`, and commit his `C4`.

For _Scenario 3_, you did some bad experiments and find it hard to correctly delete all your wrong codes, you can reset your branch to any one of your previous commits using

```bash
git reset <commit> [option]
```

Here you have three options. Go check the manual use `--help` and find out how they work.

**!!!** `git reset` could be dangerous because it may erase all the commits after your reset point.

### Conservative Head Rule

It turns out that `branch` is _the_ most important concept in Git. We claim that the following rule always holds for commits:

If a commit can be found in any one of the heads, it should be kept; however if no branch or head contains the commit, the commit will be discarded.

This rule is called the Conservative Head Rule. (Don’t try to search it, I made it myself.)

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 --> 3((C3))
3 -.- main
1 --> 4((C4))
4 -.- new
4 --> 5((C5))
5 --> 6((C6))
6 -.- HEAD
```

For example, with the previous example given, one can use these commands to get the result above:

```bash
git checkout C4       # "detached head state"
git commit -m "..."   # the commit is represented as C5
git commit -m "..."   # the commit is represented as C6
```

Now, if one run `git checkout main` (or any other destination), both `C5` and `C6` will be lost, because as our `HEAD` has been changed to point `main`, these commits aren’t in any branch. This state is called `detached head state` because the `HEAD` is not pointing to any branch, and will bring such risk of losing commits. To keep `C5` and `C6`, one should immediately create a branch at `HEAD`.

## Git Merge and Pull Request

In a real development, we always place our major development flow on the `master` branch, (sometimes called `main` branch).

For example, look at the following tree graph.

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 -.- main
1 --> 4((C4))
4 --> 5((C5))
5 -.- issue3
```

In this repo, suppose that your customer has reported a bug tagged `#issue3` and you are the programmer in charge of it. Right now, after a few commits, you are pretty sure that you have fixed the bug. You need to put your work onto the `main` branch, so that when the company release the product next time, your customers will not have to suffer the previous problems.

What you should do is:

```bash
git checkout main #to make sure that you are on the main branch
git merge issue3 #Merge the changes you made to the main branch
```

After running these commands, your tree will look like this:

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 --> 6
1 --> 4((C4))
4 --> 5((C5))
5 -.- issue3
5 --> 6((C6))
6 -.- main
```

Now that your work is merged in, you have no further need for the `issue3` branch. You can close the issue in your issue-tracking system, and delete the branch:

```bash
git branch -d issue3
```

Your tree will then look like this:

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 --> 6
1 --> 4((C4))
4 --> 5((C5))
5 --> 6((C6))
6 -.- main
```

### **But, this might not always work!**

Please look at the original graph:

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 -.- main
1 --> 4((C4))
4 --> 5((C5))
5 -.- issue3
```

### What will happen if `C5` changed the same code block with `C2`?

In this case, the git system will not create the merged result: `C6` commit immediately. The system will ask you to handle the conflicts by hand. Git will modify your files so that they look like this:

```html
<<<<<<< HEAD:index.html
<div id="footer">contact : email.support@github.com</div>
=======
<div id="footer">please contact us at support@github.com</div>
>>>>>>> issue3:index.html
```

You can use the tools provided in WebStorm or VSCode to do the merging and solve the conflicts. After that, you can use `git commit` to finalize your merge.

Then, your repo tree will look again like this:

```mermaid
graph LR;
0((C0)) --> 1((C1))
1 --> 2((C2))
2 --> 6
1 --> 4((C4))
4 --> 5((C5))
5 -.- issue3
5 --> 6((C6))
6 -.- main
```

## Git LFS

In real-life projects, it is very common to include large binary files like audios or videos, which cannot be efficiently tracked by Git and will lead to large memory usages. Git Large File Storage (LFS) is an efficient tool to solve this issue by replacing large files with text pointers pointing to the contents on a remote server.

### Set Up for Git LFS

Git LFS is an open source project hosted on a [GitHub repo](https://github.com/git-lfs/git-lfs). You may check the release page to find a suitable compiled binary for your platform (where a packed installer for Windows is also included). You may also install Git LFS from your package managers. For Apt, for example, you can install by executing

```bash
sudo apt install git-lfs
```

Once you finished installing, run in the shell

```bash
git lfs install
```

to initialize the Git LFS. In this way Git LFS will be automatically enabled when you clone a repo with LFS.

### Basic Usages for Git LFS

To make a repo with LFS enabled from scratch, you need to run

```bash
git init
git lfs install
```

You can also clone a repo with LFS by normal cloning command `git clone`. Chances are that some LFS-tracked files are failed in pulling. You can retrieve those lost files with

```bash
git lfs pull
```

Now you may start to track your files with LFS. For example, you can track all `.ogg` files with

```bash
git lfs track "*.ogg"
```

A new line will be added into `.gitattributes` file

```plain
*.ogg filter=lfs diff=lfs merge=lfs -text
```

If your `.gitattributes` file is newly created, you have to tell Git to track it

```bash
git add .gitattributes
```

Notice that the double quotes surrounding `*.ogg` cannot be omitted, otherwise the shell will try to match this wildcard pattern, and as a result, your LFS will track every existing `.ogg` file under current directory, which is probably not what you expect.

## Next Step: Playing with Branches

All core concepts of Git have been introduced today. In the future workshops we’ll learn about `git rebase` and more. Also, you’ll learn about the details in `git push` and `git pull`. Those are the commands that deal with remote repos.

You can try [Learn Git Branching](https://learngitbranching.js.org/) online, which is a simple but intuitive interactive tutorial for Git.

## Git in Practice

In real-life development, it is common to include special files like `.gitignore` and `.gitattributes` in the repo to control the behavior of Git on specific files (for example, telling Git to ignore automatically generated files or unifying the format of linefeed on different platforms). Those tricks are also found very helpful when you working with the projects, so we will cover it in the workshop.

Complaints: the Git GUIs (including those integrated in VSCode and WebStorm) are more or less limited. If you find something conceptually feasible but your Git GUI is forbidding you from doing it, you can always use CLI instead.

## Gossips

Git as a name doesn’t have any special meaning. See [Wikipedia](https://en.wikipedia.org/wiki/Git):

> Torvalds sarcastically quipped about the name _git_ (which means "unpleasant person" in [British English](https://en.wikipedia.org/wiki/British_English) slang): "I'm an egotistical bastard, and I name all my projects after myself. First '[Linux](https://en.wikipedia.org/wiki/Linux_kernel)', now 'git'."

P.S. Advertisement: [An Arbitrary GitHub Project](https://github.com/LighghtEeloo/flow.er).
