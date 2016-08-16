# Programming Goals

The goal of **good code** is *not* "correct code".

Surprising?

The goal is "*readable*, correct code".

We call readable, correct code: **robust code**.

Why?

Robust code is code that your team-mates can easily read, and
therefore, easily change.

# General Principles

Let me list some guidelines you can apply to your programs... no
matter what the project or language.

## Consistency

Format your code as if it mattered. Because it does.

-   Use the built-in Eclipse *style guide*.
-   Change only if *your team* would rather use spaces instead of tabs.
-   Feel free to use the Eclipse **Format** code feature.

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-format-code-2.png)

## Comments are Code

Comments are great ... but only if they are true.

Comments that are out-of-sync with the code is worse.

Treat your comments like code... Keep them close together.

The exception is *function documents* that go before the function.

Using this feature in Java, allows you to hover over any function
to get its description:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-comment.png)

## Naming Things is Hard

Check out this code we wrote last year.

What does `auto1` do? Based on the comment, you&rsquo;d hope it can be
called to automatically clear the low bar defense.

But what about `auto2`? Or `auto3`?

```java
    public void sonicAuto(){
            switch(getDefenseNum()){
            case 1://Low bar
                    auto1();
                    break;
            case 2://
                    auto2();
                    break;
            case 3:
                    auto3();
                    break;
            case 4:
                    auto4();
                    break;
            case 5:
                    auto5();
                    break;
                    default:
                            //robot does nothing
            }
    }
```

Use Eclipse&rsquo;s *rename* feature to change the name of a function *and all references to it*.

To use it, first high-light the function name or
variable. Right-click and choose *Rename* from the *Refactor* menu ...

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-rename.png)

## Naming Things is VERY Hard

Without any function comments would you know what this does?

```java
    d = absValue(r1.x, r2.x);
```

Yeah, I thought it took the absolute value of a number, but why
accept two parameters?

You have to look at the source:

```java
    public static double absValue(double a, double b){
            if ((a - b) > 0){
                    return (a - b);
            } else if ((a - b) < 0){
                    return (b - a);
            } else {
                    return 0;
            }
    }
```

Perhaps this should be renamed more in line with what it
does... like `distance` or `difference`?

When you create a function, don&rsquo;t force your team mate to look at
the source.

## Refactoring is Good

*Refactoring* is a term we use to rework parts of our code.

Why?

Book authors read and rewrite their novels.
This *editing* process is never done... They claim there is no final
draft, just one draft that gets published.

Coding can be like that. It can always be improved.

This presentation is mostly about how to do this process.

I like the **Refactor** menu Eclipse offers.
For instance, let&rsquo;s suppose we want to place balls around a field
in a random pattern:

```java
    // Place three balls on the field:
    Ball[] balls = {
        new Ball((int) (Math.random() * 100 - 50),
                 (int) (Math.random() * 90 - 45)),
        new Ball((int) (Math.random() * 100 - 50),
                 (int) (Math.random() * 90 - 45)),
        new Ball((int) (Math.random() * 100 - 50),
                 (int) (Math.random() * 90 - 45))
    };
```

Highlight the first calculation and choose **Extract Method** from the
**Refactor** method:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-extract-method.png)

This pulls up a dialog letting you name your method:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-extract-method-dialog.png)

You are then left with a method (function):

```java
    static int randomX() {
        return (int) (Math.random() * 100 - 50);
    }
```

And your code looks like:

```java
    // Place three balls on the field:
    Ball[] balls = {
        new Ball(randomX(),
                 (int) (Math.random() * 90 - 45)),
        new Ball(randomX(),
                 (int) (Math.random() * 90 - 45)),
        new Ball(randomX(),
                 (int) (Math.random() * 90 - 45))
    };
```

Do it again, to create a `randomY()` method, and you&rsquo;ll have:

```java
    // Place three balls on the field:
    Ball[] balls = {
        new Ball(randomX(), randomY()),
        new Ball(randomX(), randomY()),
        new Ball(randomX(), randomY())
    };
```

# Teachable Moments

To level up as a programmer, we often write code that barely works,
and then *refactor* to improve its reliability and readability.

How should I teach that?

Lessons are often *theoretical* (too abstract)   
Or too *practical* (and therefore, too specific):

![img](http://howardabrams.com/pigmice/04-state-machines/teachable.png)

Let&rsquo;s shoot for the middle of these extremes with an example where I
start with adequate code, and then improve it.

This technique can translate to any project and any computer
language.

# State Machines

While I&rsquo;m at it, I will also teach you about [State Machines](https://en.wikipedia.org/wiki/Finite-state_machine), and
this is one approach for training a robot to play our games.

## Simple Example

Think of pushing the **Power Button** on your computer.

It changes the computer into one of two states represented by this diagram:

![img](http://howardabrams.com/pigmice/04-state-machines/fsm-1.png)

Clicking the same button changes the behavior depending on the
computer&rsquo;s *state* ... if it is already on, the button turns it off.
If it is off, it turns it on.

Diagram Glossary:

-   Circles are *states*
-   Arrows are *transitions*
-   Labels, like **Button click** is an *event*

## Think of Game Robots

Played an online game, like World of Warcraft? Think of world&rsquo;s
monsters.

By default, the monsters simply wander around in some pattern:

![img](http://howardabrams.com/pigmice/04-state-machines/wow-wander.jpg)

However, once a player gets close enough, it attacks:

![img](http://howardabrams.com/pigmice/04-state-machines/wow-battle.jpg)

Let&rsquo;s render that behavior in a *state diagram*:

![img](http://howardabrams.com/pigmice/04-state-machines/fsm-2.png)

Monsters in most games are simple and predictable.

## Bunny Bot Machine

Let&rsquo;s attempt to create a state diagram for a robot that could play
last year&rsquo;s Bunnybot competition where each robot would look around
for a ball, pick it up, and carry it into the end zone.

Simple, right?

![img](http://howardabrams.com/pigmice/04-state-machines/fsm-3.png)

Not that simple, but we really could use seven states:

1.  **hunt**: choose random direction and move 20 paces
2.  **scan**: spin 360° looking for ball
3.  **move**: move forward toward the ball
4.  **grab**: pick up the ball
5.  **goal**: orient toward the opposing goal
6.  **run**:  move forward toward the goal
7.  **drop**: leave the ball in end zone

How would you code these seven behaviors?

## What about this?

An initial thought would use a variable to hold the state, and then
an `if...else` statement could determine which to call.

```java
    int state = 1;
    
    if (state == 1) {
        // 1. *hunt*: choose random direction and move 20 paces
    }
    else if (state == 2) {
        // 2. *scan*: spin 360° looking for ball
    }
    else if (state == 3) {
        // 3. *move*: move forward toward the ball
    }
    else if (state == 4) {
        // 4. *grab*: pick up the ball
    }
    else if (state == 5) {
        // 5. *goal*: orient toward the opposing goal
    }
    else if (state == 6) {
        // 6. *run*:  move forward toward the goal
    }
    else {
        // 7. *drop*: leave the ball in end zone
    }
```

Eventually, we talk about changing states, but right now, we could
simply do something like:

    state = 4;

To have the robot enter the *4th state* and grab the ball that it
should already be next to.

## Use Language Features

Lots of `else` statements can be replace with a `switch...case` statement:

```java
    int state = 1;
    
    switch (state) {
        case 1:
            // 1. *hunt*: choose random direction and move 20 paces
            break;
        case 2:
            // 2. *scan*: spin 360° looking for ball
            break;
        case 3:
            // 3. *move*: move forward toward the ball
            break;
        case 4:
            // 4. *grab*: pick up the ball
            break;
        case 5:
            // 5. *goal*: orient toward the opposing goal
            break;
        case 6:
            // 6. *run*:  move forward toward the goal
            break;
        default:
            // 7. *drop*: leave the ball in end zone
    }
```

Cleaner, but in Java, we need to end each `case` with a `break` keyword.

## Get rid of &ldquo;Magic Values&rdquo;

Are we suppose to memorize each of those states and their numbers?

Let&rsquo;s have the state hold a `String`, instead:

```java
    String state = "HUNT";
    
    switch (state) {
        case "HUNT":
            // 1. *hunt*: choose random direction and move 20 paces
            break;
        case "SCAN":
            // 2. *scan*: spin 360° looking for ball
            break;
        case "MOVE":
            // 3. *move*: move forward toward the ball
            break;
        case "GRAB":
            // 4. *grab*: pick up the ball
            break;
        case "GOAL":
            // 5. *goal*: orient toward the opposing goal
            break;
        case "RUN":
            // 6. *run*:  move forward toward the goal
            break;
        case "DROP":
            // 7. *drop*: leave the ball in end zone
    }
```

Now, no more magical values. However, the following code is wrong:

    state = "grab";

Why? Case matters.

## Enums are Better than Strings

Better approach would be to create constant variables.

Java allows you to group a bunch of constant values/symbols.

This is called an `enum` (short for *enumeration*:

```java
    public enum State {
        HUNT, SCAN, MOVE, GRAB, GOAL, RUN, DROP
    }
    
    State state = HUNT;
    
    switch (state) {
        case HUNT:
            // 1. *hunt*: choose random direction and move 20 paces
            break;
        case SCAN:
            // 2. *scan*: spin 360° looking for ball
            break;
        case MOVE:
            // 3. *move*: move forward toward the ball
            break;
        case GRAB:
            // 4. *grab*: pick up the ball
            break;
        case GOAL:
            // 5. *goal*: orient toward the opposing goal
            break;
        case RUN:
            // 6. *run*:  move forward toward the goal
            break;
        case DROP:
            // 7. *drop*: leave the ball in end zone
    }
```

This code looks better, and if we type `grab` instead of `GRAB`,
Eclipse will immediately point it out as an error.

## Let&rsquo;s Define a State&rsquo;s Action

Time to write code for a state&rsquo;s action. Assume we have these two
functions defined:

```java
    void turn(double degrees) {
        // ...
    }
    void move(int steps) {
        // ...
    }
```

The contents of a `go` function to write our `HUNT` state, could be:

```java
    switch (state) {
        case HUNT:
            turn(Math.random() * 360 - 180);
            move(20);
            state = State.SCAN;
            break;
    
        case SCAN:
            // 2. *scan*: spin 360° looking for ball
            break;
        case MOVE:
            // 3. *move*: move forward toward the ball
            break;
        case GRAB:
            // 4. *grab*: pick up the ball
            break;
        case GOAL:
            // 5. *goal*: orient toward the opposing goal
            break;
        case RUN:
            // 6. *run*:  move forward toward the goal
            break;
        case DROP:
            // 7. *drop*: leave the ball in end zone
    }
```

Remember:

-   `Math.random()` returns a fractional value between `0` and `1`
-   Multiple that value by `360` to get a number from `0` to `360`
-   Why do we subtract `180`?

After we move our robot to some random position, we set our next
state. When the `go` function is called again, we will then enter the
code for our `SCAN` state.

## Deepening Complexity...

Not crazy about the amount of code for the `SCAN` state:

```java
    switch (state) {
        case HUNT:
            turn(Math.random() * 360 - 180);
            move(20);
            state = State.SCAN;
            break;
    
        case SCAN:
            for (int d = 0; d < 360; d += 10) {
                turn(10);
                if (eye_sensor.noticeBall())
                    break;
            }
            if (d == 360)
                state = State.HUNT;
            else
                state = State.MOVE;
            break;
    
        case MOVE:
            // 3. *move*: move forward toward the ball
            break;
        case GRAB:
            // 4. *grab*: pick up the ball
            break;
        case GOAL:
            // 5. *goal*: orient toward the opposing goal
            break;
        case RUN:
            // 6. *run*:  move forward toward the goal
            break;
        case DROP:
            // 7. *drop*: leave the ball in end zone
    }
```

Remember:

-   The `for` statement will repeatedly call the code between the
    following `{ ... }` braces.
-   How many times do we loop? The `d` variable will be our counter.
-   The `d += 10` code changes the value of `d` ten more ... we are
    counting by tens: `0`, `10`, `20`, ...
-   We loop as long as `d` is less than `360`, then we stop.

Did our robot loop all the way around and get to `360`? Then we must
not have found anything, and we go back to the `HUNT` state.

Otherwise, we change to the `MOVE` state.

## Use Functions to Abstract Complexity

If we keep that up, the contents of our `go` function will get too
long.

Long functions are hard to read... and test.

Let&rsquo;s pull all the code out into functions.

Now our `go` function looks like:

```java
    switch (state) {
        case HUNT:
            hunt_state();
            break;
        case SCAN:
            scan_state();
            break;
        case MOVE:
            move_state();
            break;
        case GRAB:
            grab_state();
            break;
        case GOAL:
            goal_state();
            break;
        case RUN:
            run_state();
            break;
        case DROP:
            drop_state();
    }
```

Oh so readable.

And we can now write a test for each little function.

## Functions Hide and Name Complexity

Our code can now be placed into testable functions:

```java
    void hunt_state() {
        turn(Math.random() * 360 - 180);
        move(20);
        state = State.SCAN;
    }
    
    void scan_state() {
        for (int d = 0; d < 360; d += 10) {
            turn(10);
            if (eye_sensor.noticeBall()) {
                state = State.MOVE;
                return;
            }
        }
        state = State.HUNT;
    }
```

A side benefit to using a function is the `return` statement.
As soon as we find a ball, set our `state` variable, and use the
`return` to exit the entire function.

**Note:** A function defined to return nothing (that is why it starts
with `void`) can still use the `return` statement to just leave and not
return any value to the caller.

Remember, the smaller the function, the easier to write a test.

Each function should do one thing ... and only one.

Ours do two things... the state&rsquo;s action, and setting the next state.
While bad in principle. It can be bad if our state machine gets
more complicated.

Did we think of all state changes? What about when things go wrong?

## Did we think of all conditions?

How should we handle errors?

Nothing is more sad than to see a robot attempt to grab a ball, but
miss, and believe that it has a ball and runs to the end zone empty-handed.

![img](http://howardabrams.com/pigmice/04-state-machines/fsm-4.png)

Error conditions add more state, and therefore, more complexity.

Complexity can get particularly nasty when we interweave:

-   Code for the actions in a state
-   Code for transitioning between states

Gotta keep &rsquo;em separated.

## States and Events

Let&rsquo;s create an `enum` for each of the transition labels in our
diagram.

```java
    public enum State {
        HUNT, SCAN, MOVE, GRAB, GOAL, RUN, DROP
    }
    
    State state = HUNT;
    
    public enum Event {
        NONE,             // No event current triggered
        COMPLETED,        // Action for "state" completed
        LOCATED_BALL,
        BALL_DISAPPEARED,
        BALL_AHEAD,
        BALL_IN_RANGE,
        NO_BALL_SEEN,
        MISSED_BALL,
        DROPPED_BALL,
        BALL_IN_RANGE,
        HOLDING_BALL,
        LOCATED_GOAL,
        REACHED_GOAL
    }
    
    Event current = NONE;
```

Now we have a list of events.

## What of This?

Instead of functions specifying the next state (by setting the
`state` variable), they can specify the results as an `Event`.

For instance, the *results* of the `SCAN` state is either
a *LOCATED BALL* or *NO BALL SEEN*:

```java
    event scan_state() {
        for(int d = 0; d < 360; d += 10) {
            turn(10);
            if (isballinfront()) {
                current = event.LOCATED_BALL;
                return;
            }
        }
        current = event.NO_BALL_SEEN;
    }
```

Now we can handle all &ldquo;state stuff&rdquo; in one place:

```java
    switch (state) {
        case HUNT:
            // ...
    
        case SCAN:
            scan_state();
    
            switch (current) {
                case NO_BALL_SEEN:
                    state = state.HUNT;
                    break;
                case LOCATED_BALL:
                    state = state.MOVE;
                    break;
                default:
                    state = state.ERROR;
            }
            break;
         // ...
```

## What if State *returned* the Event?

Let&rsquo;s simplify the code a bit.

If instead of setting the global variable containing the latest
event, let&rsquo;s just return the event:

```java
    void scan_state() {
        for(int d = 0; d < 360; d += 10) {
            turn(10);
            if (isBallinFront()) {
                return event.LOCATED_BALL;
            }
        }
        return event.NO_BALL_SEEN;
    }
```

Our code is simpler (but still able to handle error conditions):

```java
    switch (state) {
        case HUNT:
            // ...
    
        case SCAN:
            switch( scan_state() ) {
                case NO_BALL_SEEN:
                    state = state.HUNT;
                    break;
                case LOCATED_BALL:
                    state = state.MOVE;
                    break;
                default:
                    state = state.ERROR;
            }
            break;
         // ...
```

## Not Done Yet...

This code so far isn&rsquo;t *too bad*.

But no, I don&rsquo;t like having a `switch` *nested inside* another `switch`.

How would you refactor that code?

How would you handle *interrupting events*? For instance, the `run`
state should *not* continue to run to the end-zone if it dropped the
ball, but should stop and return to the `scan` state.

Normally, we would have a sensor regularly monitoring our ball, and
if the ball fell out, that sensor could send an event that would
*interrupt* the state.

I&rsquo;m not going to tell you the answer... just yet.

Instead, let&rsquo;s finish the code...

# BunnyBot Challenge!

Since what I&rsquo;ve written so far doesn&rsquo;t work as advertised, I think
it would be grand if each of you helped finish the code.

In the process, we&rsquo;ll also accomplish:

-   Practicing our Java chops
-   Learning to code together before we start coding a bot this October

The code is at:
 <https://github.com/pigmice2733/bunnybot-machines/>

**Your challenge:**

-   Finish the code for the remaining states
-   Document each function
-   Unit test every function
-   Get the game to actually play correctly in the `Field` class

## Download the code into Eclipse

To get the project in Eclipse, first *right click* in the **Package
Explorer**, and select the **Import** menu:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-1.png)

Next, select **Projects from Git** that is located under the **Git**
submenu:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-2.png)

You will then **Clone from URI**:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-3.png)

Type the following into the **URI** setting: `https://github.com/pigmice2733/bunnybot-machines`

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-4.png)

The rest of the dialogs should be fine to accept the defaults.

End result is a `machines` project.

## Project Defects

A feature of Github is the ability to track issues. The programming
team could use this feature to help organize themselves. Let&rsquo;s try
it to see if we like it.

I&rsquo;ve written about [17 issues and bugs](https://github.com/pigmice2733/bunnybot-machines/issues).

Let&rsquo;s suppose you wanted to fix [Issue #1](https://github.com/Pigmice2733/bunnybot-machines/issues/1).

Click the gear icon in the **Assignees** section (on the right side),
and type your name.

You can even make a comment.

Change the code and close this issue when you are done.

But wait, how do you give the rest of the team your new code?

## Changing Files

Once you change code, you need to share them in a *commit* that you
*push* back to Github.

I will go into this in detail next time, but here is enough to get
you started:

First, *right click* on your changed files (called *dirty*) and select
**Commit** under the **Team** submenu:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-5.png)

Next, all files you wish to share with the rest of the team need to
be moved down to the **Staged** window. Type in a description of the
change, and finally click the **Commit and Push** button:

![img](http://howardabrams.com/pigmice/04-state-machines/eclipse-git-6.png)

That&rsquo;s it.

Now, each team mate who sees that you&rsquo;ve closed a bug, can
right-click on the project in Eclipse, and select the **Pull** sub-menu
item (under the **Team** menu), to get your changes.

Like I said, I will go into this in great detail next time.

# Summary

Does this sound like a fun project while we work on getting enough
robots for everyone?

Would you like office hours to help with running and changing this
code&rsquo;s project?

What have we learned this evening?

-   Enums are a good way of getting rid of magic values and fragile strings.
-   Comments are critical ... comments are code.
-   Comments before a function make it easier to navigate the code base
-   Code is not just correct ... it must be readable to be robust
-   How to use switch...case statements
-   We learned more about Java ... like return statements
-   How to *refactor* code ... and use Eclipse to help.