<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📌 Gradle, JaCoCo, and SonarQube Notes</h1>
<h2>🔄 <strong>Difference Between Maven and Gradle</strong></h2>

Maven | Gradle
-- | --
Uses XML (pom.xml) for configuration | Uses Groovy/Kotlin (build.gradle or build.gradle.kts)
Follows a fixed lifecycle phase system | Uses task-based execution, allowing flexibility
Convention over configuration | Configuration over convention
Slower due to sequential execution | Faster with incremental builds and parallel execution
Requires explicit plugin versions | Supports dependency version locking
XML structure can be verbose | Concise and scriptable syntax


<p>📌 <strong>Run JaCoCo Coverage Report:</strong></p>
<pre><code class="language-sh">./gradlew jacocoTestReport
</code></pre>
<h2>🔍 <strong>SonarQube (Static Code Analysis Tool)</strong></h2>
<ul>
<li>SonarQube provides <strong>code quality analysis</strong>, detecting <strong>bugs, security vulnerabilities, and code smells</strong>.</li>
<li>Works with <strong>JaCoCo</strong> for test coverage reports.</li>
</ul>
<h3>🔄 <strong>JaCoCo + SonarQube = Complete Code Analysis Solution ✅</strong></h3>
<ol>
<li><strong>JaCoCo</strong> → Measures <strong>test coverage</strong>.</li>
<li><strong>SonarQube</strong> → Analyzes <strong>code quality</strong> + includes JaCoCo reports.</li>
</ol>
<p>📌 <strong>SonarQube Configuration in <code inline="">build.gradle.kts</code></strong></p>
<pre><code class="language-gradle">plugins {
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
</code></pre>
<p>📌 <strong>Run Analysis:</strong></p>
<pre><code class="language-sh">./gradlew test jacocoTestReport sonarqube
</code></pre>
<hr>
<h2>🎤 <strong>Interview Questions and Answers</strong></h2>
<p>1️⃣ <strong>What is the main difference between Maven and Gradle?</strong></p>
<ul>
<li>Maven follows a lifecycle-based approach, while Gradle is task-based and more flexible.</li>
</ul>
<p>2️⃣ <strong>What are the key phases of the Gradle build lifecycle?</strong></p>
<ul>
<li>Initialization, Configuration, and Execution.</li>
</ul>
<p>3️⃣ <strong>What is the difference between a goal in Maven and a task in Gradle?</strong></p>
<ul>
<li>A Maven goal is tied to a phase in the build lifecycle, while a Gradle task is independent and can be executed at any time.</li>
</ul>
<p>4️⃣ <strong>How does JaCoCo integrate with SonarQube?</strong></p>
<ul>
<li>JaCoCo generates test coverage reports, which SonarQube uses for code quality analysis.</li>
</ul>
<p>5️⃣ <strong>How do you declare dependencies in Gradle?</strong></p>
<ul>
<li>Using <code inline="">dependencies { implementation "group:artifact:version" }</code>.</li>
</ul>
<hr>
<h2>📝 Notes</h2>
<ul>
<li>Gradle supports incremental builds for efficiency.</li>
<li>Parallel execution improves build speed.</li>
<li>SonarQube helps maintain code quality.</li>
<li>Gradle Wrapper ensures version consistency.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>