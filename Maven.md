Maven is essentially a project management and comprehension tool and as such provides a way to help with managing:

* Builds
* Documentation
* Reporting
* Dependencies
* SCMs
* Releases
* Distribution

**validate** - validate the project is correct and all necessary information is available

**compile** - compile the source code of the project

**test** - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed

**package** - take the compiled code and package it in its distributable format, such as a JAR.

**verify** - run any checks on results of integration tests to ensure quality criteria are met

**install** - install the package into the local repository, for use as a dependency in other projects locally

**deploy** - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

ref: https://maven.apache.org/guides/getting-started/index.html

Question in maven:

**Basic Maven Questions**

* What is Maven, and how does it simplify Java project management?
* Explain the difference between artifactId, groupId, snapshot,version in Maven.
* What is the difference between mvn clean, mvn install, and mvn package?
* What are build phases in Maven? Name a few important ones.
* What is the Super POM, and how does it affect your project?
* What is a plugin? What are diff build phases?
* What is archetype?

**Dependency Management & BOM**

* How does Maven manage project dependencies?
* What is the role of a BOM (Bill of Materials) in Maven?
* How does Maven resolve dependency conflicts?
* What is the purpose of the scope attribute in a dependency? Name different scopes.

**Maven Plugins & Goals**

* What is the purpose of the maven-compiler-plugin?
* How do you specify a custom build phase for a plugin?
* What is the spring-boot-maven-plugin, and which lifecycle phase does it bind to by default?
* How can you run a specific Maven goal without executing the entire lifecycle?

**Advanced Maven Questions**

* What is the difference between pom.xml and Effective POM?
* What is the difference between dependencyManagement and dependencies?
* What is the purpose of mvn dependency:tree?
* How does Maven handle multi-module projects?
* What are profiles in Maven, and how do they work?
