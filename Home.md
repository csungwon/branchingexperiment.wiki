# Git Feature Branch Workflow with Rebasing #

In contrast to Centralized Workflow, where each developer pushes their local `master` branch to a single central repository, Feature Branch Workflow enforce that feature development should be dedicated within a feature branch and the feature branch is merged to `master` only when the feature works properly. The main benefit of Feature Branch Workflow is that the main code is not touched while features are being developed. This means that only a working code exists in `master`, which you may want for your continuous integration environment.

When following the Feature Branch Workflow, there is not really a requirement on how one should integration the feature branch into `master`, and people usually choose between merging and rebasing. Since this topic is already controversial, I won't compare the two, but I want to show what the actual workflow would look like if we enforce rebasing to merge a feature branch into `master`.

## Problem with Merging ##

One of the motivating reason that one might prefer rebasing over merging is that merging may make the working history messy because a commit is created when merging two branches.

[[images/intro_1.png | width = 650px]]

So we might want to find a way to make the history clean, and possibly minimize the chance of having a merge conflict on the repo. So I would like to introduce you the **git rebase** function that may help us solve those problems.

## Git Rebase ([documentation](https://git-scm.com/docs/git-rebase), [tutorial](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)) ##

Rebasing is a great way to append your commits on top of someone else's work/branch. Instead of merging your commits to another branch, git copies your branch and commits your work on top of the target branch. You can think of it as moving an entire branch to some other base (this why this is called rebasing). 

[[images/intro_2.png | width = 650px]]

Since Git "commits" your work onto some other branch, it does not create a "merge commit" and therefore the work history looks like as if one person kept working on that branch.

However there also exist a danger with rebasing, and therefore here is the **Golden Rule of Rebasing**:

> "Do not rebase commits that exist outside your local machine"

This is because Git "copies" the commits and append to another branch, the appended commits are NOT identical to the original commits. This may cause you and your teammates pulls information that already exist in the timeline, and things will get easily messy.

## Example of Using Rebase ##

In a working environment, we use rebasing in these cases:

1. Rebasing on a feature branch on which you and your teammates work
2. Rebasing on the updated master branch
3. Merging small changes into master branch

For the rest of the post, I will go over the workflow for an iteration. I have created an example repo that demonstrates the rebasing. Let's say we are in the middle of a project, and there are already some commits in the master repo. The current history looks like this: 

[[images/intro_3.png | width = 650px]]

you can see that the master branch is up-to-date, but **PLEASE FETCH FROM THE PUBLIC REPO** before you start working on a feature. Let's assume that we are working in three different groups like we will do in Iteration3. The people on a feature and the branch name will be like this:

* Sean and Dave: feat/comment_type
* Kim and Joe: feat/dump_csv
* Sandy and Julie: feat/page_buttons

## Beginning of the Iteration ##

let's say every team has made a branch out of the up-to-date master branch, and made some commits. The history should now look like this:

[[images/intro_4.png | width = 650px]]

**NOTE: you will not see the branches other than your own feature branch because no one has pushed to public repo or you did not fetch from it, but this is to show that feature branches have diverged from master.**

## Working on the feature with a Teammate ##

Now the working branch is set up, each feature team will work separately on their local machine. Let's say on the feat/comment_type branch, Dave and Sean decided that Sean works on the form fields in the comment view, and Dave works on the comment controller. Each commits their work on the local machine. Sean's work history should look like this:

[[images/singlefeature_1.png | width = 650px]]

Now that I want to push my work to the public repo, I use `git push origin feat/comment_type` (assume the upstream tracking branch is already set up). But then I get an error message from Git: 

[[images/singlefeature_2.png | width = 650px]]

The error message says: **"Updates were rejected because the remote contains work that you do not have locally."** Now I think that Dave may have worked on the feature and pushed to the public branch. So I fetch the public branch using `git fetch origin feat/comment_type`:

[[images/singlefeature_3.png | width = 650px]]

As I have guessed, Dave has pushed some of his work to the public branch, now I have to reflect that change upon mine. Instead of merging his commits into mine I use rebasing:
```git
git checkout feat/comment_type
git rebase origin/feat/comment_type
```

[[images/singlefeature_4.png | width = 650px]]

There are a few things to notice:

1. Sean's work is now 1 commit ahead of the remote branch, because Sean rebased his branch on the top of the remote branch.
2. Sean's new commit has a different hash value (EFD4  -> 5F44). This means that Git created a different commit, but with the same content as the original commit.
3. Sean's original branch has vanished, and now the branch points to the new commit.

Now that I have the most up-to-date code and I have put my work on top of it, I can push to the public branch using `git push origin feat/comment_type`.

---

Notice when I fetched and rebased my work to the remote branch, I did not get a merge conflict. This is because Dave and I worked on different files. But what if we work on the same file?? Let's say now I found a bug in Dave's file and change some lines. Like above, before I push to the public branch, I fetch from it to make sure that I have to most up-to-date info:

[[images/singlefeature_5.png | width = 650px]]

Well, I found that Dave has some updates on the comment_controller, so again I try to rebase my branch on the top of Dave's using `git rebase origin/feat/comment_type`. However I get a merge conflict because we both worked on a same file and git does not know which version to retain:

[[images/singlefeature_6.png | width = 650px]]

You may notice that the status says **REBASE 1/1**. This is because I have created only one commit. You may rebase a branch with multiple commits, and for each commit if you have a conflict, you will have to resolve manually one by one.

After I make changes to the comment_controller file, I resolve the merge conflict and continue rebasing by:

```git 
add comment_controller.rb
git rebase --continue
```

[[images/singlefeature_7.png | width = 650px]]

Now I have a clean workspace and I can push to the public branch.

## Cleaning up your work ##

Now that you have a working feature, you would like to push your branch into the repo, and then merge into the public master. Before you do that, however, you would like to check if your "local" master is up-to-date so that when you PR and merge your feature, there should be no conflict with the "public" master. Let's see if there is any change on public master by `git fetch origin master`:

[[images/cleanup_1.png | width = 650px]]

You find that Kim and Joe has worked on their feature and it's been merged to the public master via PR (and you should've known this because you have reviewed their PR and commented on it!).

Now I want to update not only my local master branch, but also my feature branch:

```git
git checkout master
git merge origin/master      // must be fast-forward merge

git checkout feat/comment_type
git rebase master            // apply my feature on top of master
```

[[images/cleanup_2.png | width = 650px]]

You see that the new feature branch looks like it came out of the work done by Kim and Joe! Believing that you have the your work is clean and up-to-date, you try to push your feature branch using `git push origin feat/comment_type` but you get an error:

[[images/cleanup_3.png | width = 650px]]

Hmm.. what's going on? 
The error message says that **"Updates were rejected because the tip of your current branch is behind its remote counterpart."** This means that git tried to move the `origin/feat/comment_type` reference to `feat/comment_type` by fast forwarding, but It failed because the two branches is now diverged due to rebasing.

The only way to solve this problem is by `git push --force`. Many people think that no one should use `git push --force` because it unconditionally overwrites the repo. 

[[images/cleanup_4.png | width = 650px]]

But in case of rebasing, I argue that you may use force push with extra care: make sure that the rebased branch that you try to push to repo has up-to-date information! Since git push --force overwrites what what there in the target branch (remote branch), you need to make sure that there is no new information that is not reflected in your branch. 

Since we are not perfect, we may not acknowledge the fact that there is an update on the branch, and push with force. To prevent this, there exist a git push option:
```git
git push --force-with-lease
```
[documentation](https://git-scm.com/docs/git-push#git-push---force-with-leaseltrefnamegt), [article](https://developer.atlassian.com/blog/2015/04/force-with-lease/)
what this option does is that it refuses to update a branch unless it is at the **state that you would expect (e.g. no one has updated the branch upstream).**

Let's continue our example. Now that I get the reject error, I force push with `--force-with-lease` option:

[[images/cleanup_5.png | width = 650px]]

I get rejected because my local repo does not reflect the public repo. Let's see what changes have been made to public repo.

[[images/cleanup_6.png | width = 650px]]

Dave has made a change on the remote branch, and that's why `git push --force-with-lease` did not allow me push my branch, otherwise it would have overwritten Dave's work. Now let's apply Dave's change into my branch:

```git
git cherry-pick d1670c0
```
after resolving any merge conflict, I have a clean workspace:

[[images/cleanup_7.png | width = 650px]]

Since I have a clean workspace now, `git push --force-with-lease` won't complain anything and pushes to public repo:

[[images/cleanup_8.png | width = 650px]]

Notice the remote tracking branch moved across the branches. 

## Merging into Public Master Branch ##

Merging into public repo will not be much different from laster iterations: you push your feature branch into public repo, and you make a Pull Request that merges your feature branch into the master branch. I think everyone knows how to do this.

The only changes I would like to enforce are these:

* If your branch is a feature branch (with commits [feat], [style], [test], etc.) that we would consider as a progress of our project, use Squash and Merge.
* If your branch contains relatively small changes (with commits [fix], [bug], [quick], etc.), use Rebase and Merge.

The difference between "Squash and Merge" and "Rebase and Merge" is that the former creates a merge commit that contains all commit messages from the merging branch, while the latter simply append the commits onto the master branch:

[[images/merging_1.png | width = 650px]]

[[images/merging_2.png | width = 650px]]

## Merge Conflicts at PR ##

Since you have cleaned up your feature branch with respect to up-to-date remote master before you pushed your feature branch, PR should not complain about merge conflict. However, if there was already a PR when you request yours and that older PR get merged into the master branch, the master repo has a new commit, and you may get a merge conflict. In this case, you will do the similar thing like you did before you pushed your branch:

```git
// fetch up-to-date master branch 
git checkout master
git fetch origin master
git merge origin/master

// rebase your feature branch to updated master branch
git checkout feat/comment_type
git rebase master
... possible merge conflicts ...
... resolve merge conflicts ...
git add <conflicting_file>
git rebase --continue

// push your branch to public repo
git push --force-with-lease
```

Let's see what this would look like in our project. Let's say I have cleaned up my work and pushed to public branch. I go to Github repo and make a PR. I notice that there exist a PR made by Sandy and Julie:

[[images/merging_3.png | width = 650px]]

People make comments and reviews on each PR, and the PR made by Julie and Sandy gets merged into the master. I notice our PR now has a merge conflict:

[[images/merging_4.png | width = 650px]]

Although I could make a resolve conflict using Github online editor, I decide to resolve conflict on my local machine (and this is recommended). I pull from public repo and merge master into origin/master:

```git
git fetch
git checkout master
git merge origin/master
```

[[images/merging_5.png | width = 650px]]

Now I try to rebase my feature branch onto master branch, but you get a merge conflict:

[[images/merging_6.png | width = 650px]]

I resolve the conflict, and finish rebasing:

```git
// resolve conflict
vi README.md
git add README.md
git rebase --continue
```

[[images/merging_7.png | width = 650px]]

Now I push my local branch to public repo:

```git
git push --force-with-lease origin feat/comment_type
```
When I make a PR, it should not complain about any conflict, so I push to the public repo and I should be good to go!:

[[images/merging_8.png | width = 650px]]

## Bonus: deleting merged branches ##

after pushing your feature into the master, you may want to keep your feature branch on local/public repo for records. But if this often causes a huge branch list, which makes you harder to find a branch to work on. If you do want to delete a merged branch, run the following:

```git
git branch -d <feature_branch> // delete the local branch
git branch -rd <remote-tracking-branch> // delete remote tracking branch
git push <remote> <feature_branch> -- delete // delete remote branch
```