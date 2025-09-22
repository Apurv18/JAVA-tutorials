A memory leak in Java occurs when objects are no longer needed by the application but are still referenced, preventing the Garbage Collector (GC) from reclaiming their memory. Unlike memory leaks in languages like C/C++, where you manually forget to free allocated memory, Java leaks are about unintentionally holding onto object references.

Think of it like this: you finish reading a library book, but instead of returning it, you just leave it on your shelf. The library (the Garbage Collector) thinks the book is still in use by you and won't make it available for others. Over time, your shelves fill up with unread books, and you run out of space. 📚

The Java Garbage Collector is designed to automatically find and remove "unreachable" objects. A memory leak happens when a logically unused object is still technically reachable from a GC Root (like a static variable or a running thread).

Common Causes of Memory Leaks
Here are the most frequent scenarios that lead to memory leaks in Java applications.

1. Static Field References
Objects referenced by static fields have their lifecycle tied to the application's entire runtime. If you add objects to a static collection (like a List or Map) and forget to remove them when they are no longer needed, they will never be garbage collected.

Example: A static ArrayList that acts as a cache but never evicts old entries.

//Java code

public class StaticLeak {
    // This list will hold objects forever unless explicitly cleared.
    public static final List<Object> leakyList = new ArrayList<>();

    public void addObject(Object obj) {
        leakyList.add(obj);
    }
}
2. Unclosed Resources
Objects like database connections, file streams (FileInputStream), and network sockets (Socket) use native system resources. If you don't explicitly close them, the GC might not be able to reclaim the associated memory and resources.

Solution: Always use the try-with-resources statement (introduced in Java 7) or a finally block to ensure resources are closed, even if an exception occurs.

//Java code

// Good practice: try-with-resources automatically closes the stream.
try (BufferedReader reader = new BufferedReader(new FileReader("file.txt"))) {
    // ... read from the file ...
} catch (IOException e) {
    // ... handle exception ...
}
3. Improper equals() and hashCode() Methods
When you use objects as keys in a HashMap or elements in a HashSet, their hashCode() and equals() methods are crucial. If you add an object to a HashMap and then modify its fields in a way that changes its hashCode(), you might not be able to remove() it later. The object becomes "lost" inside the map's internal data structure, causing a leak.

Rule: The fields used to compute an object's hashCode() should be immutable once the object is placed in a hash-based collection.

4. Non-Static Inner Classes
A non-static inner class (or an anonymous class) holds an implicit reference to its outer class instance. If you create an instance of an inner class and pass it to another part of your application that outlives the outer class, you've created a leak. The inner class instance will keep the outer class instance alive in memory.

Solution: If the inner class doesn't need to access the members of its outer class, declare it as a static nested class.

5. ThreadLocal Variables
ThreadLocal is a powerful tool for creating thread-confined variables, often used in web applications with thread pools. However, if a thread is reused from a pool, the ThreadLocal value from the previous task remains unless it is explicitly cleaned up. If the value is a large object, it will be held in memory for the life of the pooled thread.

Solution: Always call the remove() method on the ThreadLocal in a finally block to clean up after the task is complete.

//Java code

threadLocal.set(someLargeObject);
try {
    // ... do work ...
} finally {
    threadLocal.remove(); // Essential cleanup step!
}
//Symptoms and Detection 🧐
The most common symptom of a memory leak is the application crashing with a java.lang.OutOfMemoryError: Java heap space. Other signs include gradually degrading performance as the GC works harder and harder to free up a shrinking amount of available memory.

To find and fix leaks, developers use tools such as:

Memory Profilers: Tools like JProfiler, YourKit, or VisualVM (included with the JDK) allow you to monitor the application's memory usage in real-time and inspect the heap.

Heap Dump Analyzers: You can take a "snapshot" of the heap memory at a specific moment, called a heap dump. The JVM can be configured to do this automatically when an OutOfMemoryError occurs using the flag -XX:+HeapDumpOnOutOfMemoryError. Tools like Eclipse Memory Analyzer Tool (MAT) can then analyze this file to identify which objects are consuming the most memory and what is preventing them from being garbage collected.