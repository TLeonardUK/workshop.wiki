# Submission Workflow

## Git branching
One of the great advatanges of using git is it allows you to create and switch branches trivially without having to sync the entire workspace multiple times. You can also create and throw away branches with any of the worry or overhead that comes from doing that in other source control systems you may be familiar with (eg. perforce).

We rely on this heavily in our workflow.

## Mainline branch
The mainline branch is our source-of-truth, it's what contains the current state of the engine and should always be stable.

Changes are never submitted directly into the mainline branch. Instead when people work on tasks they should create a feature branch, make their changes in that branch and then initiate a pull request to get their changes merged into the mainline branch.

## Creating a new branch
You can create a new branch in github desktop by just clicking the "current branch" button at the top of the window, typing in a name and hitting new branch. And that's it, you are now working in your own branch.


![Create branch](media/create-branch.png)


Our branch names should follow the following syntax:

feature_feature_name (eg feature_dx12_renderer)
task_task_name (eg. task_fix_bug123)

Feature branches should be use for very large widescale changes, task branches should be used for small individual changes such as fixing bugs.

## Publishing branches
Once you've created your new branch, its initially only on your local machine, for it to be visible to other people on the git server you need to publish it. Simply click the publish button next to the branch button to do so.

## Switching branches
You can now switch back and forth between different branches using the same "current branch" button you used to create a branch. Switching branches occurs in-place, so you only have once repository instance on disk at a time. Switching is usually very lightweight as it will only syncronize the differences between branches.

## Commiting changes
At this point you can create and commit as you wish to your local branch.

Git will automatically detect changed files and github desktop will show these changes on the left hand side of the window. Simply tick the changes you want to commit, give a description summary and description and then hit commit.

![Commit Changes](media/submit-changes.png)

## Pushing Changes
Your changes are now committed to the branch on your local machine. To make them visible on the remote server so others can see them you need to push them. Again, hit the button that says push changes on it, and job done. 

You may be told that you cannot push as there are newer files on the remote server. If so you will need to pull the changes from the remote server (and merge if neccessary) before then pushing your changes. Again, the button in github desktop will change based on context to the action you need to perform.

If you encounter issues with pushing that you aren't sure how to resolve - perhaps merging errors or similar, reach out and ask on the slack channels and someone will be able to help push you in the right direction.

## Creating a pull request
So you have your changes and they are all nicely in your own branch. The next step is getting them reviewed and merged into the mainline branch.

This is done by creating a pull request. This is fairly straight forward. 

First got to the github repository page: [https://github.com/tleonarduk/workshop](https://github.com/tleonarduk/workshop)

Then select the "Pull Requests" tab and select "Create Pull Request". The next page will show you the target branch on the left and the branch you want to pull into it. You want to change the left hand branch to your branch with the changes in it.

![Create Pull Request](media/create-pull-request.png)

Once you click create you will be given the option to fill in a description about the pull request as well as assign assign reviewers to it.

We require at least one person with approval privileges reviews a change before accepting it.

## Pull requests
Your pull request will now be visible to everyone and be capable of being reviewed and commentary given. Please respond in a timely manner to any comments people leave.

Once you have the required number of approvals you will get a green merge button at the bottom, once you hit that your changes will get merged into mainline. Your original branch will also be destroyed.

Any changes you make to your branch after the pull request will invalidate any approvals you already have, so try to make sure your pull requests are as complete as possible before requesting they are pulled into mainline.

![Merge Pull Request](media/merge-pull-request.png)

When you have the merge button available you will have 3 options of merge types.

- Create a merge commit
- Squash and commit
- Rebase and merge

These handle how the changelist history from the branch is merged into mainline. 

Creating a merge commit will add all commits on the merged branch into mainlines history. Squash and commit will merge them all into a single commit.
Rebase is a little more complex and can be read up on.

In general we prefer merge commits for this project.