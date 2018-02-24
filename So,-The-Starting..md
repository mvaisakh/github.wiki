# **LET'S GET STARTED**

## Forking a repo.


***
To get started, since forking is the simplest method possible to work on a tree is to fork it. Well forking is meant to make a copy of a repo and then editing it and resubmitting the committed changes to the major devs (in case of android devs) as _pull requests_.

To fork a repo use the fork button:

![Fork](https://image.ibb.co/dXbmKQ/Fork.jpg)

On clicking this button the repo you're trying to fork (for instance device tree here; or a vendor tree) will be cloned to your account.

Or if you trying to be pro (which I don't recommend) you'll have to clone the repository straightaway and create a repo in your account and push it from there. I will get back to that in a later section.

## **Cloning the forked repo**

So since you've got your repo forked, let's get to the editing part.

Bring up the terminal using `Ctrl+Alt+T` and `cd` to your directory to wherever you want to clone (unless you want to clone it in your home directory)

Use:
`git clone <link to your repo>`

You can also add `-b <branch name>` to clone a specific branch from a tree.

So for example I'm cloning my forked tree to my local directory. 

`git clone -b du https://github.com/mvaisakh/android_device_motorola_cedric device/motorola/cedric`

You can also add a `directory` (like I've added a path) to clone the repo to your specified directory.

And then some cloning stuff will show up. This will depend upon on your internet connection speed(that is slower speeds, more time to sync).

**Voila!**
**You have your repo cloned!**

## Editing the repo

So, now to the editing part,

Edit the files as necessary using the command `nano` or `gedit`.

### Adding files to commit

**After editing**,
If you're adding some new files,

`git add <filename>`

eg: `git add AndroidProducts.mk` (My android AndroidProducts.mk wasn't in the tree, so I'm adding it.)

Or if you have multiple files, and you're lazy AF to git add always to add files use this command:

`git add --all` or `git add .`

Files will be added to your commit once and for all.

You can check the status of your local repo by typing in:

`git status`

An output would show up showing all the changed and uncommitted files. (I'm not showing that. Get some experience yourself ffs)

You can also remove the file and it will not be committed with the change you're committing.
Use 
  `git rm <filename>`

To check whether the change is committed or not `git status` will help.

You can also discard the changes done by doing:
  `git checkout <filename>`

This shows that you've got the files edited and ready to commit. Move on to the [Next page](https://github.com/mvaisakh/github/wiki/Well,-The-Ending,-I-guess)