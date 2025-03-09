# Maven Interview Notes


## **Basic Maven Questions**

### **1. What is Maven, and how does it simplify Java project management?**  
Maven is a **build automation tool** that manages dependencies, builds, testing, and deployment through a standardized **lifecycle** and `pom.xml` configuration.

### **2. Explain the difference between `artifactId`, `groupId`, `snapshot`, and `version` in Maven.**  
- **`groupId`**: Identifies the project group (e.g., `org.springframework`).  
- **`artifactId`**: Unique name of the project/module (e.g., `spring-core`).  
- **`snapshot`**: A version (`1.0.0-SNAPSHOT`) that represents an evolving build, not a stable release.  
- **`version`**: The specific release (e.g., `1.0.0`).

### **3. What is the difference between `mvn clean`, `mvn install`, and `mvn package`?**  
- **`mvn clean`**: Deletes the `target/` directory (previous build).  
- **`mvn package`**: Compiles, tests, and **creates JAR/WAR**.  
- **`mvn install`**: Adds the JAR/WAR to the **local Maven repository (`~/.m2`)**.  

### **4. What are build phases in Maven? Name a few important ones.**  
Key build phases:  
- **`validate`** → Verify project correctness.  
- **`compile`** → Compile source code.  
- **`test`** → Run unit tests.  
- **`package`** → Create JAR/WAR.  
- **`verify`** → Run integration tests.  
- **`install`** → Store the package in the local repo.  
- **`deploy`** → Upload to a remote repository.

### **5. What is the Super POM, and how does it affect your project?**  
The **Super POM** is Maven’s **default parent POM** that provides default settings for all Maven projects (e.g., default repositories, plugins, build settings).

### **6. What is a plugin? What are different build phases?**  
- **Plugin**: Extends Maven’s functionality (e.g., `maven-compiler-plugin` for Java compilation).  
- **Build Phases**: `compile`, `test`, `package`, `install`, `deploy`.

### **7. What is an archetype?**  
A **Maven Archetype** is a template used to generate project structures (`mvn archetype:generate`).

### **8. What are dependency scopes?**  
Defines **when** and **where** dependencies are available:  
- **`compile`** (default) → Available everywhere.  
- **`provided`** → Needed for compilation, but provided by runtime (e.g., `Servlet API`).  
- **`runtime`** → Needed only at runtime (e.g., JDBC drivers).  
- **`test`** → Available only in testing (e.g., JUnit).  
- **`system`** → Uses a local JAR outside Maven repository.

---

## **Dependency Management & BOM**

### **9. How does Maven manage project dependencies?**  
Maven downloads dependencies **from repositories** (`local`, `central`, or `remote`) based on `pom.xml` configuration.

### **10. What is the role of a BOM (Bill of Materials) in Maven?**  
A **BOM** is a **POM file that manages dependency versions** centrally via `<dependencyManagement>`.

### **11. How does Maven resolve dependency conflicts?**  
- Uses the **nearest definition** (dependency defined in a lower module is preferred).  
- If multiple versions exist, it picks the **first declared version** in the hierarchy.

### **12. What is the purpose of the `scope` attribute in a dependency? Name different scopes.**  
The **scope** defines where a dependency is available (`compile`, `provided`, `runtime`, `test`, `system`, `import`).

---

## **Maven Plugins & Goals**

### **13. What is the purpose of the `maven-compiler-plugin`?**  
It **compiles Java source code** using the specified JDK version.  
```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.8.1</version>
    <configuration>
        <source>17</source>
        <target>17</target>
    </configuration>
</plugin>
```

### **14. How do you specify a custom build phase for a plugin?**  
Use `<executions>` in `pom.xml`:  
```xml
<execution>
    <phase>package</phase>
    <goals>
        <goal>repackage</goal>
    </goals>
</execution>
```

### **15. What is the `spring-boot-maven-plugin`, and which lifecycle phase does it bind to by default?**  
- **`spring-boot-maven-plugin`** repackages JARs/WARs into **executable Spring Boot applications**.  
- The **`repackage` goal** is bound to the **`package` phase** by default.

### **16. How can you run a specific Maven goal without executing the entire lifecycle?**  
Run:  
```sh
mvn plugin:goal
```
Example:  
```sh
mvn dependency:tree
```

---

## **Advanced Maven Questions**

### **17. What is the difference between `pom.xml` and Effective POM?**  
- **`pom.xml`** → User-defined project configuration.  
- **Effective POM** → The **final merged** POM (includes `pom.xml` + inherited settings from **Super POM** and **parent POMs**).  
Run `mvn help:effective-pom` to view it.

### **18. What is the difference between `dependencyManagement` and `dependencies`?**  
- **`dependencyManagement`** → Defines dependency **versions** (used in child modules).  
- **`dependencies`** → Declares **actual** dependencies required by the project.

### **19. What is the purpose of `mvn dependency:tree`?**  
Shows the **dependency hierarchy**, helping resolve conflicts:  
```sh
mvn dependency:tree
```

### **20. How does Maven handle multi-module projects?**  
- A **parent POM** (`packaging` = `pom`) manages multiple **child modules**.  
- Child modules **inherit dependencies** and configurations.

Example:  
```xml
<modules>
    <module>module1</module>
    <module>module2</module>
</modules>
```

### **21. What are profiles in Maven, and how do they work?**  
Profiles allow different configurations for **different environments**.  

Example `pom.xml` profile:  
```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env>development</env>
        </properties>
    </profile>
</profiles>
```
Run with:  
```sh
mvn clean package -Pdev
```

Notes:
Maven contain build phases and each phase can have zero or more goals. We can also attach custom goals to each phase.

**Difference between Build Phase and Goal?**

Build Phase: A sequence of steps executed in order (e.g., compile, test, package).
Goal: A specific task executed during a phase (e.g., compiler:compile, surefire:test, jar:jar, deploy:deploy).

**Scopes:**

**1. Compile (Default)**

Available in all phases: compile, test, runtime.
Used for libraries required in both compilation and execution.

**2. Provided**

Needed at compile time, but not included in the final package.
The runtime environment provides this dependency (e.g., Servlet API for web apps).

**3. Runtime**

Not needed for compilation, but required at runtime.
Common use case: JDBC drivers, logging frameworks.

**4. Test**

Used only for testing (JUnit, Mockito, etc.).
Not included in production builds.

**5. System**

Similar to provided, but requires an explicit local JAR file.
Not recommended (breaks Maven dependency management).

**6. Import (For BOM - Bill of Materials)**

Used in <dependencyManagement> to import dependency versions from a BOM (Bill of Materials).
Ensures version consistency across multiple dependencies.

