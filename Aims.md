#summary Document the aims of the project
#labels Phase-Design,Phase-Requirements

= Introduction =

The santuario-genxdm project aims to prove the concept of the [http://code.google.com/p/genxdm/ GenXDM] project.  Specifically, we wanted to validate that our APIs can be used in contexts we did not originally anticipate.

= Our Aims =

 * Preserve run-time compatibility with existing code
 * All existing test cases continue to run (essentially) unmodified
 * Change all existing DOM-based methods to be one (or two) line wrappers around GenXDM based methods.
 * Add new test cases that clone existing ones, but with with the new GenXDM based APIs, and run those test cases with non-DOM trees.
 * Eliminate compiler warnings where possible.

== Detail: Preserve Run-Time Compatibility ==

Specifically, we're not looking to preserve full API compatibility, because Java forces developers to make classes "public", where that isn't synonymous with the intent to "publish".

Since all the test cases continue to run unmodified, all the APIs that the test cases use have been preserved.  In some cases, the original library includes public APIs not used by the test cases, and where we converted the API to use GenXDM constructs, we didn't preserve the original DOM-based API.

== Detail: All Tests Continue To Run ==

Initially, we hoped to have all test cases run completely unmodified.  In practice, that turned out not to be possible.  The biggest problem came from classes in the `org.jcp.*` packages, which conflict with JDK 1.6.  To get around that, we renamed all those subpackages to `org.apache.jcp.*`.

In other cases, we've made minor changes that are a consequence of compile time failures that don't reflect run-time incompatibilities.

== Detail: Change Existing DOM APIs ==

In most cases, we've succeeded in turning all DOM-based entry points into single line wrappers around new GenXDM based methods.  In a few cases, we had to use two lines.

== Detail: Add New Test Cases ==

Perhaps one of the most important aims - take all of the existing test cases that explicitly make reference to DOM constructs - and create clones of those tests that use the new GenXDM based APIs.  Having completed this, we've validated that it is possible to sign/encrypt/canonicalize XML tree data structures other than DOM.

== Detail: Eliminate Compiler Warnings ==

With the introduction of generics, we found it essential to eliminate compiler warnings, so that any obvious mistakes would jump out at us.
