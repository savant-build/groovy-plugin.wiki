The Groovy plugin allows you to build Groovy projects. This plugin includes methods for compiling, jarring, and cleaning a Groovy project.

**LATEST VERSION: 0.1.2**


# Loading the Plugin

Here is how you load this plugin:

```groovy
groovy = loadPlugin(id: "org.savantbuild.plugin:groovy:0.1.2")
```


# Layout

The default layout for a Groovy project's is:

```
project
   |- src/main
   |       |- groovy      <- Your main Groovy source files go here
   |       |- resources   <- Your main resources (files that are needed at runtime and will be placed into the JAR)
   |
   |- src/test
   |       |- groovy      <- Your test Groovy source files go here
   |       |- resources   <- Your test resources (files that are needed at test-time and will be placed into the test JAR)
   |
   |- build
   |    |- classes
   |    |     |- main     <- The main Groovy source files are compiled into this directory and the main resources are copied into this directory
   |    |     |- test     <- The test Groovy source files are compiled into this directory and the test resources are copied into this directory
   |    |
   |    |- jars           <- The JAR files that contain your compiled Groovy files are created here
```

You can change the layout via the **GroovyLayout** class. The GroovyPlugin class has a member field named **layout** that is the main instance of this class. Here's an example:

```
groovy.layout.mainSourceDirectory = Paths.get("source/main/groovy")
groovy.layout.testSourceDirectory = Paths.get("source/test/groovy")
```

This changes the location of the source files from **src/main/groovy** and **src/test/groovy** to **source/main/groovy** and **source/test/groovy**.


# Settings

The Groovy plugin requires a couple of configuration settings including the Groovy compiler version and the Java version to compile with. The settings for the plugin are configured via the **GroovySettings** class. The **GroovyPlugin** class has a field named **settings** that is the main instance of this class. Here is an example of configuring the plugin:

```groovy
groovy.settings.groovyVersion = "2.2"
groovy.settings.javaVersion = "1.7"
```

These two properties specify the versions to use, but you must also configure the location of these GDK and JDK on your computer. These locations are configure in two configuration files in your home directory. These files are:

* ~/.savant/plugins/org.savantbuild.plugin.java.properties
* ~/.savant/plugins/org.savantbuild.plugin.groovy.properties

The first file is used to define the location of the JDKs on your computer. Here's an example of the **~/.savant/plugins/org.savantbuild.plugin.java.properties** file for a Mac:

```
1.6=/Library/Java/JavaVirtualMachines/1.6.0_65-b14-462.jdk/Contents/Home
1.7=/Library/Java/JavaVirtualMachines/jdk1.7.0_10.jdk/Contents/Home
1.8=/Library/Java/JavaVirtualMachines/jdk1.8.0.jdk/Contents/Home
```

Here's an example of the **~/.savant/plugins/org.savantbuild.plugin.groovy.properties** file for a Mac:

```
2.1=/Library/Groovy/Versions/2.1/Home
2.2=/Library/Groovy/Versions/2.2/Home
```

This class has additional fields that allow you to configure the command-line arguments passed to the groovyc compiler, whether or not to use invokedynamic support, and the dependencies to include during compilation. You can refer to the JavaDoc for that class for more information.


# Compiling

The **compile** method on the Groovy plugin allows you to compile the Groovy source files. This compiles both the main and test source files in the project and it also copies the main and test resource files to the build directory. Here's an example of calling this method:

```groovy
groovy.compile()
```

You an also compile the main or test source files separately using the *compileMain** and **compileTest** methods like this:

```groovy
groovy.compileMain()
groovy.compileTest()
```


# Jarring

The **jar** method on the Groovy plugin allows you to build the project Jar files. This produces two Jar files, the main Jar and the test Jar. The main Jar contains all of the files from the **build/classes/main** directory and the test Jar file contains all of the files from the **build/classes/test** directory. Here is an example of using this method.

```groovy
groovy.jar()
```


# Cleaning

The **clean** method on the Groovy plugin simply deletes the **build** directory. Here's an example of using this method:

```groovy
groovy.clean()
```


# Advanced Usage

The Groovy plugin also defines a few more advanced methods for compiling Groovy files in any directory to any directory or copying resources from any directory, to any directory. Refer to the JavaDoc of the plugin for more information.