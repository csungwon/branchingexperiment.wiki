### Git Feature Branch Workflow with Rebasing ###

In contrast to Centralized Workflow, where each developer pushes their local `master` branch to a single central repository, Feature Branch Workflow enforce that feature development should be dedicated within a feature branch and the feature branch is merged to `master` only when the feature works properly. The main benefit of Feature Branch Workflow is that the main code is not touched while features are being developed. This means that only a working code exists in `master`, which you may want for your continuous integration environment.

When following the Feature Branch Workflow, there is not really a requirement on how one should integration the feature branch into `master`, and people usually choose between merging and rebasing. Since this topic is already controversial, I won't compare the two, but I want to show what the actual workflow would look like if we enforce rebasing to merge a feature branch into `master`.

## Problem with Merging ##

One of the motivating reason that one might prefer rebasing over merging is that merging may make the working history messy because a commit is created when merging two branches.

![This is the figure caption][fig_id]

[fig_id]: images/intro_1.png "This is where the title goes" height=45px width=120px