# Git Feature Branch Workflow with Rebasing #

In contrast to Centralized Workflow, where each developer pushes their local `master` branch to a single central repository, Feature Branch Workflow enforce that feature development should be dedicated within a feature branch and the feature branch is merged to `master` only when the feature works properly. The main benefit of Feature Branch Workflow is that the main code is not touched while features are being developed. This means that only a working code exists in `master`, which you may want for your continuous integration environment.

When following the Feature Branch Workflow, there is not really a requirement on how one should integration the feature branch into `master`, and people usually choose between merging and rebasing. Since this topic is already controversial, I won't compare the two, but I want to show what the actual workflow would look like if we enforce rebasing to merge a feature branch into `master`.

## Problem with Merging ##

One of the motivating reason that one might prefer rebasing over merging is that merging may make the working history messy because a commit is created when merging two branches.

[[images/intro_1.png | thumb | height = 500px | center ]]

So we might want to find a way to make the history clean, and possibly minimize the chance of having a merge conflict on the repo. So I would like to introduce you the **git rebase** function that may help us solve those problems.

## Git Rebase ([documentation](https://git-scm.com/docs/git-rebase), [tutorial](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)) ##

Rebasing is a great way to append your commits on top of someone else's work/branch. Instead of merging your commits to another branch, git copies your branch and commits your work on top of the target branch. You can think of it as moving an entire branch to some other base (this why this is called rebasing). 

[[images/intro_2.png]]

Since Git "commits" your work onto some other branch, it does not create a "merge commit" and therefore the work history looks like as if one person kept working on that branch.

However there also exist a danger with rebasing, and therefore here is the **Golden Rule of Rebasing**:

> "Do not rebase commits that exist outside your local machine"

This is because Git "copies" the commits and append to another branch, the appended commits are NOT identical to the original commits. This may cause you and your teammates pulls information that already exist in the timeline, and things will get easily messy.
