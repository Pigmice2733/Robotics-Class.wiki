Eclipse is a general-purpose programming environment that you can extend easily with plugins. To follow this page, you need to follow the instructions in [[Installing Eclipse]] first. 

The following is what I think are the minimal amount of skills you should know to be effective. Over time, you'll learn more of the features and more of the shortcuts. If you learn something useful, feel free to edit this page and add it...especially if you find introductory videos that might help.

# Workbench Concepts

The *workbench* is the graphical user interface of mini-windows and things.
The first thing to notice is that you can drag the mini-windows (called *views* any where you'd like to change the layout).

* View :: A mini-window or panel that *does something*.
  * Go to **Window > Show View** to open new panels
  * Views can be dragged around the screen to either be added next to something (like a tab) or to define a whole new screen section.
* Controls :: controls a view panel, including:
  * Closing or moving
  * Minimizing makes it *transient*
  * Maximizing
  * Restoring
* Perspective :: Layout organization for a purpose. For instance, switch to the **Java** perspective for editing Java code, but change to **Java Debug** when debugging your code.

Watch [this video tutorial](http://eclipsetutorial.sourceforge.net/workbench01/lesson01.html).

# Common Views

Obviously, the most common *view* is an editor that lets you edit Java source code. However, here are some others that you'll encounter;

* Package Explorer :: View files and components. The *Project Explorer* is similar but used for other languages than Java
* Problems :: Shows errors in all projects
* Javadoc :: Shows documentation of the thing your cursor is on
* Console :: Shows output from =System.out.println()= calls
* Junit :: Shows results of running tests
* Task List :: Connects to [our Github issues](https://github.com*Pigmice2733*Robotics-Class/wiki/Installing-Eclipse#connect-to-issue-tracker)

# New Projects

Projects get added to Eclipse by creating a *new* project or by *importing* a project.

* Each project has a *nature*, like Java that define its abilities (like how it should build itself)
* The series of dialog panels you need to fill in when creating/importing a new project helps *define* it.
* Imported projects may be in `git` folder
* Eclipse stores its information about a project in a *hidden* files: `.project` and `.classpath`. You can share these settings if you check them into Git.

# Navigation

Jumping around your code, can better than searching, so I suggest learning these:

* `Command` and mouse click (or `F3`) to jump to definition of a function or where a variable is defined.
* `Command [` to go back to where you were
* `Command .` to go to next error. Hover your mouse over the red line to see the error (or look at the **Problems** viewer)
* `Shift Command .` to go back to previous error

# Formatting

The **Source** menu has a lot of options, and most you probably won't use very often, but you will want to know these:

* **Format** is very useful to organizing your entire source file
* **Toggle Comments** takes the line (or region if high-lighted) and comments (or un-comments) it.
* **Generators** aren't too helpful for us, except the `toString` which generates the header for how a class instance would be displayed.

# Refactoring

This menu has a lot of very cool features that may take a while to get at using. Begin with the following:

* **Quick Fix** brings up a menu of possible solutions to an error. Often this is what you want, so learn the shortcut: `Command 1`
* **Rename** changes the name of a function or variable everywhere it is used. Its shortcut is `Command Option R`
* **Extract variable** takes the highlighted code and turns it into an assigned variable. If you duplicate code in a function, using this will replace all that duplicated code with a single variable. Very nice.
* **Extract method** is similar, but attempts to create a method that does the work of the high-lighted code. Play with this.
* **Inline** is the opposite, and replaces a variable reference with its value.
