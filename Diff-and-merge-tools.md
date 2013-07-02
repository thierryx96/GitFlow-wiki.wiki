In particular, the tortoise merge tool seems to be fairly unintelligent, and makes you do a lot of things manually that the tool should solve for you.

To switch to using WinMerge, first install WinMerge (obviously) and then set your merge command to:
C:\Program Files (x86)\WinMerge\WinMergeU.exe -e -u "%merged"

If you're using Git Extensions, the merge tool dropdown doesn't look like it has WinMerge, but if you type WinMerge into the box it will auto-fill all the needed settings.