This page tells how a MOOC learner may have his/her code reviewed. This requires some care. The following instructions may be followed on Un\*x based machines (Linux, MacOSX). The difficulty in this organisation is the number of connected repositories: there is the original repository `https://github.com/paracamplus/ilp9.git`, your Git\* hosted repository and your local repository (the one on your computer).

## Download code ##

Sign up with GitHub or GitLab (say Git\*). We suppose that your login is `someone`. Create your own repository (say `myilp9q3.4` when you are working on assignment 3.4 (it is simpler to have one repository per assignment)) and import the original `paracamplus/ilp9` repository into your new repository which is probably named `someone/myilp9q3.4`. What you now have is a Git\* hosted clone of the original repository:

![sketch1](https://raw.githubusercontent.com/wiki/paracamplus/ilp9/Images/sketch1.png)

You may open your Git\* repository to friends and give them various rights to read or write or commit, etc. The Git\* repository acts as a remote store shared with your friends. The Git\* repository is accessible through the `git` command or via a browser.

Download the code on your local machine from your Git\* (GitHub or GitLab) hosted repository with 

```bash
git clone https://github.com/someone/myilp9q3.4.git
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

When you are done with your assignment, commit your changes locally then push them on your Git\* hosted repository. Let your friends review your work and when you are happy with the result, create a _pull or merge request_ that is, a request saying that you want to push to the original repository your magnificent solution to the assignement. This request is prepared by your Git\* when comparing the original repository with your Git\* hosted repository and sent to the original repository. The owner of the original repository will see that pending request and process it.

## Reviewing other contributions ##

To be done when I know how to do it conveniently... Any ideas ?

