This introduction describes for beginners how to bootstrap your development environment on MacOSX.

### IDE 
The first thing you definitely need is an Editor where you will write your code, it is also called IDE(Integrated development environment). We recommend to use [Atom](https://atom.io/), but [Sublime](http://www.sublimetext.com/) is also just fine for it.


### GIT
to manage code you have to use git. To learn more about it, take a look at [Git Beginner's Guide for Dummies](https://backlogtool.com/git-guide/en/)

Check, whether it already installed on your system. To do that go to the Terminal and type ```git``` there. If "go to the Terminal" doesn't say you much,  take a look at this [video](https://www.youtube.com/watch?v=zw7Nd67_aFw)

Most likely your MacOSX setup also doesn't have a XCode installed. In order to use git and any other developer relevant tools it have to be installed. 

If you don't have git installed. Run ```brew install git``` in your Terminal window. Most likely you also have to install **brew** for it, how to do it see on [brew's homepage](http://brew.sh/)

### Source Code
After you have checked git on your system, go and clone repository. For that open your Terminal window and write the following:

     $ git clone https://github.com/startup-boilerplate/homepage.git

The command should get the code to your computer. The next step, open that code in your Atom IDE

     $ atom homepage

Now you have to see the code in your code Editor.

