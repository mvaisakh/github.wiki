## Committing Changes

Since you've done your changes, it's time to commit them.

**What's a commit BTW?**

Well, I ain't telling you that. Google it ffs.

Now, to commit changes

Use: `git commit -a`

The `-a` here refers to all the files that have been changed.
After executing the command, use an editor would open up in the terminal itself. The first line is meant to be the message that'll show up in the commits page of your repo. I'm not going to show that either.
**Make sure that you don't use the `-a`if you're committing partial changes**
If you hit `return`after the message line, this will add the details about your commits.

Well if you're in no need of details of your commits, then you can straightaway add message line by typing in

`git commit -m "<your message>" `

Eg: `git commit -m "Hahahah.. My first ever commit!" `

Then an output will show up showing how many files got committed and your commit message too.
Done! You've committed the changes.!

**NOTE**: One thing I would like to say is that when you're committing some change, and that change doesn't belong to you, commit it with authorship. To do this:

`git commit -a --author="username/name <email of author>"`

Eg: `git commit -a --author="mvaisakh <vaisakhmurali@gmail.com>"`

Voila! Proceed to pushing.

## Pushing Your Commits

To push your commits to your repo, 

`git push <remote name> <branch name>`

Eg: `git push origin du`

Here `origin`is the remote name as it is cloned by `git clone`. Remote names can differ. Also `du` is the branch name.

You can also add branches using the command

`git checkout -b <branch name>`

Eg: `git checkout -b du` 

Here `du` is the new branch.

After executing the `git push` command, a line will show up asking the username for github. Type in your username. After your password will be asked (Remember, the password will be masked and won't even show up as "*" in the terminal just as when you install anything using `sudo`.)

Voila! Now pushing part will show up. This will take time according to your internet connection speed.

### Thanks a lot for reading my guide! Hope this helps. I will be adding more to this guide when I can. ✌