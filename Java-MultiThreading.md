<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ThreadGroup in Java</h1>
<h2>Introduction</h2>
<p><code inline="">ThreadGroup</code> in Java provides a way to group multiple threads under a single parent. It helps in managing and controlling multiple threads as a unit. This is useful for security, monitoring, and bulk operations on threads.</p>
<h2>Creating a ThreadGroup</h2>
<p>A <code inline="">ThreadGroup</code> can be created using the <code inline="">ThreadGroup</code> class.</p>
<h3>Constructor:</h3>
<pre><code class="language-java">ThreadGroup(String name)  // Creates a new thread group with the given name.
ThreadGroup(ThreadGroup parent, String name)  // Creates a new thread group with a parent.
</code></pre>
<h3>Example:</h3>
<pre><code class="language-java">public class ThreadGroupExample {
    public static void main(String[] args) {
        ThreadGroup group = new ThreadGroup("MyThreadGroup");

        Thread t1 = new Thread(group, () -&gt; {
            System.out.println("Thread 1 running");
        }, "Thread-1");

        Thread t2 = new Thread(group, () -&gt; {
            System.out.println("Thread 2 running");
        }, "Thread-2");

        t1.start();
        t2.start();

        System.out.println("Active Threads in Group: " + group.activeCount());
    }
}
</code></pre>
<h2>Key Methods of ThreadGroup</h2>

Method | Description
-- | --
activeCount() | Returns the number of active threads in the group.
activeGroupCount() | Returns the number of active subgroups.
list() | Prints information about the group and its threads.
interrupt() | Interrupts all threads in the group.
destroy() | Destroys the thread group and its subgroups.
setMaxPriority(int priority) | Sets the maximum priority for the thread group.
getParent() | Returns the parent thread group.


<h3>Example Usage:</h3>
<pre><code class="language-java">public class ThreadGroupMethods {
    public static void main(String[] args) throws InterruptedException {
        ThreadGroup group = new ThreadGroup("WorkerThreads");

        Runnable task = () -&gt; {
            try {
                Thread.sleep(1000);
                System.out.println(Thread.currentThread().getName() + " finished execution.");
            } catch (InterruptedException e) {
                System.out.println(Thread.currentThread().getName() + " interrupted.");
            }
        };

        Thread t1 = new Thread(group, task, "Thread-1");
        Thread t2 = new Thread(group, task, "Thread-2");

        t1.start();
        t2.start();

        Thread.sleep(500);
        System.out.println("Active threads: " + group.activeCount());

        group.interrupt();  // Interrupt all threads in the group
    }
}
</code></pre>
<h2>ThreadGroup Hierarchy</h2>
<p><code inline="">ThreadGroup</code> follows a hierarchical structure. A thread group can contain subgroups forming a tree-like structure.</p>
<h3>Example:</h3>
<pre><code class="language-java">public class ThreadGroupHierarchy {
    public static void main(String[] args) {
        ThreadGroup parentGroup = new ThreadGroup("ParentGroup");
        ThreadGroup childGroup = new ThreadGroup(parentGroup, "ChildGroup");

        System.out.println("Parent Group: " + parentGroup.getName());
        System.out.println("Child Group: " + childGroup.getName());
        System.out.println("Child's Parent: " + childGroup.getParent().getName());
    }
}
</code></pre>
<h2>Important Points:</h2>
<ul>
<li><code inline="">ThreadGroup</code> is rarely used in modern applications.</li>
<li>It does not provide synchronization mechanisms.</li>
<li>Java <strong>Executor Framework</strong> is preferred for managing multiple threads.</li>
<li>Useful for bulk interrupting and monitoring threads.</li>
</ul>
<h2>Alternatives:</h2>
<ul>
<li><strong>Executors</strong> (<code inline="">ExecutorService</code>, <code inline="">ForkJoinPool</code>) are more powerful for managing threads.</li>
<li>Use <code inline="">ThreadPoolExecutor</code> for better control over thread pools.</li>
</ul>
<hr>
<h3><strong>Recommended for Interview Preparation</strong></h3>
<p>✅ Focus on <strong>ThreadPoolExecutor</strong> rather than ThreadGroup.<br>
✅ Know basic operations like creating a <code inline="">ThreadGroup</code>, adding threads, and using <code inline="">interrupt()</code>.<br>
✅ Understand <strong>why ThreadGroup is considered outdated</strong> in favor of modern concurrency utilities.</p></body></html><!--EndFragment-->
</body>
</html>