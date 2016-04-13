#summary Everything you need to know to get started using this port.
#labels Featured

= What We've Got =

At the moment, we do not have binary drops of this project, you can only get the source code.

If you're familiar with the official [http://santuario.apache.org/ santuario] project, please be aware of the [DifferencesFromSantuario differences] that go beyond the obvious code changes.

= Building the Code =

The official XML Security library builds using Ant.  However, because we're adding a dependency on the GenXDM project, you also need those dependencies.  For the time being, to get these dependencies, you first need to build GenXDM.

The tools:
  * Maven2
  * Ant 1.7 or later

The steps:
  * Check out the GenXDM source.
  * Build GenXDM with Maven (`mvn install`)
  * Check out the source for santuario-genxdm
  * Build with Ant (`ant build.bindist`)

To see the targets available in ant, you can do `ant -p` at the command line.

= Working on the Code =

Developers are working on this code using Eclipse 3.6.

The Eclipse project currently in source control assumes:
  * You have the [http://m2eclipse.sonatype.org/ Maven2Eclipse] (install from [http://m2eclipse.sonatype.org/sites/m2e here])
  * You have the all the GenXDM projects open in your Eclipse workspace (import as "Existing Maven Projects" once !Maven2Eclipse is installed)

= Some Caveats/Gotchas =

  * GenXDM has a [http://code.google.com/p/genxdm/issues/detail?id=1 bug] with the "Cx" bridge wherein if the Woodstox parser appears in the classpath, DTD "ID" attributes will be missed, and any test that relies on the XPath id() method working will fail.
  * In Eclipse run the tests with {{{ -Djavax.xml.stream.XMLInputFactory=com.sun.xml.internal.stream.XMLInputFactoryImpl}}} to force the use JRE's implementation.  Otherwise Eclipse uses the Woodstox parser made available by the Maven plugin.
  * If you are inspired to write and test your own XML tree, look at [http://code.google.com/a/apache-extras.org/p/santuario-genxdm/issues/detail?id=12 issue 12]