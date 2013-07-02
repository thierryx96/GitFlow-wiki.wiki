# PEL Workflow

Our workflow is based on [GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html) (_not_ Git Flow, which is designed for separate releases instead of CI).

GitHub master is our source of truth. All builds are built from that, which means that changes need to eventually end up there.

Our baseline workflow is to create a local branch (make sure your local master is in sync with GitHub first!), and push that branch to a new branch on GitHub with the same name. Make changes locally against the branch, commit local as frequently as you want, and rebase your local branch off the GitHub branch if someone else is working on the same branch. **Never rebase your branch off master**. The reason is that rebase creates _whole new commits_ to replace your old ones (which are discarded) - but you've already pushed those commits! Once you have pushed even a single commit from your local branch to GitHub, you're merging from here on in if you want to update from master. There is lots of bad advice out there about rebase, including on StackOverflow - be careful about straying from this workflow.

Once you have a few local commits, rebase off the GitHub branch (if somebody else is working on it too) and then push your commits up to the GitHub branch. There is no need for review at this stage (but you can ask for one if you think it's warranted).

## Local Master

Try to avoid making commits against your local master. You can cause a bit of a headache if you create a fresh branch and it includes commits you haven't pushed yet - you end up with that commit on GitHub master when you push your local master, but that commit is **also** in your branch, and will be included in the eventual merge. This isn't a disaster but it can be confusing.

If you do make commits against your local master, they end up outside our code review system (which uses pull requests from branches). If you do this for minor unreviewed tweaks, make sure you push them immediately so you don't accidentally create a branch which includes unpushed commits.

## Commit Local

Commit local frequently. It gives you a good history of what you've done and lets you make contextual commit comments soon after you make the changes, instead of ages later when you've forgotten what you did and have a big chunk of work to do.

Also try to do a commit local both before and after you do a resharper cleanup, if it's going to significantly alter the file structure. This lets us review functionality changes separately to major resharper refactoring. This isn't a requirement but does make life easier when doing code reviews.

# Update Your Local Repo

Always rebase your local master off GitHub master, and your local branch off the matching GitHub branch. **Never** rebase one branch off another branch (or master). **Never** rebase off someone else's local repo.

If your branch is going to live for a while, make sure you're merging from master from time to time to avoid conflict hell down the track. You can either make sure your local master is up-to-date and merge from that, or merge directly off origin/master. Make sure you Pull (which is fetch then merge) and don't rebase.

The basic workflow should look like this:
- ... Working away on branch ...
- Commit! Hey, it's been a while since I synced with master.
- Rebase from GitHub branch to get any commits others have made.
- Check that someone else hasn't merged for you recently!
- Merge from GitHub master, resolving any conflicts. Make sure you commit the merge (usually automatic).
(Alternatively, switch to local master, rebase from GitHub master, switch to local branch, merge from local master, make sure you commit the merge).
- Push your merge commit to the GitHub branch so everybody gets the merge (and someone else doesn't do the same merge!)
- Back to work!

# Push to GitHub branch

When you're ready for a review or need to share code, push your local branch to a new GitHub branch. Do this early and often - consider doing it as soon as you create the branch.

If you've left it for a while to push your branch to GitHub, you may find it takes a very long time. **As long as you haven't pushed this branch at all and it is purely a local-only branch**, you can rebase off master to solve this problem. This is the one-and-only time you should rebase a branch off master. If you have shared even a single commit with another computer or with GitHub, you should solve this by **merging** from master instead.

# Pull Requests

Create a pull request early. It's an opportunity for others to comment/review your work as you go. A pull request is not necessarily ready for merging, so **do not** jump onto any old pull request and merge it.

# Merge to master

Once your branch is ready for merging, jump onto your pull request and add a comment that you're ready for review and merge. If somebody has already been tracking your branch they will get on and review it, otherwise someone will (hopefully) volunteer, review, and hit merge. If it goes too long without a review, ask around for a volunteer.

# Review

When preparing or reviewing a request for merge, make sure you go through the [QA checklist](QA-Checklist).