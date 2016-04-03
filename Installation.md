To install the code on a Un*x machine (Linux, MacOSX), there is more than one way. Special care should be taken on Windows XP. In any case, you must install [Java 8](https://www.java.com/fr/download/) and [Eclipse](http://www.eclipse.org/downloads/) (IDE for Java developpers). 

On Windows XP
-------------

You must install [Cygwin](http://cygwin.com/setup.exe) to get the Un*x utilities recompiled for Windows. 
To the default bundle proposed by Cygwin, you must add (from the Development section): `git`, `gcc` and `make`. 

Don't forget to add to your PATH variable the `c:\cygwin\bin` folder (see [how to do it](http://java.com/en/download/help/path.xml)) containing these utilities.

Unfortunately, if the name of the folder where you install Eclipse contains spaces, you will not be able to
recompile Boehm's GC (Garbage Collector). Fortunately, the test suite does not require its presence.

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
This will create a directory looking like `paracamplus-ilp9-94a7f44`, you must rename it `ilp9` with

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

