This page tells how a MOOC learner may have his/her code reviewed. This requires some care. The following instructions may be followed on Un*x based machines (Linux, MacOSX). 

## Download code ##

Sign up with GitHub or GitLab. We suppose that your login is `someone`. Create your own repository (say `myilp9`) and import the original `paracamplus/ilp9` in your new repository which should probably be named `someone/myilp9`. 

Download your code from your repository with 

```bash
git clone https://github.com/someone/myilp9.git
```

See [the installation page](https://github.com/paracamplus/ilp9/wiki/Installation#starting-eclipse), section "Starting Eclipse" to know more about how to create your Eclipse project.

## Fixing upstream ##

```
git remote add upstream https://github.com/paracamplus/ilp9.git
git remote -v
```

This will link your local cloned repository to the original one. The second command checks the result of the first command.

Now, to refresh you local cloned repository whenever the original one evolves, you just have to run:

```bash
git fetch upstream
git merge upstream/master
```

The first command fetches the new stuff from the original repository, the second command tries to merge your local changes with the freshly remotely fetched changes. This merge should be done with intense care.

## Contributing ##


## Reviewing other contributions ##



