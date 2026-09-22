Welcome to the InterviewIQ wiki!

Create test files  for both the backend and frontend folders 

Add environment folders for three branches on git 

while creating postman, make sure you create two files seperately one for actual json and one for the three environment jsons (application_main, application_develop, application_feature)

get to know about how to generate documentation in backend(java) and frontend 

-----
Learn about sprint board in jira and add the user stories or epics (create 3-4 sprints per month) convention: APR-W5

Secrets cannot be exposed (For deployment). They should be encoded and put in seperate files 

REad about environmentalise the application.properties with different yaml



-----

Read about OWASP rules

solid principles in java

Read about different types of DBs and try to integrate all the DBs in the application (PostgreSQl, MongoDb, Inmemory H2)

----
Avoid unnecessary overloading when ApiResponse returns success
add status for the success, error responses in ApiResponse.java

----
what are the different ways to encrypt and decrypt apart from spring security 
CREATE a postman collection as well where we can add number of users from postman
Add non prod and prod environments for collection objects of endpoints 
try to integrate an intermediate layer that hides the REST endpoint calls
For client ID and client secrets , what are the different servers that provide this mechanism or which spring boot server can we use? 

----
//Try to do the pattern matchings not only for email but also for other fields in the form (RegisterPage.jsx)
//Also integrate calendars or scroll bars or different libraries present in react 
----
Write a git commands documentation explaning about different git commands, when to use them and what they do
Try to learn about jacoco TDD
---

Read about different types of injections (constructor injection and ?)
write question and answers on what is the different types of libraries used while development

---
What are the JUnit versions that are present and from which version is the latest Spring version compatible with? Create a documentation and add it in the docs folder
REad about maven commands and try to understand it 

get to know about the difference in between the type of spring annotations used and how theyre applied

---
in the flyway db, check if we have backup for the data. Try adding multiple users
we are dropping the data everytime we run the script. come up with another alternative for this problem

---
keep the candidate and interviewer linked as they have access to specific applications
Try to include the following roles interviwer-admin, candidate-admin, check if they are needed.
gather the data on how the jobs look like on job boards (take some screenshots)

---
Try to read about regression test cases and practice how to write them.
check if you can add est time and completion time in jira sprints
also add the git commit id's for each task or stories in jira 

---
Do research on whether to use .js or .jsx extensions in frontend.(what is the standard industry procedure?)
do the screenshots on tabs in frontend UI. How they are right now and how they got changed and add them in the document 
---
In the git or word, highlight the part that is modified from version to version
Make a note of how many types of asserts are there in unit testing 
Try to learn and prioritize jococo for unit testing of the code. 
Also try to learn and add the extension of sonarlint.
try to see how we can configure github actions in local when deployed

Read about RDS and S3 on AWS...

learn about libraries and annotations written as of now and get familiar on how to show it in the IDE

---
Rename the application.java name to other name n=by adding a prefix to it as it appears to be generic
know about java decompiler and learn how to check the classes behind the dependencies that are installed in pom.xml

---

How is the versioning defined? what does each number define in 1.18.44?

---

Handle the issue when we send invalid token in the bearer token. try to include a message.

learn about the access modifiers in constructors? Public, private, protected 

also read about different types of constructors

Read about different types of maven commands (Maven Dependency Tree)

Get to know about the sub packages used in spring-web jar in bind package

Try to do the regression test cases in postman

also create collections for all the requests made through postman

Create three environments for dev, prod, QA in postman

---

Add some more features in the candidate's dashboard like overall progress, What he's good at, What he/she needs to improve, any pending certifications
Also for the same kind of role there might be multiple openings. Allow the candidate to apply for multiple positions requiring different experience levels 

for the private constructor there should be definitely a public constructor. (Read about this)

---

<S extends T> List<S> saveAllAndFlush(Iterable<S> entities); (What are S and T ) found inside the jparepository dependency class
REad about Transient keyword
REad about final keyword(where we can use it)

Read about super keyword.. Can we extend the parent class that is using the super keyword if there are multiple extend methods?

In the AbstractEntityInsertAction.class in hibernate.core package from line 239 -265 try to write the hierarchy, how the flow goes from class to class and if possible draw a graph.

Read about default keyword and how it is used in method signatures?
Read about abstract. Can it be there before a method, variable, class ? 
what are different types of collections and make a documentation out of it 
Know about the logging levels and try to use them in your application while debugging
What is @LogMessage, @message

Try to add application_id to the applications for the candidate.
Try to document the java, react, sql (all the topics that are included by creating index such as collections, main topics)

---

Try to run the test in the debug mode 
REad about Seriazible. Where and How to use it 
Try to learn bout HAshmap by making an entry into it and know about the hashing sizes and rules
Read about synchronization. where it is used and its types
How many classes can exist inside a class. What is a static class?

---
What are all the interfaces other than marker interface?
learn about Deserialization
what are all the types of classes? member inner, local class, anonymous class,..
Try to identify different symbols used to name the classes, methods, keywords
Read about different types of data structures
Read about different types of bitwise operator. Try to print the hashcodes that are used in the hashmap done previously
Check if there is a scope to use redux in UI.
Also prepare an index on UI on all the terms used as of now 


---
what are the different parameter names that we can use in the jwt payload? 

---

Read about iterator and spliterator with examples

what are the default methods and read about them

we canimplement an interface but can we also extend an interface. and also implementing the class


---
    <T> T[] toArray(T[] a); List interface example for this method

Read about all types of exceptions list

----
Implement Consumer, Function, Predicate, Supplier and also BiConsumer, BiPredicate, BiFunction with examples
Read the difference between Set and Map
In the map interface, do a reading from the line 579 to 634 and try to understand the comparingByKey and comparingByValue methods while using map.Entry e

---
Do a reading on-- Can an interface extends or implements a class or vice versa? check all the possible combinations
Read the differences in functionality between three design patterns of a hashmap 
1. The Adapter Pattern (Structural)
2. The Iterator Pattern (Behavioral)
3. The Factory Method Pattern (Creational)

read about @code annotation
Read anout hashing and how a hashcode is generated

