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


<hr>
<p>✅ <strong>This setup ensures reliable builds with enforced code quality and test coverage!</strong> 🚀</p>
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
<p>3️⃣ <strong>What is the difference between <code inline="">tasks.named("test") {}</code> and <code inline="">test {}</code>?</strong></p>
<ul>
<li><code inline="">tasks.named("test") {}</code> modifies an existing test task, while <code inline="">test {}</code> defines a new test configuration.</li>
</ul>
<p>4️⃣ <strong>How does JaCoCo integrate with SonarQube?</strong></p>
<ul>
<li>JaCoCo generates test coverage reports, which SonarQube uses for code quality analysis.</li>
</ul>
<p>5️⃣ <strong>How do you declare dependencies in Gradle?</strong></p>
<ul>
<li>Using <code inline="">dependencies { implementation "group:artifact:version" }</code>.</li>
</ul>
<p>6️⃣ <strong>What is the purpose of the Gradle Wrapper?</strong></p>
<ul>
<li>It ensures that all users and CI environments use the same Gradle version.</li>
</ul>
<hr>
<h2>📝 Notes</h2>
<ul>
<li>Add any additional key points or observations here.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>