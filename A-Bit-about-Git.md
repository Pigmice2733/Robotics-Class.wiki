# What is Version Control

The Pigmice Team uses **Git** for *version control* and **Github** for *code sharing*.

What is it and why do we use it? This discussion was answer these
questions, and is essentially a *wordier* form of [our presentation](presentation.md).

Feel free to bookmark and use this document as a form of *cheat sheet*
crib note, Git cooking recipes...whatever you want to call it, come
back and jump to the formula you need.

## Undo

Ever make mistakes? Yeah, me neither.

Ever change your Mind? Yeah, me too.

Good thing we have **Command Z** ... which works pretty good.

Until you close your application.

## Versions

Word processors allow you to *undo* to versions days or weeks ago.

Here is a screen shot of how Google Docs allows you to see a
history of commits and by whom:

![img](http://howardabrams.com/pigmice/05-intro-to-git/document-history.png) ![img](http://howardabrams.com/pigmice/05-intro-to-git/document-history-2.png)

## The Case for Code Versions

Automatic versions based on *saved history* doesn&rsquo;t work for code.

For instance, here is version 1 of a `Robot` class that depends on a particular version of `UltraSonic`:

```java
    class Robot {
      Sensor ultrasonic = new UltraSonic(4);
      // ...
    }
```

Here is the code that it depends on:

```java
    class UltraSonic {
        public UltraSonic(int port) {
            // ...
        }
    }
```

However, **Version 2** of our `Robot` class:

```java
    class Robot {
      Sensor ultrasonic = new UltraSonic(4, false);
      // ...
    }
```

Requires Version 2 of `UltraSonic`:

```java
    class UltraSonic {
        public UltraSonic(int port, boolean flush) {
            // ...
        }
    }
```

If you decide that you like version 1 of `Robot` better, you also
need to go back to version 1 of `UltraSonic`, otherwise the code
won&rsquo;t work.

The important thing to remember is you can&rsquo;t change one file
without changing the other.

## Code Versioning

A *version control* system, allows you to create a **version** that maps
to every file in your project.

Changing to version 42 of your project will adjust all files to
that version.

# Version a Project using Git

Turning a folder of files into a **Git Repository** is easy.

## Create a Project

First, let&rsquo;s create a new project for our fun:

![img](http://howardabrams.com/pigmice/05-intro-to-git/01-create-project.png)

Make it a **General Project**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/02-create-project-2.png)

Call it anything you&rsquo;d like, like **something**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/03-create-something.png)

## Create Two Files

Let&rsquo;s create two files, by right-clicking on the project, and
selecting **New** and **File**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/04-create-two-files.png)

They can be titled anything you want, and can contain anything too,
but for mine, I will call on `jokes.txt` and the other `poem.txt`:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-two-files.png)

## Share a Project

Now that we have a project, we can turn it into a Git project, by
choosing to *Share* it to a *Team*:

![img](http://howardabrams.com/pigmice/05-intro-to-git/06-share-project.png)

In Eclipse, you&rsquo;ll have to click the top button:

![img](http://howardabrams.com/pigmice/05-intro-to-git/07-create-repo.png)

A project that is *dirty* (meaning files in the project are not
committed into the repository), has a > character in front:

![img](http://howardabrams.com/pigmice/05-intro-to-git/08-empty-repo.png)

If you choose to see the Project&rsquo;s **History**, it will be blank at
this point.

# Committing Changes

The following is the most use recipe, for every change and passes
your unit tests and possibly answers an issue in your collection of
tasks should be committed. I often commit a dozen times a day.

## First Commit

Let&rsquo;s make our first commit, by selecting `Commit...` from the `Team` menu:

![img](http://howardabrams.com/pigmice/05-intro-to-git/09-share-files.png)

What should we commit?

If you are using the newer version of Eclipse, called **Neon**, we&rsquo;ll
tell it what files should be committed by dragging them to the
**Staged Changes** section:

![img](http://howardabrams.com/pigmice/05-intro-to-git/10-first-commit.png)

If you are using the slightly older (but still good) **Mars** version,
you similarly tell Eclipse what files should be committed by
clicking on them:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-mars-commit.png)

Either way, describe the change in the **Commit Message** section and
click the **Commit** button.

## Commit Messages

A version number in Git isn&rsquo;t very helpful, so the first line
of a commit message becomes *very important*, as it is what you and
your team will see as you scroll through the history (yeah, at this
point we won&rsquo;t have much of a history, but you will).

The first line should be a short, active sentence around 50
characters long. If it addresses a bug fix on Github, begin with a
reference to it, like `Issue #9`

Make it in present tense (not past tense) and feel
free to drop superfluous articles, like:

`Issue #9: Add color feature to Robot class`

Separate this first line from the rest of the commit with a blank
line, and after this, wax poetic describing the beauty of your
changed code.

# History of Versions

This section isn&rsquo;t so much a *recipe* as an *explanation*.

## See Commit in History

To see your commit, right-click on your project, and on the **Team**
menu, select **Show in History**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/11-commit-details.png)

Congratulations! Your first Git Commit.

## Commit Explanation

What have we done?

We&rsquo;ve made an initial *snap shot* or *version* of our project.

Let me represent this version as a circle labeled as **A**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-one-commit.png)

The `master` and `HEAD` in our **History** are *pointers* that can refer to
any version... usually the *latest* version. I&rsquo;ll represent them as
purple sticky notes:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-one-commit-with-master.png)

Git doesn&rsquo;t get really interesting until we have a collection of
versions, in our history, so...

## Second Commit

Now, change one of your files, and we&rsquo;ll commit it:

![img](http://howardabrams.com/pigmice/05-intro-to-git/12-make-file-changes.png)

Again, you&rsquo;ll drag the changed file into the **Staged Changes** and
click the **Commit** button when done:

![img](http://howardabrams.com/pigmice/05-intro-to-git/13-second-commit.png)

## Commit Explanation

Our next commit, we&rsquo;ll label **B** always points to an *early commit*,
e.g. **A**.

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-two-commits.png)

The `master` and `HEAD` pointers *automatically* point to the latest
version, and now point to **B**.

Eclipse renders this situation in the **History** tab like:

![img](http://howardabrams.com/pigmice/05-intro-to-git/14-second-commit-details.png)

Let&rsquo;s make our project more interesting.

## More Commits

Make another change, and another commit:

![img](http://howardabrams.com/pigmice/05-intro-to-git/15-third-commit.png)

And how about a fourth change? Now, we have four versions
that we&rsquo;ll refer to as **A**, **B**, **C**, and **D**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-four-commits.png)

However, Eclipse gives a strange, but unique ID to each one.

# Changing Versions

Let&rsquo;s change our *file system* (the files that our on on computer) to
a previous version of all our files.

## Go Back in Time

Let&rsquo;s suppose we wanted to convert our project back to how it was
at our second commit.

Right-click on an older version, and select **Checkout**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/16-checkout.png)

What this does, is re-point `HEAD` to the new version:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-four-commits-to-two.png)

Eclipse shows this as:

![img](http://howardabrams.com/pigmice/05-intro-to-git/17-commit-2.png)

The versions later than `HEAD` are still there, just hidden.

Show them by selecting the **Preferences** menu item, and opening the
dialog under **Team** > **Git** > **History**, and select the **All Branches**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/18-preferences.png)

Now, Eclipse shows all four commits, and the two pointers:

![img](http://howardabrams.com/pigmice/05-intro-to-git/19-all-history.png)

**Note:** The `master` pointer is called a *branch* and will always point
 to the latest version on the *main branch*.

The `HEAD` points to whatever version of your project that is in
your file system. Make sense?

## Change the Past

What would happen if `HEAD` points to a previous version, and you
made a new commit?

Don&rsquo;t do it at this yet, but if you did ...

Git would create a new version, **E**, and it will point to the version
of code that is current (pointed by `HEAD`). The `HEAD` pointer then
moves to that version:

![img](http://howardabrams.com/pigmice/05-intro-to-git/05-commits-to-branching.png)

In other words, two versions would have **B** as a parent.

We would have *branched* the tree:

![img](http://howardabrams.com/pigmice/05-intro-to-git/20-first-branching.png)

> Did you make that commit? **Sigh.** To fix it, you&rsquo;ll need to open up
> **Terminal** and type the following:
> 
>     git reset --hard master
>     git checkout master

## Why Branch?

Why would we want to do this?

Let&rsquo;s suppose we put version **B** on our server, and are now working a
new feature of our project.

However, someone found a bug that we need to fix.

If we fix the bug on **D** version, we might have to do more work
(since changes on **C** and **D** may cause problems).

So we could make a `bugfix` branch that is based on **B**, and do the
work there, release that, and then *merge* that code back on the
base.

## Create a Branch

Let&rsquo;s create a `bugfix` branch. Right-click on the commit where the
branch should begin (we often create a branch on the latest, where
`HEAD` is pointing, but not in this case):

![img](http://howardabrams.com/pigmice/05-intro-to-git/21-create-branch-1.png)

Give it a name:

![img](http://howardabrams.com/pigmice/05-intro-to-git/22-create-branch-2.png)

## Commit to a Branch

Make a change to one of the files, and make a commit:

![img](http://howardabrams.com/pigmice/05-intro-to-git/23-branch-commit.png)

We have a similar history, but this time, we have a pointer, `bugfix`
pointing to our change:

![img](http://howardabrams.com/pigmice/05-intro-to-git/24-branch-history.png)

We could then release our fixed code from this commit.

## Merging Branches

Let&rsquo;s bring the code from `bugfix` to `master`. Normally, this is a
two-step process.

First, we need get on the `master` branch with a *checkout* `master` command:

![img](http://howardabrams.com/pigmice/05-intro-to-git/25-checkout-master.png)

Next, right-click on the `bugfix` branch, and select **Merge**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/25-merge-menu.png)

That&rsquo;s it. Now our **History** shows both branches with a join:

![img](http://howardabrams.com/pigmice/05-intro-to-git/26-merge.png)

We could continue to use either the `bugfix` or `master` branches, and
continue to merge them.

Since branches are easy to make and use, we often create a branch
for each feature and bug.

# Merging Conflicts

If your team mate changes the same code, and commits and *pushes* her
code first, you will need to *merge* that change and resolve the
differences before you can push your code.

We often find this out when we attempt to push and Github rejects it.

## How to Tell you have a Conflict

A merge can result in Git becoming confused as to what code to use.
This is actually good, because you wouldn&rsquo;t want Git to *make a
guess* about something as complicated a code.

Git will actually change the conflicted files, like:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-merge-conflict-1.png)

## Use the Merge Tool

You don&rsquo;t actually have to open a conflicted file. They are shown
with a *red diamond* in the Explorer in Eclipse.  To *resolve* the
conflict, use the **Merge Tool** on either Project or a File:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-merge-conflict-3.png)

## Merge Tool

The **Merge Tool** shows both versions of the file. You goal is to make
the left side &ldquo;good&rdquo;:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-merge-conflict-4.png)

The easiest approach is to use the up and down-looking icons on the
top right to jump from conflict to conflict. You can either change
the text in the left-side editor, or click the a **Copy** button to
take the version on the right (which often is a good guess).

## Then Commit

When done merging, right-click and select **Commit**:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-merge-conflict-5.png)

## Merged Results

If all goes well, you should tell you had a conflict, but that you
had a successful merge of the two branches:

![img](http://howardabrams.com/pigmice/05-intro-to-git/eclipse-merge-conflict-6.png)

Hopefully, you can coordinate with your team mates so that this
doesn&rsquo;t happen too often.

# Summary

-   Git controls history of entire project
-   Easy to make a commit...    **So do it often!**
-   `HEAD` points to version on your disk
-   `master` points to latest on that branch
-   Use **Checkout** to go back in time
-   Create branches for features and bug fixes
-   Merge from source branch to `HEAD`