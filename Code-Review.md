This page tells how a MOOC learner may have his/her code reviewed. This requires some care. The following instructions may be followed on Un\*x based machines (Linux, MacOSX). The difficulty in this organisation is the number of connected repositories: there is the original repository `https://github.com/paracamplus/ilp9.git`, your Git\* hosted repository and your local repository (the one on your computer).

## Download code ##

Sign up with GitHub or GitLab (say Git\*). We suppose that your login is `someone`. Direct your browser to https://github.com/paracamplus/ilp9 and click the `Fork` button. This will create your own repository named `someone/ilp9` and fill it with a snapshot of the code of `paracamplus/ilp9`. What you now have is a Git\* hosted clone of the original repository:

![sketch1](https://raw.githubusercontent.com/wiki/paracamplus/ilp9/Images/sketch1.png)

You may open your Git\* repository to friends and give them various rights to read or write or commit, etc. The Git\* repository acts as a remote store shared with your friends. The Git\* repository is accessible through the `git` command or via a browser.

Download the code on your local machine from your Git\* (GitHub or GitLab) hosted repository with 

```bash
git clone https://github.com/someone/ilp9.git
```

What you now have is:

![sketch2](https://raw.githubusercontent.com/wiki/paracamplus/ilp9/Images/sketch2.png)

See [how to start Eclipse](https://github.com/paracamplus/ilp9/wiki/Installation#starting-eclipse), to create your Eclipse project and check that all tests are successful. After modifying your local cloned copy, you may preserve it by storing it to your Git\* repository. Preserve your local repository with:

```bash
git add _...all the files you created..._
git commit
git push
```

This also allows you to share your result with your friends who may
get your changes with:

```bash
git pull
```

![sketch3](https://raw.githubusercontent.com/wiki/paracamplus/ilp9/Images/sketch3.png)


## Fixing upstream ##

On your computer, link your local cloned repository to the original one.

```bash
git remote add upstream https://github.com/paracamplus/ilp9.git
git remote -v
```

The second command checks the result of the first command. The interest is that you may now compare your own local cloned repository with the original one.

Now, to refresh your local cloned repository whenever the original one evolves, you just have to run:

```bash
git fetch upstream
git merge upstream/master
```

The first command fetches the new stuff from the original repository to your local cloned repository, the second command tries to merge your local changes with the freshly remotely fetched changes. This merge should be done with intense care. But once done, save the result by pushing it to your Git\* repository. Saving the result allows you to share it with your friends, maintain the history of your work allowing you to backtrack to a previous stage and recover your work should your computer be stolen!

![sketch4](https://raw.githubusercontent.com/wiki/paracamplus/ilp9/Images/sketch4.png)

## Contributing ##

It is better to work every assignment separately thus, create a branch in your local repository for every assignment with:

```bash
git branch q3.4-someone
git checkout q3.4-someone
```

The first command creates the branch dedicated to your work on the assignment named `q3.4` followed by your name (so other people may find your branche more easily), the second command switches your current local repository to that branch. Note that you can list the existing branches with `git branch`. 

When you are done with your assignment, commit your changes locally then push them on your Git\* hosted repository. Let your friends review your work and when you are happy with the result, create a _pull or merge request_ that is, a request saying that you want to push to the original repository your magnificent solution to the assignement. This request is prepared by your Git\* when comparing the original repository with your Git\* hosted repository and sent to the original repository. The owner of the original repository will see that pending request and process it. The comparison needed to prepare the merge request should probably be between the base master `paracamplus/ilp9` and branch `master` and your head fork `someone/ilp9`, compare `q3.4-someone`. 

## Reviewing other contributions ##

When your pull request is registered on GitHub, you receive a mail saying that `you can view, comment on, or merge this pull request online at` followed by an URL looking like (the last number `3` is an example):

```url
https://github.com/paracamplus/ilp9/pull/3
```

You can comment other pull requests after looking carefully to the suggested modifications. Everybody (and the originator of the pull request as well) may see the comments.

Specific information on who review the code of whom will be given during the course of the MOOC.
