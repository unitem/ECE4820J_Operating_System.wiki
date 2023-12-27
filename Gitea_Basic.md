---
gitea: none
include_toc: true
---

# Introduction to Gitea

## What is Gitea?

Git with a cup of Tea!

* Organize your project
* Professionally communicate with your partners
* Keep track of your work

## Issues

Issues are any units of work that needs to be accomplished during the development of your program. They can be used for a variety of purposes such as, bugs, tasks, discussions, notes, etc.

### Create Issue

`Issues` -> `New Issue`

**Notes:**

* Create one issue per topic/problem;
* Take advantage of "issue dependencies" (large subtasks) and "progress lists" (small subtasks);
* Always assign at least one person to an issue (can be yourself);
* Only assign people responsible for the particular task;
* When everybody needs to read an issue, assign everybody. Each should then "self-unassign" once read, and last one should close the issue.

## Labels

You can create labels in order to categorize your issues. Some of the suggested labels are: `Urgent`, `Discussion`, `Bugs`, `Duplicate` etc.

### Create Label

`Issues` -> `Labels` (on Left, right below Issues tab) -> `New Label`

### Set Label

`Issues` -> `Issue#X` -> `Labels` (right-hand sidebar)

**Notes:**

* Check the list of available labels;
* Avoid creating redundant labels (e.g. discussion and question as a question often derives into a discussion);
* Only use `urgent` when it is urgent, remove it as soon as the problem is solved; (This will clarify what is urgent "right now" not 2 weeks later.)
* Do not have more urgent than the number of people in your group. (Having 20 urgent labels makes it hard to setup priorities.)

## Milestone

Milestones can be used as Agile sprints so that you can track all issues and merge requests related to a particular sprint. To do so:

### Create Milestone

`Issues` -> `Milestones` (on Left, right below Issues tab) -> `New Milestone`

1. Set the milestone start date and due date to represent the start and end of your Agile sprint.
2. Set the milestone title to the name of your Agile sprint, such as `Project version 0.0.1`.

### Set Milestone

 `Issues` -> `Issue#X` -> `Milestones` (right-hand sidebar)

## Projects/Project Boards

Keep track of all issues related to your project at once. Creating a project, allows you to have project boards. Here, you can quickly visualize your progress.

### Create Project

`Projects` -> `New Project` (add title and description)

1. Set issues project to be your project.
2. Go to `Projects` -> `[YourProject]`. You will see the issues that belongs to this project.
3. Create Project Boards. Sample: `In-Progress`, `Review needed`, `Completed`.

**Notes:**

* regularly check the project kanban boards
* when the status of an issue changes adjust the boards accordingly

## Dependencies

Build issue dependencies. You can build a certain task into sub-tasks and assign the responsible person accordingly. Suppose there are fours subtasks to complete in order to fullfill a larger goal. In that case, crate a main issue as well as four other issues that will depend on the main issue.

Once all subissues have been created, go back to the main issue, and adjust its dependencies on the righ-hand sidebar.

## Branches

Find detailed information about Branches in [Basics on Git](%5BStudents%5D-Doc%3A-Introduction-to-Git) page. To specify the branch that your issue belongs to, Go to Issues, first feature in the colon in the right), and choose the desired branch.

**Notes:**

* Do not create too many branches. There should not be any strict limit on this, however if your branch number is more than 15, consider using branch system more wisely.
* Create a branches for each main feature.
* Always have a `dev` branch to test changes before merging into master.
* Other branches should be named `feature/branch-name` or `bugfix/branch-mame` depending on what is done in the branch.

## Pull Requests

### Pull Request Explanation

Pull requests let you tell others about changes you've pushed to a branch in a repository on Gitea. In theory, creating a Pull Request has nothing more than "Creating a new branch" and Merging a Pull Request has nothing more than "Merging a branch" into its base branch. But in the Gitea website, a pull request can be linked with an issue, or linked with some features. One can mark the Pull Requests as "request reviews" so that the code owners can take a look at the code quality before merging it into the `master` branch. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

After initializing a pull request, you'll see a review page that shows a high-level overview of the changes between your branch (the compare branch) and the repository's base branch. You can add a summary of the proposed changes, review the changes made by commits, add labels, milestones, and assignees, and @mention individual contributors or teams. You will need 2 reviews before your pull request is allowed in master.

Once you've created a pull request, you can push commits from your topic branch to add them to your existing pull request. These commits will appear in chronological order within your pull request and the changes will be visible in the "Files changed" tab.

Other contributors can review your proposed changes, add review comments, contribute to the pull request discussion, and even add commits to the pull request.

After you're happy with the proposed changes, you can merge the pull request. If you're working in a shared repository model, you create a pull request and you, or someone else, will merge your changes from your feature branch into the base branch you specify in your pull request.

You should always link a pull request to an issue to show that a fix is in progress and to automatically close the issue when someone merges the pull request.

## Simplified workflow

1. Open an issue per feature. Clearly discuss the content of that feature.
2. Link each issue to a different branch. Name the new branch using the type your work and the name of the task (eg. `feature/movepaddle`)
4. Implement that specific feature in the new branch.
5. When it is ready issue a pull request. Include technical details that will help others to review.
6. Two other teammates must, review, comment and approve.
7. Merge or rebase to master.
8. When the number of branches increases too much older ones can be safely deleted.

## References

* [Milestones in Software Dev](https://docs.gitlab.com/ee/user/project/milestones/)
* [Gitea Doc](https://docs.gitea.io/en-us/)
