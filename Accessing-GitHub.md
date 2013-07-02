# Source Control - Accessing GitHub
## Location

Our repositories are at github.com/PacificEnv. You can log in to github using the user account PacificEnv. Do not commit using this user account - instead add your own user account. Despite the Terms of Use prohibiting multiple accounts, GitHub have advised that they are fine with people creating multiple accounts:

>     Hi Lionell,

>     We don't recommend creating more than one user account because many users find that juggling
>     multiple logins creates more problems than it solves, which we're not able to provide support 
>     for. In most cases, personal and work projects can be kept separate by using organizations.

>     That being said, though, there's nothing actively stopping you from creating a second account 
>     with a different email address! Just keep in mind that you'd need to carefully manage which 
>     identity you're logged into at any time - we may not be able to help you with problems that 
>     arise from mixing up your personal and work accounts, if you choose to set that up.

>     Please let me know if you have any other questions!

>     Cheers,
>     Haleigh

## Software

Whichever software you use, make sure you select the option to "Checkout as-is, commit as-is". Technically, you want "core.autocrlf" set to false.
Visual Studio Plugin

Search the extension manager for "Git Source Control Provider". Get the one called exactly that, by Yiyi Sun et. al.. Once it is installed, you will need to go in to Tools, Options, Source Control and select it under Plug-in Selection. The default merge tool is awful - if you have WinMerge installed you can point it to winmergeu.exe and it should wire everything up fine.
Stand-alone Apps

TortoiseGit is probably the most familiar option.

Git Extensions is excellent, but you may find the Visual Studio plugin doesn't work. You will need to move it to somewhere that's not on a UNC path and point Visual Studio at wherever you've put it. If you download and install it you will get a newer version than if you install it through Visual Studio.

There should be nothing stopping you from using other git software.

## Basic Use
### Clone, Commit, Push

Your first step is to clone the repo. The main EnviroSuite repo is at github.com/PacificEnv/EnviroSuite.git.

This creates a local repo and a working copy. You make changes in your working copy, commit them to your local repo, and then push them to the github repo. Commit to your local master as frequently as you want, making sensible comments. Code review should generally be done as you're pushing to github. Whether you 'flatten' the whole change set into a single commit, or push up your whole local commit history, is up to you, and will probably depend on how messy your local work was.
Keeping up to date

You need to keep your local repo in sync with github. You have the choice of either doing separate fetch and merge steps, or just using pull - which will perform a fetch, and then merge into your current branch. Keep in mind this will not update the working copy on other branches. [More details here](Rebase-or-Merge).

The short answer, especially if you're used to subversion, is to just do a rebase.
