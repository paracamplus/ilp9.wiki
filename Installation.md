To install the code on a Un*x machine (Linux, MacOSX), there is more than one way. If you want to attend the MOOC, it is better to follow the instructions of [Code Review](https://github.com/paracamplus/ilp9/wiki/Code-Review).

Using `git`
-----------

Refresh your knowledge of Git with that [cheat sheet](http://www.cheat-sheets.org/saved-copy/git-cheat-sheet.pdf)

Download files with
```sh
git clone https://github.com/paracamplus/ilp9.git
```
This will create the ilp9 directory. You may now start Eclipse (see below).

Using `zip` or `tarball`
-------------------------

From the [page](http://paracamplus.github.io/ilp9) download the [zipball](https://github.com/paracamplus/ilp9/zipball/master) or [tarball](https://github.com/paracamplus/ilp9/tarball/master). Expand it with one of the two following commands (where the star should be replaced by the accurate name):

```sh
tar xzf paracamplus-ilp9-*.tar.gz
unzip paracamplus-ilp9-*.zip
```
This will create a directory looking like `paracamplus-ilp9-94a7f44`, you may rename it `ilp9` with

```sh
mv paracamplus-ilp9-* ilp9
```

Starting Eclipse
------------------

Start Eclipse (at least version Luna), tell it that the workspace is the current directory where you built the `ilp9` sub-directory. Goto the Workbench, create a new Java project, name it `ilp9`. After typing the character `9`, click `Finish`. You're almost done!

Check now that the code is running smoothly. In the `Package explorer`, unfold the project, the `Java/src` source directory, the `com.paracamplus.ilp9.test` package, select the `WholeTestSuite.java` file, right-click on `Run as, JUnit test` and observe the green line. The first test will trigger the compilation of the runtime in the `ilp9/C` sub-directory, so you need `gcc` and `make`.

Troubles
--------
Eclipse must be set to use a Java8 compiler and associated runtime. Open Project, Properties, Java Compiler and select 1.8. Make sure that you have a compatible JRE1.8 and configure if not.


