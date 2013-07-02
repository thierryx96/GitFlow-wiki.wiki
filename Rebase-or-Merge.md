# Git Merge vs. Git Rebase, or how not to make everyone else very angry with you

Most people just stick to one or the other, based on preference, but you can actually create a giant mess in a few situations.

Step one - [read this](http://blog.experimentalworks.net/2009/03/merge-vs-rebase-a-deep-dive-into-the-mysteries-of-revision-control/). It's the best description I've run into so far.

Step two - [read our default workflow](Git-Workflow). It's nice to understand what's going on, but you can pretty much stick to that and be fine even if you don't quite 'get' it (I'm not sure if anyone really 'gets' it, actually).

I think his golden rule goes too far. I have a theory than two people sharing a branch can safely rebase, so long as they never rebase that branch off master - they should both be rebasing their local feature branch off the shared feature branch. This seems identical to rebasing the shared master branch, which seems to work fine.

My (I think safe) version of the golden rule:

_Never ever rebase a local copy of a shared branch from anything other than the master copy of that shared branch._

So, you can rebase local master off GitHub master. You can rebase a private branch off your local master. You can rebase a shared branch off the GitHub copy of that branch. However, once you have shared your local branch, **you must never rebase that branch off anything but the matching GitHub branch.** This theory needs testing, so be careful.

## Basics

Merge takes all of the changes not in your repo, all of the changes in your repo, and balls them up into a "merge commit". You end up with lots of these merge commits in your history, some of them empty.

Rebase puts all of your commits aside for a moment, grabs all of the remote changes into your repo, and then "replays" your changes on top of them.

## Rebase or Merge?

The short answer is if you're working away on local master or a private branch, just rebase. It will mean all of your changes make up one single change set on top of the latest HEAD. It's simple and not dangerous. If you've just done a rebase, you can then safely do a push.

If you're sharing a branch with someone else, you still want to each rebase your local copy - but off the branch, not off your master or GitHub master. Also, only ever rebase off something authoritative - never rebase off someone else's local branch. Rebase your master off GitHub master, rebase your local-only branch off your local master, and rebase your shared branch off the matching GitHub branch. Never rebase a branch off a different branch.

In short, always rebase from the source of truth for your branch - local master, GitHub master, or matching GitHub branch.

If you are pulling in work from one branch to another, or merging a branch back to master, use merge.

## How not to completely throw out lots of work

Merging is fairly safe unless you get it wrong, and then it's really dangerous. [This article](http://www.randyfay.com/node/89) goes into more detail, but basically when you do a merge, you are then entrusted with everyone else's commits and *must* push them back up!

If you are using merge instead of rebase, you end up with a merge commit. Never try to leave files out of this merge commit! It will be a potentially large commit, and if you resolve some conflicts it will include your resolutions. It also includes the merge of everyone else's code into the master - if you unselect files from this commit, you are basically throwing out other people's commits!

## How not to end up with lots of unnecessary work

If you are making lots of commits and frequently running into conflicts, consider switching to merge. The problem with rebase is that you may need to resolve a conflict more than once! Consider this:

You change file A and commit (#1).
Someone else makes a similar change and pushes it up (#2).
You change file A some more and commit (#3).
You change file A even more and commit (#4).
Repeat several times (#5, #6, #7).
You rebase.

- #1 and #2 will conflict. You will have to resolve the conflict (#1/2).
- #1/2 conflict with #3. You will have to resolve the conflict (#1/2/3).
- #1/2/3 conflicts with #4. ..... etc.

In short, if you rebase and get more than one round of conflicts, it's time to cancel the rebase and merge instead.

## Short Answer: Rebase or Merge?

The rule of thumb I'm using (you're welcome to your own) is this:

- Small changes or minor local branch? Rebase
- Larger changes in an area nobody else will touch? Rebase
- High chance of regular conflicts? Merge
- Working with someone else on a shared GitHub branch? Rebase off the shared branch to get each others' changes, merge changes from master.
- Moving back and forth between home and work? ...? Anybody? I don't do this. I think the answer is to do the work using a GitHub branch, and use rebase and push to keep locals in sync with the GitHub branch, and then merge from master to keep up to date.