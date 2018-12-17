* [Background](#background)
* [List of Steps](#list-of-steps)
* [Summary of Steps](#summary-of-steps)

# Background
This is a quick primer giving the minimal steps for making changes to a Boost library.

The intended audience for this page is for those that are are newish to Boost, have a desire to make changes to one of the libraries, but are unsure of the steps.

You should at least be familiar with git.  If you are new to git, then you should checkout [Getting Started With Git](https://github.com/boostorg/boost/wiki/Getting-Started-With-Git).  Another good starting reference is the Boost [Getting Started](https://github.com/boostorg/boost/wiki/Getting-Started).  That guide gives a number of prerequisites, which are also needed here.  In addition it provides more details than this page provides.

In this guide, we use use the date_time library as the example.

# List of Steps
NOTE: This is one way to accomplish the task.  There are most likely alternate ways to do this.  Also an assumption is that one intends to make changes to one of the Boost libraries and not the Boost super project itself.

Rembember our example library is date_time.  You will need to replace this with the library that you intend to work.

* `git clone https://github.com/boostorg/boost.git`
  * This checks out a full copy of the Boost super project.  You won't be able to make any push requests against this!
* Create a fork for the library you are intending to edit.
* `cd boost`
* `git submodule update --init`
  * This checks out all the modules
* `./bootstrap.sh`
  * Run the Boost bootstrap command.  The above is the linux version of the command.  This sets everything up and builds `b2` which is the program used to build Boost.
* In project-config.jam, set the line `libraries =` to `libraries = --with-date_time`
  * The date_time has no dependencies, so we are telling the Boost build system that it only needs to do a minimal build.  If the library you select has other dependencies you will need to include them.  Or you can just leave the line alone to have the entire Boost system build.
* `cd libs`
	* Go down into the boost/libs folder.
* `rm -rf date_time`
	* Delete the directory of the library that you intend to be working with.  When you cloned the Boost super project, the entire Boost library was downloaded.  But this form is not appropriate if you intend to contribute changes back to the Boost community.
* `git clone https://github.com/YOUR\_GIT\_NAME/date_time.git`
	* Clone the library that you just forked so you can begin working with it.
* `cd date_time`
	* cd into your library's repo
* `git checkout -b MY_FEATURE`
	* It is always a good idea to work off of a branch rather than work on the **develop** branch.
* `../../b2`
	* This will build your library.  Whenever you make changes that you want to check on you will need to run this command.
* `cd test`
* `../../../b2`
	* Whenever you make changes you should run the tests to make sure that you didn't break anything.  Also, depending on your changes, you should consider adding your own tests to verify your changes.  It also helps others to let them know if they do something that breaks your changes.
* `git push origin` MY_FEATURE
	* This pushes your branch out to the github.  Once this is done, you can just to `git push` to add any more changes off of this branch.
* When you are ready to submit your changes for review, do **pull request** off of the library's original github repo.

# Summary of Steps

* `git clone https://github.com/boostorg/boost.git`
* Create a fork for the library you are intending to edit.
* `cd boost`
* `git submodule update --init`
* `./bootstrap.sh`
* In project-config.jam, set the line `libraries =` to `libraries = --with-date_time`
* `cd libs`
* `rm -rf date_time`
* `git clone https://github.com/YOUR\_GIT\_NAME/date_time.git`
* `cd date_time`
* `git checkout -b MY_FEATURE`
* `../../b2`
* `cd test`
* `../../../b2`
* `git push origin` MY_FEATURE
* When you are ready to submit your changes for review, do **pull request** off of the library's original github repo.