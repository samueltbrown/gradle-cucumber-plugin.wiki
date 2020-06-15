The following components are used:

  * JVM
  * Gradle
  * Cucumber-JVM
  
Version 0.9 of the gradle-cucumber plugin requires Cucumber-JVM 1.1.6 or later.
The JVM requirements for Cucumber-JVM are currently unknown, but will be 
identified during the testing process for the next release of the plugin. If
the plugin is incompatible with a version of Cucumber-JVM, this will also be 
identified.

The JVM requirements for Gradle are as follows:

Gradle Version | Minimum JVM Version 
---            | ---
1.0            | 5
2.0            | 6
3.0            | 7
4.0            | 7
5.0            | 8
6.0            | 8

Note that version 0.9 of the plugin fails on Gradle versions 5 and above. This
will be fixed in a future release. There is no known maximum JVM version,
although this will be investigated during the testing process for the next 
release.
