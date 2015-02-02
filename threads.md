Multithreading is a very important (and complicated) programming concept.  This wiki page will try to break down how threading works in Java.

***

# Runnable Objects and Threads

Let's start by looking at how you can create and run a thread in the first place.

A class that can run in a thread must implement the _Runnable_ interface and contain a _void run()_ override function.  Here's an example class:

`class ExampleObject() implements Runnable {`

`...`

`@override`

`void public run() {`

`...`

You create and declare this object like usual, then create a Thread object to wrap around it.  Note that Thread is a separate object and must be handled separately from foo:

`ExampleObject foo = new ExampleObject();`

`Thread fooThread = new Thread(foo);`

`fooThread.start();`

Note that there are **TWO** ways to execute the run() class in a Runnable object.  You can call `fooThread.start()` or `fooThread.run()`.  Even though you created a thread object, **ONLY** `fooThread.start()` will run the code in a separate line of execution.  `fooThread.run()` will execute the code in the same line like a regular method call.


Bottom line, you want to use `fooThread.start()`.

***

# Objects and References

Now that we know how to create and start a thread, let's take a step back and look at how objects relate to each other.  Here's a simple object declaration in Java:

`ExampleObject foo = new ExampleObject();`

This creates an Object called foo of type ExampleObject.  The class that runs this line of code (let's call it ParentClass) knows what foo is and can run foo's public methods:

`foo.doSomething();`

![One way class connection](http://www.redcylindersoftware.com/489/oneway.jpg)

Note that foo can't interact with ParentClass.  If ParentClass creates a hundred foos, it would have to look at each one in turn to check for execution status, variable values, or whatever the code is written to do.  In a multithreaded program, this is inefficient.  A better option is to pass a reference to ParentClass on to foo, like so:

`ExampleObject foo = new ExampleObject(this);` <-- this is a reference to ParentClass

To support this, ExampleObject's construction would need to be modified slightly:

***

`class ExampleObject() {`

   `ParentClass parent;` <-- Field where we store the reference to ParnetClass

   `ExampleObject(ParentClass parent) {`

      this.parent = parent; <-- In the constructor, set the value of parent so foo can talk to it
`...`

![Two way class connection](http://www.redcylindersoftware.com/489/twoway.JPG)

Now, if foo needs something from ParentClass, it can go to the ParentClass methods directly.  This is more efficient in a multithreaded program.
