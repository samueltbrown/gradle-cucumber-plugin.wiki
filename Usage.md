A task named `cucumber` is provided by this plugin. It can be configured as
follows:

Property         | Type                | Description
---              | ---                 | ---
`formats`        | list of strings     | output formats
`glueDirs`       | list of strings     | paths used to locate step definitions and hooks
`featureDirs`    | list of strings     | paths used to locate feature files
`sourceSets`     | list of source sets | adds directories to `glueDirs` and `featureDirs`, from specified source sets
`tags`           | list of strings     | specifies tags to run, thereby filtering the test scenarios to run
`monochrome`     | boolean             | prevents colour codes from being output (not all formats output in colour)
`strict`         | boolean             | if true, causes the build to fail if any scenario that is run has undefined or pending steps
`dryRun`         | boolean             | if true, steps definitions are not executed
`ignoreFailures` | boolean             | if true, scenario failures will not cause the build to fail

Additionally, a `jvmOptions` DSL block can be used to configure a 
JavaForkOptions object, which is then used to configure the spawned JVM process
that executes Cucumber-JVM. 

Note that the JavaForkOptions object used by `jvmOptions` does not return any
JVM argument providers. Additionally, attempts to change any of the following
properties are ignored:

  * `workingDir`
  * `executable`
  * `allJvmArgs`
  * `jvmArgs`

# Formats

The available formats depend on the version of Cucumber-JVM specified as a
dependency. From Cucumber-JVM 1.2+, the option to specify formats changed from
`--format` to `--plugin`. Code to determine the version of Cucumber-JVM in use
is as follows:

```groovy
  majorVersion >= 1 && minorVersion >= 2
```

Unfortunately, this code is defective: Cucumber-JVM versions such as 2.0 do not
match. It is likely that a Cucumber-JVM dependency with a minor version of 0 or 
1 will fail, or at least give a warning about use of deprecated features. This 
will be fixed in a future release.

# Glue Directories

Glue directories provide code for:

  * Step definitions
  * Hooks
  * Plugins
  
The default glue directory is `src/cucumber/java`. However, if `src/cucumber`
is not present, the default becomes `src/test/java`. 

Glue code can also be loaded from the classpath. In such instances, instead of
specifying a directory path, a package name is used with a `classpath:` prefix.
For example:

```groovy
  cucumber 
  {
      glueDirs = ['classpath:my.glue.package']
  }
``` 

Subdirectories/subpackages of what is specified is also searched for glue code.

# Feature Directories

Feature directories provide feature files written in the Gherkin language. The
following specifications are accepted:

  * Path of directory in filesystem, relative to the project directory: for 
    example, `features` or `src/test/resources/features`
  * Path of directory in classpath: for example, `classpath:features/important`
  * Path of single feature file: for example, `features/my.feature`
  * Spec for one or more scenarios in a feature file: for example, 
    `features/my.feature:3:9` specifies two scenarios (starting at lines 3 and 
    9, respectively) within the my.feature file
  * Path to a file listing feature specifications on each line: usually this 
    file will be the output of the rerun formatter, such as `@build/rerun.txt`
    
Note that support for the above will vary, depending on the version of 
Cucumber-JVM that you are using. If no feature directory is specified, a 
default of `src/cucumber/resources` is used; if `src/cucumber` is not present,
`src/test/resources` will be used instead.

# Source Sets

Source sets can be specified, to configure glue and features based on source
set directories. If `src/cucumber` exists and no source sets are specified, the 
cucumber source set is implicitly used.

If a source set is specified (including the implicit use of the cucumber source
set, as described above) then its output resource directory and classes 
directory are added as glue directories. 

In Gradle versions before 5.0, there was a single output classes directory. All
compiled classes (regardless of implementation language) were put into that 
directory. This is what version 0.9 of the plugin expects. In Gradle 5.0+, 
there is a classes output directory for each implementation language (Java, 
Groovy, etc) and therefore the plugin fails. This means that the plugin will
not work for Gradle 5.0+. This issue will be addressed in a future release. 
    