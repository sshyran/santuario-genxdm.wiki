#summary Describes differences from the official Santuario project.

= Differences To Note =

Although the following differences may be obvious the moment you start looking at the code, it is worth calling them out so that you don't have the pain of rediscovering them.

One critical item to note that _hasn't_ changed.  The original test code and sample code remains as unmodified as possible.  Warnings remain.  Use of old APIs remain.

== Build Changes == 

The Ant-based build has been changed slightly.  For obvious reasons, it had to change to reference the GenXDM libraries.  To that end, we did the simplest change possible, and assume that you've used Maven to build GenXDM on the local machine, and that the Ant scripts can fetch GenXDM from the local Maven build destination.

== Package Renaming ==

The `src` packages named `org.jcp...` have been renamed to `org.apache.jcp...`.

It appears that JDK 1.6 includes the `org.jcp.xml.dsig` packages directly from the Apache versions.  When then trying to use these same classes with a locally built version of the Santuario project, changes to those classes won't get picked up unless Santuario and its dependencies appear in an "endorsed" lib folder.

Since the introduction of GenXDM brings along more dependencies, it seems inappropriate to add yet more JAR files to the list of "endorsed" libraries.  Instead, we solved this conundrum in this port of Santuario by instead renaming the packages that start with `org.jcp.`

== JDK 1.6 Or Later Required ==

Well, perhaps it is obvious, since GenXDM requires 1.6.

In making changes, we did not hesitate to take advantage of newer Java features, such as new `for` loops.

Where possible existing code that did not use Java Generics has been updated to do so, so as to eliminate compiler warnings, and expose whatever bugs might have been lurking behind the use of untyped collections.

== New Test Classes ==

With the introduction of GenXDM based APIs, we had to make sure these APIs were being tested properly, and that the underlying code didn't hide any DOM dependencies.

To that end, we've created new test cases that rewrite existing ones.