The [exercism.io](http://exercism.io/) project allows you to download practice problems in a number of programming languages, solve them, and upload them for others to help advise on improvements (they call them *nits*). To **solve** the problem, you write code that *passes some unit tests* (sound familiar?).

Once you know the basics of Java, use this to help *level up* your programming chops. Here's how. 

# Initial Setup

The following two steps are only done once.

## Create an Account

Use your [Github](http://github.com/) account to register with [exercism.io](http://exercism.io/)

## Install the Local Application

You download and submit projects using the **Terminal** program and their command line utility.

[Click here(http://exercism.io/cli) and select your operating system on the left side menu. You will know it works when you can type the following in the **Terminal** application:

    exercism --version

Next, you need to connect it with your account. You will need [your account key](http://exercism.io/account/key) (just click that link), and then enter it in the **Terminal**:

    exercism configure --key=YOUR_API_KEY

## Install the Gradle

Assuming you have [[installed Java][Installing-Eclipse]], you will need to install [Gradle](https://gradle.org/getting-started-gradle-java/). There are two approaches for installing this:

### MacOS with Homebrew

If you have been using Homebrew (you may have used it to install `exercism`), you can use it to install Gradle. Open up the **Terminal** and type:

    brew install gradle

You should be rocking and rollin'.

### Windows

Click on the [binary distribution](https://gradle.org/gradle-download/) on this page.

### All other Options

Type the following into your **Terminal** program (I think this works with Windows too). First install SDKMan:

    curl -s https://get.sdkman.io | bash

Then install Gradle:

    sdk install gradle 3.0

At this point, we should be able to download and build each project.

# Grab and Complete a Project

Ready for a new problem set? Good! Each problem set is addressed the same way:
 
## Download the Project

Run the following in **Terminal**:

    exercism fetch java

It will respond with something like:

    $ exercism fetch java
    
    Not Submitted:          1 problem
    java (Nucleotide Count) /Users/howard.abrams/exercism/java/nucleotide-count
    
    unchanged: 1, updated: 0, new: 0

This remembers what project needs to be fixed, and downloads it to `~/exercism/java` directory. You will need to change to that directory (er... folder). In the example above, I would type:

    $ cd /Users/howard.abrams/exercism/java/nucleotide-count

Using a Mac? You can use a shortcut shown in this screenshot:

![Screenshot of Finder and Terminal](http://imgur.com/Qu9WDVn.jpg)

## Notice the Test Fails

To get the supporting libraries (as well as to see if you code works), type the following in the **Terminal** *in the project's folder*... that is at the *top* of your new project:

    gradle test

## Configure and Integrate with Eclipse

To get the tests working, you'll want to integrate it with Eclipse. The **Neon** release comes with Gradle support, otherwise, you'll need to [install it](https://marketplace.eclipse.org/content/gradle-integration-eclipse). Next, start with the **Terminal**:

    gradle eclipse

Next, start Eclipse, and select **File > Import...**, and then select "Existing Projects Into Workspace" as import source:

![Eclipse Screenshot](http://imgur.com/y5qIa9Q.jpg)
 
Click the **Browse...* button and find the directory/folder containing the exercise fetched. Should look something like:

![](http://imgur.com/siGbMTu.jpg)

Finally, hit the button labeled **Finish**. It will create a project for Eclipse that will be probably be red with Problems. That is because the tests are failing to compile.

Work on your project, and *right-click* on the project and select **Run As > JUnit Test** to see if the tests pass.

## Submit the Project

When the tests pass, submit it by typing the following into the **Terminal** program at the top of the project folder/directory:

    exercism submit

# Summary

Now, grab the next project like:

    exercism fetch java

And you should end up with an `ETL` project. If you have trouble solving it, check out [this article](http://howardabrams.com/pigmice/06-building-teams/solving-etl.html) written by one of the mentors. Also, there is [this article](http://howardabrams.com/pigmice/06-building-teams/solving-dna.html) for a way to solve the third problem (on DNA encoding).