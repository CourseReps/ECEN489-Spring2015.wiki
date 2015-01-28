# Java

Java is a general-purpose computer programming language that is concurrent, class-based, object-oriented, and specifically designed to have as few implementation dependencies as possible. It was designed to write once, run anywhere which mean the code can be compiled just once, and can run on any platform after that without compiling. It is one of the most popular language in use as of 2015 with a reported 9 million developers.

# History

Java language project was started in june of 1991, the creator like to consume Java coffee so it was name Java. The syntax was very similar to that of C/C++. Sun Microsystems released Java 1.0 in 1995 and it quickly grow in popularity because of the ability to run Java applets within web pages. In 2006, much of Java was released as free and open-sourced software under the terms of GNU General Public License.

## Principles

There were five primary goals in the creation of the Java language:

It must be "simple, object-oriented and familiar"
It must be "robust and secure"
It must be "architecture-neutral and portable"
It must execute with "high performance"
It must be "interpreted, threaded, and dynamic"

# Practices

The portability of Java which allow java to run on any combination of hardware and operating system was achieved by compiling Java language code into an intermediate representation called Java bytecode instead of directly to architecture-specific machine code. java bytecode instructions are similar to machine code but they are executed by virtual machine. Java runtime Environment are commonly used on most end users. Java uses automatic garbage collector to manage memory. So garbage collector freed the unreachable memory once there is no references to an object remain. However Java is slower and require more memory than C++. 

# How to use Java

All code is written inside classes. A class is blueprint for creating objects. Every data item is an object. Source files must be named after the public class they contain appending the suffix .java. Once compiled with a Java compiler, a .class file with same name would be created. In a .java file there can be only one public class, but it can contain multiple classes with other than public access and any number of public inner classes.

## Keyword

Public = can be used by classes outside the class hierarchy.

Static = static method, which one can call it without first creating an object of the class in which the method is declared.

Void = does not return any value to the caller.

Import = which is used at the beginning to specify classes or packages to be referred to later without including their package names.
import java.util.*;
which import every class under util
import java.util.Scanner;
which import the Scanner class





