# 📌 Gradle, JaCoCo, and SonarQube Notes

## 🔄 **Difference Between Maven and Gradle**
| **Maven** | **Gradle** |
|----------|-----------|
| Uses XML (`pom.xml`) for configuration | Uses Groovy/Kotlin (`build.gradle` or `build.gradle.kts`) |
| Follows a fixed **lifecycle phase** system | Uses **task-based execution**, allowing flexibility |
| Convention over configuration | Configuration over convention |
| Slower due to sequential execution | Faster with **incremental builds** and **parallel execution** |
| Requires explicit plugin versions | Supports **dependency version locking** |
| XML structure can be verbose | Concise and scriptable syntax |

## 🚀 **Gradle Wrapper**
The Gradle Wrapper ensures consistency across environments by:
- Standardizing a project on a given Gradle version.
- Provisioning the same Gradle version for different users.
- Providing the Gradle version for different execution environments (IDEs, CI servers, etc.).

## 🛠️ **Gradle Configuration Files**
### **settings.gradle(.kts)**
- Defines the **project name** and **subprojects**.
- Used to configure **multi-module builds**.

### **Dependency Management**
- **gradle/libs.versions.toml** → Used to declare **dependency versions** in a structured way.

## 🔌 **Gradle Plugins**
A **plugin** is an extension that adds functionality to Gradle. There are three types:
1. **Core Plugins** → Official plugins developed and maintained by Gradle.
2. **Community Plugins** → Shared via the **Gradle Plugin Portal**.
3. **Local Plugins** → Custom plugins created for specific projects.

## 🎯 **Gradle Tasks**
A **task** represents an independent unit of work in a build (e.g., compiling, packaging, testing).

### 🔍 **Maven Goals vs. Gradle Tasks**
| **Maven Goals** | **Gradle Tasks** |
|----------------|----------------|
| Tied to a **lifecycle phase** | Independent but can have dependencies |
| Runs a predefined phase | Executes based on task dependencies |

🔹 **List all available tasks**:
```sh
./gradlew tasks
```

### **Creating and Configuring Tasks**
```gradle
tasks.register("customTask") {
    doLast {
        println("Executing customTask")
    }
}
```

### **Task Dependencies**
```gradle
tasks.register("taskA") {
    doLast {
        println("Executing Task A")
    }
}

tasks.register("taskB") {
    dependsOn("taskA")
    doLast {
        println("Executing Task B")
    }
}
```
🔹 **When running `./gradlew taskB`, Task A will execute first, then Task B.**

### **`tasks.named("test") {}` vs `test {}`**
| **`tasks.named("test") {}`** | **`test {}`** |
|----------------------|----------------|
| Modifies an **existing** task | Defines a new test configuration |
| Used when the task is already declared | Used in Kotlin DSL or direct Groovy DSL |
| Example: `tasks.named("test") { useJUnitPlatform() }` | Example: `test { useJUnitPlatform() }` |

**Use Case:** If `test` is already declared by the Java plugin, use `tasks.named("test")`. Otherwise, declare a new `test {}` block.

## 🏗️ **Gradle Build Lifecycle**
Gradle runs through three key phases:

### 1️⃣ **Initialization Phase**
- Detects and evaluates `settings.gradle(.kts)`.
- Determines which projects are included in the build.
- Creates a `Settings` instance and `Project` instances for each subproject.

### 2️⃣ **Configuration Phase**
- Parses and evaluates `build.gradle(.kts)` for all projects.
- Creates and configures all tasks, establishing dependencies.
- Constructs a **task execution graph** based on dependencies and requested tasks.
- Ensures that the build is correctly set up before execution begins.

### 3️⃣ **Execution Phase**
- Executes the requested tasks in the correct order based on dependencies.
- Tasks are executed only if their inputs have changed (incremental builds).
- Supports **parallel execution** for optimized performance.

🔹 **Key Benefit:** Gradle only executes tasks that need to be rerun, improving build efficiency.

## 📊 **JaCoCo (Code Coverage Tool)**
**JaCoCo** is a test coverage analysis tool that integrates with Gradle.

### 🔧 **JaCoCo Tasks**
| **Task** | **Description** |
|---------|----------------|
| `jacocoTestReport` | Generates a test coverage report (HTML, XML, CSV). |
| `jacocoTestCoverageVerification` | Fails the build if coverage is below defined thresholds. |

📌 **Run JaCoCo Coverage Report:**
```sh
./gradlew jacocoTestReport
```

## 🔍 **SonarQube (Static Code Analysis Tool)**
- SonarQube provides **code quality analysis**, detecting **bugs, security vulnerabilities, and code smells**.
- Works with **JaCoCo** for test coverage reports.

### 🔄 **JaCoCo + SonarQube = Complete Code Analysis Solution ✅**
1. **JaCoCo** → Measures **test coverage**.
2. **SonarQube** → Analyzes **code quality** + includes JaCoCo reports.

📌 **SonarQube Configuration in `build.gradle.kts`**
```gradle
plugins {
    id 'java'
    id 'jacoco'
    id 'org.sonarqube' version '4.0.0.2929'
}

sonar {
    properties {
        property "sonar.projectKey", "my_project"
        property "sonar.host.url", "http://localhost:9000"
        property "sonar.jacoco.reportPaths", file("${buildDir}/jacoco/test.exec")
    }
}
```

📌 **Run Analysis:**
```sh
./gradlew test jacocoTestReport sonarqube
```

---
## 🎤 **Interview Questions and Answers**

1️⃣ **What is the main difference between Maven and Gradle?**
   - Maven follows a lifecycle-based approach, while Gradle is task-based and more flexible.

2️⃣ **What are the key phases of the Gradle build lifecycle?**
   - Initialization, Configuration, and Execution.

3️⃣ **What is the difference between a goal in Maven and a task in Gradle?**
   - A Maven goal is tied to a phase in the build lifecycle, while a Gradle task is independent and can be executed at any time.

4️⃣ **How does JaCoCo integrate with SonarQube?**
   - JaCoCo generates test coverage reports, which SonarQube uses for code quality analysis.

5️⃣ **How do you declare dependencies in Gradle?**
   - Using `dependencies { implementation "group:artifact:version" }`.

---
## 📝 Notes
- Gradle supports incremental builds for efficiency.
- Parallel execution improves build speed.
- SonarQube helps maintain code quality.
- Gradle Wrapper ensures version consistency.

