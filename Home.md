
## Interview preparation 

https://github.com/wuyichen24


**Java:**
 - https://github.com/learning-zone/java-interview-questions

**Trouble shooting thread dumps**
- https://www.baeldung.com/java-analyze-thread-dumps
- [New info in java stack from jdk11 onwards](https://bugs.openjdk.org/browse/JDK-8200720)
- http://www.mastertheboss.com/java/how-to-inspect-a-thread-dump-like-a-pro/

**java 8**

https://www.interviewbit.com/java-8-interview-questions/

**spring-security**
https://www.interviewbit.com/spring-security-interview-questions/

**Owasp:**
https://owasp.org/www-project-top-ten/
https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html

**Spring:**
https://www.interviewbit.com/spring-interview-questions/

**SQL**
https://www.interviewbit.com/sql-interview-questions/

**Linux**
https://www.interviewbit.com/linux-interview-questions/


---------------------------------------------

**Java**

1. What is dynamic polymorphism ?
2. What is immutable class ? example , use cases
3. Write a immutable class for a Employee has String name, int id, Date doj, Float salary, hobbies List<String>
4. what changes needs be done in this class to use it as key in hashmap
5. want to sort employee basis on salary
6. add clone functionality to Employee
7. What is concurrent hash map ? how it works ?
8. What is the difference between thread and process? inter thread communication and inter-process communication



9. how to implement retry basic retry mechanism  
 	`int maxRetries = 3;`
	`int retryCount = 0;`
	
	`while (retryCount < maxRetries) {`
	`try {`
		`// Your operation here`
		`break; // Exit loop on success`
	`} catch (Exception e) {`
		`// Handle exception (log, wait)`
		`retryCount++;`
	`}`
	`}`
	
	`if (retryCount == maxRetries) {`
	`// Handle all retries failed scenario`
	`}   ` 
    


10. what is the issue with simple retry and what are better way ?

There are a couple of issues with a simple retry mechanism that just repeats an operation a fixed number of times:

**Increased Load**: If multiple clients retry simultaneously after a failure, it can overload the system even further. This can worsen the original problem and make recovery more difficult.
**Inefficiency**: Retries might happen too frequently, wasting resources if the underlying issue isn't resolved quickly.

                  Simple Retry	             Exponential Backoff with Jitter
Load on System	  Can overload	               Lower load due to distributed retries
Efficiency	  Inefficient retries possible	More efficient retries
Configuration	   Limited	                Flexible configuration (attempts, delay)
Exception Handling  All exceptions retried	Specific exceptions retried


**Here are better ways to implement retries with backoff:**

**Exponential Backoff:** This strategy increases the wait time between retries exponentially. This gives the service more time to recover with each attempt and avoids overwhelming it with retries.

**Random Jitter: ** In addition to exponential backoff, introducing a random amount of wait time (jitter) can further prevent retry collisions. This ensures clients don't all retry at the exact same moment after the backoff period.

**Configurable Retry Attempts:**  The ability to define the maximum number of retries allows you to control how persistent the retry behavior is.

Specific Exception Handling:  Not all exceptions warrant retries.  Ideally, you should only retry for transient exceptions that might resolve themselves on a subsequent attempt.
--------------------------------------------------------------------------------


# **Scenario based question**

1. Real-Time Data Processing in a Financial System
Scenario: Your team is building a system to process real-time transactions from multiple sources in a high-frequency trading application. You need to ensure that transactions are processed in the order they arrive, but that high priority transactions are handled immediately.

Questions:

1. How would you design a multithreaded architecture to process these transactions efficiently?

1. Explain how you would handle transaction order while ensuring priority transactions are handled as soon as they arrive.


For a high-frequency trading application, we need a balance between maintaining transaction order and processing high-priority transactions instantly. Here’s one way to approach this:

Use a Priority Blocking Queue: Transactions can be stored in a PriorityBlockingQueue. This queue allows transactions to be prioritized, so that high-priority transactions are processed before others.

Transaction Consumers: Multiple threads can act as consumers, taking transactions from the queue and processing them. Each consumer thread polls the queue and processes the highest-priority transaction available.

Handling Transaction Order: To maintain order for transactions of the same priority, we can use a timestamp. For example, each transaction is given a timestamp when it enters the system. Within each priority level, transactions are processed by timestamp.


1. How would you handle race conditions if multiple threads are updating shared resources (e.g., a shared ledger)?

Updating a shared resource like a ledger can be tricky. Here are some strategies:

Synchronization: Use synchronized blocks around critical sections that access the shared ledger. This ensures only one thread can update it at a time, preventing data inconsistencies.

Reentrant Locks: Consider using a ReentrantLock, especially if you need more advanced lock capabilities like tryLock() or if you need to unlock the resource in different parts of the code.

Atomic Operations: For basic increments or decrements, use AtomicInteger or AtomicLong if only numeric operations are required. They are lightweight and can prevent synchronization overhead.



1. If you could only use one synchronization mechanism (e.g., locks, synchronized, or ConcurrentLinkedQueue), which would you choose and why?


If we could use only one synchronization mechanism:

If priority on correctness: ReentrantLock could be ideal because it gives more control, especially if we need to handle complex interactions between threads.

If priority on simplicity and performance: synchronized blocks may suffice for simple critical sections since they offer easier-to-read code and are optimized in the JVM for single-lock cases.





**2. Inventory Management System with Stock Updates**
**Scenario: You are designing an inventory management system where multiple threads update product stock levels. Each thread may increment or decrement the stock based on sales or restocks.**


i) What synchronization method would you choose to prevent lost updates, and why?

To keep stock counts accurate with multiple threads updating simultaneously:

Atomic Variables: If the stock updates involve simple addition/subtraction, using AtomicInteger or AtomicLong for the stock count can help, as these types support atomic operations without locking, reducing contention.

Locks for Complex Operations: If each update involves more complex logic (e.g., checking availability before decrementing), use a ReentrantLock to ensure that only one thread modifies the stock at a time. This ensures that no other thread can interfere during complex operations.

Optimistic Locking: If the underlying storage is a database, optimistic locking can help. Here, a version number on the stock record ensures that updates succeed only if no other thread has modified the stock.



To prevent lost updates, synchronization around stock modifications is essential:

synchronized Block: Wrapping stock updates in a synchronized block will lock the stock update code so only one thread can access it at a time. It’s simple to implement and works well if updates are not too frequent.

Read-Write Lock: A ReentrantReadWriteLock is helpful if there are many readers but fewer writers. It allows multiple threads to read stock data concurrently, but only one thread can modify it at a time.

Choosing the Mechanism: If stock updates are infrequent compared to reads, the ReentrantReadWriteLock would be the best choice to reduce contention. Otherwise, a ReentrantLock or synchronized block would work well for simplicity.

ii) Suppose a high volume of stock updates is causing performance bottlenecks. What adjustments could you make to improve performance without sacrificing data integrity?

Batching: If possible, batch updates instead of updating stock every time an item is sold or restocked. This reduces lock contention and I/O operations.

Asynchronous Processing: Use a queue to collect stock updates and have a separate thread or a pool of threads process the updates. This way, threads that interact with customers (e.g., order processing) aren’t slowed by stock updates.

Lock Stripping: If different threads are modifying stock for different products, use separate locks for each product. This is called lock stripping and can reduce contention.



**Security : **

What is a vulnerability? how many types of them you have addressed ?

What is micro service architecture ?

What are the various security feature provided by spring ?

What is Directory traversal/ path-traversal sequences ? How to prevent a directory traversal attack?
https://portswigger.net/web-security/file-path-traversal

What is oauth2 ? what is different grant type in oauth2 ?
 
What is CSRF? how would you design a solution to apply it across microservices?

What is XSS ?  how do you fix them ?

What is brute force attack ? How would you protect it for authentication ? How would you design this feature ?
( good password policy with password size at least 8 or more chars, IP blocking, ( when ip is common like citrix or load balancer ip), MFA)
 

How would you design a solution where you need to enable you customer's employee  can login with same username and password from our application login page ?

How would you design a solution where you need to enable, authentication from customer's portal and based on users role defined at customer end we need to map roles in our product for authorization ?

What is Oidc ?

How would you develop a system or procedure to eliminate vulnerabilities across products in a systematic way may initially targeting only critical then in next sprint major and so on ? 


What is issue with this below code ?
1) XSS

     <script>
       var x = '<%= token %>';
       var d = document.createElement('div');
       d.innerHTML = x;
       document.body.appendChild(d);
     </script>

2) Open redirection issue

       
        
       protected void doGet(HttpServletRequest request, HttpServletResponse response)throws ServletException, IOException
       {
         String query = request.getQueryString();
         if (query.contains("fwd"))
          {
             String fwd = request.getParameter("fwd");
             try
             {
               request.getRequestDispatcher(fwd).forward(request, response);
             }
             catch (ServletException e)
             {
               e.printStackTrace();
             }
          }
       }

-------------------------------------------
**Trouble shooting **

- Deadlock identification, mitigations
- Application slow analysis
- Memory leaks identification
- what you do to remote debug a docker running container 


[performance issue troubleshooting](https://docs.oracle.com/cd/E19261-01/820-2768/gehxm/index.html)



-XX:+**HeapDumpOnOutOfMemoryError** -**XX:HeapDumpPath**=/opt/com/data/heapdump/heapdump-reporter-pm-23-9ptwc.dump -XX:InitialHeapSize=14000000000 -XX:MaxHeapSize=14000000000 -XX:+PrintCommandLineFlags -XX:+PrintGC -XX:+PrintGCApplicationConcurrentTime -XX:+PrintGCApplicationStoppedTime -XX:+PrintGCDateStamps -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintHeapAtGC -XX:+PrintSafepointStatistics -XX:+PrintTenuringDistribution -XX:+UseCompressedClassPointers -XX:+UseCompressedOops -XX:+UseParallelGC


**GWT / java script: **

What GWT ? its feature?
How do you debug GWT application ?
https://www.tutorialspoint.com/gwt/gwt_interview_questions.htm  



https://medium.com/@pulapaphani/why-overriding-equals-and-hashcode-in-java-b5f869f985d2

Employee implements Comparable<Employee > 
{ 
    
    private String name; 
    private int salary; 
  
    // Used to sort movies by year (desc order)
    public int compareTo(Employee m) 
    { 
        return this.salary- m.salary; 
    } 
}
 
### solid-design-principle
https://stackify.com/solid-design-open-closed-principle/

1.  Single Responsibility Principle
1. Open/Closed Principle
1.  Liskov Substitution Principle
1.  Interface Segregation Principle
1. Dependency Inversion


https://github.com/xoraus/CrackingTheSQLInterview
 
## XML :
https://www.tutorialspoint.com/java_xml/java_xml_parsers.htm

## Linux :

Symbolic link
ln -s src folderpath linkname
 
Listing java process:
ps -auxww grep java | grep <>
 
checking free memory :
free -g
 
check size of directory
du -sh path
 
Heapdums:

jmap -dump:format=b,file=<file-path> <pid>
Example:
	jmap -dump:format=b,file=/opt/tmp/heapdump.bin 37320
 
jcmd
1.  jcmd  GC.heap_dump 
2.  where
3.  pid: is the Java Process Id, whose heap dump should be captured
4.  file-path: is the file path where heap dump will be written in to.
5. 	Example:
6.  1  jcmd 37320 GC.heap_dump /opt/tmp/heapdump.bin

---------------------------------

What is a vulnerability?
A vulnerability is a hole or a weakness in the application, which can be a design flaw or an implementation bug, that allows an attacker to cause harm to the stakeholders of an application. Stakeholders include the application owner, application users, and other entities that rely on the application.

Please do not post any actual vulnerabilities in products, services, or web applications. Those disclosure reports should be posted to bugtraq or full-disclosure mailing lists.

Examples of vulnerabilities
Lack of input validation on user input
Lack of sufficient logging mechanism
Fail-open error handling
Not closing the database connection properly

https://owasp.org/www-project-top-ten/

 
1. ACID Properties in DBMS transaction
-----------------------------
 
Atomicity
Atomicity requires that each transaction be "all or nothing": if one part of the transaction fails, then the entire transaction fails,
 and the database state is left unchanged. An atomic system must guarantee atomicity in each and every situation, including power failures,
 errors and crashes. To the outside world, a committed transaction appears (by its effects on the database) to be indivisible ("atomic"), and an aborted transaction does not happen.
 
Consistency
The consistency property ensures that any transaction will bring the database from one valid state to another.
Any data written to the database must be valid according to all defined rules, including constraints, cascades, triggers, and any combination thereof.
This does not guarantee correctness of the transaction in all ways the application programmer might have wanted (that is the responsibility of application-level code),
 but merely that any programming errors cannot result in the violation of any defined rules.
 
Isolation
The isolation property ensures that the concurrent execution of transactions results in a system state that would be obtained if transactions were executed sequentially, i.e., one after the other. Providing isolation is the main goal of concurrency control. Depending on the concurrency control method (i.e., if it uses strict - as opposed to relaxed - serializability), the effects of an incomplete transaction might not even be visible to another transaction.
 
Durability
The durability property ensures that once a transaction has been committed, it will remain so, even in the event of power loss, crashes, or errors. In a relational database, for instance, once a group of SQL statements execute, the results need to be stored permanently (even if the database crashes immediately thereafter). To defend against power loss, transactions (or their effects) must be recorded in a non-volatile memory.
 
 
 
2. Which operator is used to search for a specified text pattern in a column?
-----------------------------
 
The LIKE operator is used in a WHERE clause to search for a specified pattern in a column.
There are two wildcards used in conjunction with the LIKE operator:
% - The percent sign represents zero, one, or multiple characters
_ - The underscore represents a single character
 
Examples:
 
WHERE CustomerName LIKE 'a%' -- Finds any values that starts with "a"
WHERE CustomerName LIKE '%a' -- Finds any values that ends with "a"
WHERE CustomerName LIKE '%or%' -- Finds any values that have "or" in any position
WHERE CustomerName LIKE '_r%' -- Finds any values that have "r" in the second position
WHERE CustomerName LIKE 'a_%_%' -- Finds any values that starts with "a" and are at least 3 characters in length
WHERE ContactName LIKE 'a%o' -- Finds any values that starts with "a" and ends with "o"
 
 
3. How to write a query to show the details of a student from Students table whose FirstName starts with 'K'?
---------------------------------
 
SELECT * FROM Students WHERE FirstName LIKE 'K%'.
 
Explanation from previous question applies.
 
4. performance tuning of oracle
 
5.  What is a trigger?
Triggers in SQL is kind of stored procedures used to create a response to a specific action performed on the table. You can invoke triggers explicitly on the table in the database.
Triggers are, in fact, written to be executed in response to any of the following events:
A database manipulation (DML) statement (DELETE , INSERT , or UPDATE )
A database definition (DDL) statement (CREATE , ALTER , or DROP ).
A database operation (SERVERERROR , LOGON , LOGOFF , STARTUP , or SHUTDOWN).
Action and Event are two main components of SQL triggers when certain actions are performed the event occurs in response to that action.


----------------------------
### XML Parser:

Dom Parser − Parses an XML document by loading the complete contents of the document and creating its complete hierarchical tree in memory.

SAX Parser − Parses an XML document on event-based triggers. Does not load the complete document into the memory.

JDOM Parser − Parses an XML document in a similar fashion to DOM parser but in an easier way.

StAX Parser − Parses an XML document in a similar fashion to SAX parser but in a more efficient way.

XPath Parser − Parses an XML document based on expression and is used extensively in conjunction with XSLT.

DOM4J Parser − A java library to parse XML, XPath, and XSLT using Java Collections Framework. It provides support for DOM, SAX, and JAXP.
