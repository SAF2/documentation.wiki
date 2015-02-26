# Working with Apache Maven
Apache Maven is a build system for Java-based software.

The following list of advices should help to avoid various problems which new Maven user may encounter.

+ In order to avoid potential problems at the later stage of development it is recommended to install Maven in a path that does not contain any white spaces;

+ It is recommended to include the following code analysis tools into the build lifecycle of all Java-based projects

1. Findbugs ([link](http://mojo.codehaus.org/findbugs-maven-plugin/)) - detects common bugs in the code using static code analysis

1. PMD ([link](http://maven.apache.org/plugins/maven-pmd-plugin/)) - also detects common errors in Java code

1. Cobertura ([link](http://mojo.codehaus.org/cobertura-maven-plugin/)) - generates reports showing which parts of code are covered with automated tests

1. Checkstyle ([link](http://maven.apache.org/plugins/maven-checkstyle-plugin/)) - it makes easier to use the same coding style across the project

+ Developers should remove potential errors detected by FindBugs and PMD

+ Whenever possible you should use general conventions described in Maven documentations, e.g., project folder structure

+ When a particular maven plugin is used, you should specify its version number to avoid problems with broken builds resulted from errors introduced in newer versions of plugins;

+ Each partner should setup its own Maven dependency repository, to make all necessary artifacts available through the local network – this should speed up build process. For more information refer to [pro].

+ In order to stop Maven from checking for plugin updates (it may also speed up build process), you may use ”--o” parameter. It forces Maven to work offline.