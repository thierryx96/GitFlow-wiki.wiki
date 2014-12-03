## Prerequisites:
* Git installed on local machine
* Public private key pair has been generated
* [ssh key has been added to github](https://help.github.com/articles/generating-ssh-keys/#step-3-add-your-ssh-key-to-your-account)

## Useful commands

_Best to run in gitShell / git bash_

### ssh-add -l
lists the SSH identities in use by local ssh agent

### ssh-agent -s   
launches the SSH process

### ssh-add -D
deletes all the ssh identites locally

### ssh-add ~/.ssh/github_rsa
Adds an SSH identity to the ssh agent for the key found at: c:\Users\%UserName%\.ssh\github_rsa


### ssh -T git@github.com 
tests the ssh logins

[More info](https://help.github.com/articles/error-permission-denied-publickey/)



## Peristing the SSH configuration after system reboot.

Add an environment variable mapping %HOME% to c:\Users\%UserName%

This will fix an issue where the identify has to be readded after each reboot as is allows the ssh-agent to find the key in its default location.