Hi there. Interested in joining the robotics team as a programmer?
Great! The skills you learn here will carry you to learning other
computer languages and building other projects, like smart phone and
web applications.

Our team chooses to program our robots with Java, and if you you&rsquo;ve
learned how to program with other languages, perhaps I should explain
a little bit about how Java is different than other languages, and a
bit about us.

# What we do

As part of the FIRST Robotics Competition (FRC), we design and
build robotics to compete against other high schools in obstacle
course and unique games.

![](http://howardabrams.com/pigmice/01-introduction/01-robots-on-field.jpeg)

During the first few seconds of every game, our robot executes in
*autonomous mode* where the robot can try to score without human
interaction. This is where our programming team can shine.

![](http://howardabrams.com/pigmice/01-introduction/01-robots-running.jpeg)

# Why we Teach Java

In the 1990s, Java was originally designed for interactive
television systems (like an AppleTV), however, it has expanded its
domain through the Internet. While it may not be as simple to learn
as languages like Python, it is good at programming embedded
systems, like the computers that run our robots.

The rest of this article may help to answer some questions about
Java.

# What is Object Oriented?

Once upon a time, we wrote all the code ourselves.  But now, we
write larger programs that use *libraries* and *modules* and *frameworks*
and *systems* and...

With so much code, we keep need a way to keep it all straight.

Let's have a *thought experiment* and pretend we need to draw four
robots...

![Initial Field](http://howardabrams.com/pigmice/01-introduction/01-robot-field-1.svg)

What things do we need to know about each one? Let&rsquo;s assume our
field requires a coordinate system, then we would need to know the
robot&rsquo;s position with an `x` and `y` value.

Notice that each robot could be turn in different directions. We
should remember that as some angle. Each robot has a different
color, so let&rsquo;s store that too.

Each robot is unique, so we should also store some *name*.

There are many ways to represent the data for the computer, but in
Java, we would define a `Robot` that has all these values, like:

```java
Robot {            // Warning, not correct Java
         name;         // This is just an illustration
         color;
         x;
         y;
         direction;
}
```

In case you aren&rsquo;t familiar with Java, the semicolons separate
stuff, and the curly brackets group the *fields* as a single *thing*
(in this case, it applies them to the `Robot` definition.

But Java doesn&rsquo;t like things like `name` or `x`, unless it knows what
*type* it is, so let&rsquo;s expand that a bit:

```java
Robot {             // Warning, still not correct Java
        String name;
        int color;
        int x;
        int y;
        int direction;
}
```

We place a field&rsquo;s type in front of its label.  A `String` is a
defintion for `name` that means it will be just a bunch of letters
and other symbols strung together.

The other values are `int` which stands for *integer* or a whole
number. This still isn&rsquo;t quite right, since we need to also tell
Java what `Robot` is supposed to be.

It is a *definition* for what all robot&rsquo;s should be. In Java, this is
called a `Class`, so here we go:

```java
class Robot {       // Ah, this is good Java
        String name;
        int color;
        int x;
        int y;
        int direction;
}
```

I wanted to introduce the parts that are important to you and I,
like `color` and `direction` from what is important to Java, like `int`
and `Class`. Forgive me if this came across as lying.

Now that we have *defined* what all Robots should be,
let&rsquo;s represent a *specific* robot using the `new` keyword:

```java
redOne = new Robot();
```

We created a variable called `redOne` and said that it should be a
`Robot`. However, Java won&rsquo;t like this, because it doesn&rsquo;t know what
`redOne` should be at first. So here is the correct syntax:

```java
Robot redOne = new Robot();
```

You might be complaining about Java&rsquo;s *verbosity*, and you would have
a good point. Java programmers need to be very specific, and the
Java language doesn&rsquo;t make any assumptions.

**That is lesson one.**

But making `redOne` doesn&rsquo;t actually tell us much unless we fill in
the details by setting those fields:

```java
Robot redOne = new Robot();
    
redOne.name = "My Little Red Robot";
redOne.x = 10;
redOne.y = 121;
redOne.direction = 337;  // Degrees 0° points to right
```

I could do each of the three others in the above picture in a
similar way.

# A Move Function

Let&rsquo;s create a function to move a robot. In many languages, you
might do something like:

```java
    move (Robot someRobot, int amount) {   // Warning! Not real Java...again
        someRobot.x = Math.cos(someRobot.direction) * amount;
        someRobot.y = Math.sin(someRobot.direction) * amount;
    }
```

Ah, don&rsquo;t worry about the math. I&rsquo;m using a little trigonometry to
shift a robot from a specific *x*, *y* coordinate to another based on a
particular angular direction and some amount.

But in Java, we assume that the robot should *move itself*. In other
words, we place the function next to the fields *inside* the Robot&rsquo;s definition:

```java
    class Robot {
        String name;
        int x;
        int y;
        int direction;
    
        void move (int amount) {
            x = Math.cos(direction) * amount;
            y = Math.sin(direction) * amount;
        }
    }
```

A function *inside a definition* is called a **method**, and it is
special in that it knows that `x` refers to the field `x` in the
current instance of the robot.

**Note:** Just ignore the `void` statement. It actually means *nothing*, but
is required. You&rsquo;ll learn the details later&#x2026;I&rsquo;m just trying to
paint a programming picture right now.

This ability to group variables and functions *inside* a definition
gives us a first step to organize our code. Here `move` is
*associated* with our robot, and we call it like:

```java
    redOne.move(39);
```

The `move` is specific to our robot, but we could have a `move`
function that we associate with a dancer, but that would be a
completely different function. However, we'd probably call it
`boogie`.

This sort of organization and grouping is the second lesson you
should know.

# Making Specialized Robots

What if our robots were so unique, that a `color` and `name` wasn&rsquo;t
sufficient to draw this:

![Updated Field of Robots](http://howardabrams.com/pigmice/01-introduction/01-robot-field-2.svg)

Perhaps we could make four different classes:

-   `FourWheeledRobot`
-   `SixWheeledRobot`
-   `TankTreadRobot`
-   `RoundedRobot`

That could work, but much of the code, like the `move` function would
be the same! We don&rsquo;t want to repeat ourselves.

What is unique is the *drawing* part, so what if each *robot could draw
itself*?

Let's change our `Robot` definition:

```java
    Robot {
        String name;
        int color;
        int x;
        int y;
        int direction;
    
        void move(int amount) {
            x = Math.cos(direction) * amount;
            y = Math.sin(direction) * amount;
        }
    
        void draw();   // Notice it doesn't DO anything
    }
```

Unlike our `move` method, the `draw` function have any code.

Why? Well, each specific robot would have code unique for drawing
itself and its four or six wheels, but they could all *share* the
same fields and the `move` function.

We then create our unique definitions:

```java
    class FourWheeledRobot extends Robot {
      void draw() {
         // We place the code to draw a robot with four wheels in here!
      }
    }
```

And:

```java
    TankTreadRobot extends Robot {
      void draw() {
         // We place the code to draw a robot with four wheels in here!
      }
    }
```

A *robot definition* is called a `Class`.

A `Class` that `extends` another `Class` is a *subclass*
   (or *child* of a *parent* class)

# What&rsquo;s up with Java?

Most *features* of a computer language has a trade-off with other
features, so let me explain some aspects of Java that new
programmers generally don&rsquo;t like, and hopefully, they then won&rsquo;t
annoy you as much.

## What&rsquo;s up with the semi-colons?

All spaces are *optional*, so these lines are the same:

    x = 1 + foo
    x=1+foo

The above is actually Python, which ignores *most* spaces&#x2026;except at
the beginning of a line. Java wanted spaces to be optional too, but
the designers also wanted to be able to have multiple statements on
a single line.

Look at this code. Are we trying to assign a variable and call a function?

    x = 1 + foo   bar()

Or assign a variable the results of the function?

    x = 1 + foobar()

Java makes it clear by *terminating* all statements with a semi-colon:

```java
    x = 1 + foo;    bar();
```

Typically, we do not place multiple statements on a line, but this
is the reason why Java has so many semi-colons.

## What&rsquo;s up with Comments?

Java evolved from a language where comments started
with `/*` and ended with `*/ ` like:

    /* This is a comment */

This meant that they could easily go on multiple lines:

    /*
          We can have a comment with lots of information.
        Even on multiple lines.
                   Like this. */

No one likes to *hunt* for the first and last parts (especially since
editors at that time didn&rsquo;t use multiple colors), so we lined up
the asterisks:

    /*
     *     We can have a comment with lots of information.
     *   Even on multiple lines.
     *              Like this.
     */

Other languages need a single character, and comments go to the end
of the line:

    // Each comment begins with two slashes
    // No ending character needed.

Java decided they liked both, so you can use either style.

Java allows you to *document* classes, functions and variables with
an initial comment. Editors, like Eclipse, can then render those
comments as instructions on how to call a function.

Those comments start with two asterisks: `/**`

And they must be before the class, function or variable they
describe. **Note:** We document all our of functions as it makes
debugging much easier.

```java
    /**
     * Calculates and returns the nth factorial, where 1! = 1, 2! = 2*1, 3! = 3*2*1, etc.
     * <b>Note:</b> large values of <code>n</code> may be too large to process.
     * @param n any number greater than 0
     * @return the value of n multiplied by all numbers less than n
     */
    long fact(int n) {
        if (n < 1)
            return 0;
        else if (n == 1)
            return 1;
        else
            return n * fib(n - 1);
    }
```

## What&rsquo;s up with all the Text?

Suppose Jenny wrote this function to times a number by itself:

```java
    int square(int n) {
        return n * n;
    }
```

And Emma wrote this function to draw a square of a particular size
where the mouse is located:

```java
    int square(int size) {
        graphicsPage.drawRectangle(mouse.x, mouse.y, size, size);
    }
```

And you wrote this code:

```java
    square(5);
```

How does Java know what to do?

Every thing in Java has a *long name* and a *short name*.
Java uses `import` to give a *short name* to something by its *long name*.
For instance&#x2026;

```java
    package org.usfirst.frc.team2733.robot;
    
    import edu.wpi.first.wpilibj.IterativeRobot;
    import edu.wpi.first.wpilibj.Timer;
    
    class Robot extends IterativeRobot {
      ...
```

Here, we make a `Robot` that uses something called `IterativeRobot`

That's its short name.

We could have written:

```java
    class Robot extends edu.wpi.first.wpilibj.IterativeRobot {
```

But that is too long and Java is wordy enough.

# How to Learn Java&#x2026;

You can learn Java any way you can. You can pick up a number of
books about Java, but we recommend you follow the interactive
lessons at [codecademy.com/learn/learn-java](https://www.codecademy.com/learn/learn-java).

![CodeCademy Logo](http://howardabrams.com/pigmice/01-introduction/01-codecademy-logo.png)

Just click the *Sign up* button (1) to create an account to save your progress and work your way
through the lessons. When you return, you simply click the *Login* button to return to your work (2). You can learn many technical skills, but the lesson to start is the *Learn Java* (3).

![Codecademy Login Screen](http://howardabrams.com/pigmice/01-introduction/01-codecademy-screen.png)

If you get stuck, seek out the other members on the team, or simply
Google for the question&#x2026; yes, we use search engines all the time.

# Getting Started on Programming

I have some ideas how to make you a better programmer... let me explain my point by use of an analogy. Do you want to learn to ride a unicycle? What if I gave you a list of unicycle facts, like:

* A unicycle is a vehicle that connects with the ground with a single wheel
* The most common variation has a frame with a saddle
* Feet connect to pedal-driven direct drive
* Wheel designed so the axle is a fixed part of the hub
* Frame sits on top of the axle bearings, while the cranks attach to the ends of the axle
* Patents for unicycles published in 1869 by Frederick Myers and in 1881 by Battista Scuri.
* Lacking mechanical brakes, stopping requires controlling the wheel through the direct drive.

There! You now know how to ride a unicycle. Right? Yeah, not Really... I can talk facts all night...but all the facts in the world won't get you riding a unicycle.

Same with programming. You must *do it* to *learn it*.

While the CodeCademy site is nice to learn, you really won&rsquo;t be able
to learn to program in Java, without *programming in Java*. We
recommend [[installing Eclipse][Installing Eclipse]] and [[getting a bit proficient with it][[Using Eclipse]] on your home computer or laptop and trying out some of the things you learned.

So, once you have learned the basics, you'll need to practice writing code. Perhaps you might find the following useful:
* [CodingBat projects](http://codingbat.com/java) has simple problems and an online environment
* [Project Euler](https://projecteuler.net/) are math-oriented problems without any structure
* [CodinGame](http://codingame.com) are interactive, graphical-like problems with an online environment
* [[exercism.io|Using Exercism.io]] has medium-difficulty problems but has an environment that solicits feedback on style and approach.

# Summary

What have we learned so far?

-   We will learn and program our robots in Java
-   Learning the *syntax* of a programming language is easy.
-   Learning to format your code to be readable can be hard.
-   Programming languages, like Java, make trade-offs.
-   Java organizes code in *classes* that hold both data (values) and code
-   To write your own code, we will use Eclipse