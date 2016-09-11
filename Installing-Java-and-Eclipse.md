Here are the simple instructions for install Eclipse and getting your development environment running:

# Install Java

Before you can do anything with Eclipse, you need to install Java,
version 8 (we&rsquo;ll need it for the new **Neon** release of Eclipse).

-   Click [this link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
-   Click the **Accept License Agreement** checkbox (in the first area
    labeled **Java SE Development Kit 8uXYZ** &#x2026; the number in *XYZ*
    doesn't matter to us)
-   Click the link to your Operating System.

Double-click the downloaded application, and follow the dialogs.

# Install Eclipse Neon

First step is to use your browser to point to [www.eclipse.org](http://www.eclipse.org):

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-website-1.png)

Then keeping clicking&#x2026;

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-website-2.png)

Then, finally:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-website-3.png)

You should now have a version of Eclipse for your computer&rsquo;s
operating system.

## Open the Downloaded File

We call this a *tar ball*. Double clicking on most operating systems
should simply create an Installation application:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-install-1.png)

Double-clicking on the installer application should bring you a
choice. we want **eclipse ide for java developers**:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-install-2.png)

Follow the rest of dialogs (you can choose the defaults).

# Install the Robotic Extensions from FIRST

Find and start the **Eclipse** program you now have installed.

Select **Install New Software** from the **Help** menu:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-1.png)

Click the **Add** button to add a new location where we can get goodies:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-2.png)

Enter the following:

-   **Name:** FRC Plugins (this, you can call it anything you&rsquo;d like)
-   **Location:** <http://first.wpi.edu/FRC/roborio/release/eclipse/>

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-3.png)

Click **OK**

Select the **Robot Java Development** module, and click **Next**:

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-4.png)

After this is installed, go to the **Workbench** and you should then be
able to follow along with the rest of our instructions for
downloading our project code.

![img](http://howardabrams.com/pigmice/00-getting-started/eclipse-5.png)

# Connect to Issue Tracker

Eclipse has the ability to connect to the Issues we create in our Github repository. This gives us the following features:
* See what needs to be done from our editor instead of going to the web site
* Change tasks (like assignments and updates)
* By *Activating Task*, Eclipse can show only the files that pertain to the task
* See more features at [online support site](http://www.eclipse.org/mylyn/start/)

Let's show you how to connect your Eclipse installation to our Issues.

First, let's install the connect. Select **Help > Install New Software...**
![](http://imgur.com/yDwQ6YV.jpg)

Click the **Add** button and enter the following URL: `http://download.eclipse.org/egit/github/updates/`
![](http://imgur.com/jlRCZ1s.jpg)

You can give it any name that you want. Select the *Collaboration* toggle button and click **Next**:
![](http://imgur.com/z4oZlQJ.jpg)

Just work your way through the installation dialogs until you are complete. 

If the **Task List** isn't already displayed, show it via the **Window > Show View** menu:
![](http://imgur.com/LOPEW2R.jpg)

The **Task List** will be empty at first. We need to add a *repository connections* to our Github project. Click the top-left icon and select **Add Repository...** from the pull-down menu. You will need to do this for each Github project you wish to track:
![](http://imgur.com/UeM3puJ.jpg)

All of ours will be a **Github Issues** type:
![](http://imgur.com/eTugAKA.jpg)

Let's begin by joining the Bunnybot Simulator project. Enter `https://github.com/Pigmice2733/bunnybot-machines` for the **Server** (the Label can be anything you wish), and enter your credentials:
![](http://imgur.com/8jm3E9q.jpg)

You might want to have it save your password. With a repository connection, you will have one or more *displays* of the issues. They call them *queries*. Since you'll need to enter one, let's display all the Open Issues. Call the **Title** something like "All" or "All Open" and deselect the "Close" checkbox:
![](http://imgur.com/P6scSty.jpg)

You could have a list of just the ones assigned to you by entering in your user name:
![](http://imgur.com/TBNAsXQ.jpg)

What does it look like when you have it done? Kinda like this:
![](http://imgur.com/KhrZSVV.jpg)

Now that you have it installed, learn how to use it with this [comprehensive tutorial](http://www.tasktop.com/mylyn/tutorial), or this [quick video overview](https://www.youtube.com/watch?v=IEyjpDrHCjc) and follow along with our [[Using Eclipse]] guide.