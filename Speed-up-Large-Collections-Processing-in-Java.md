**Key Takeaways**
* High performance is crucial for the adoption of applications and can be negatively impacted by processing large or disparate data sets.
* Java developers must know how to use built-in features like collections to optimize data processing and performance.
* Java collections and java streams are two fundamental tools for improving application performance.
* Developers should consider how various parallel stream processing approaches can affect app performance.
* Applying the right parallel stream processing strategy to collections can be the difference between increased adoption and loss of customers.

Programming today involves working with large data sets, often including many different types of data. Manipulating these data sets can be a complex and frustrating task. To ease the programmer’s job, Java introduced the Java Collections Framework collections in 1998.

This article discusses the purpose behind the Java Collections Framework, how Java collections work, and how developers and programmers can use Java collections to their best advantage.

**What is a Java collection?**

Although it has passed the venerable age of 25, Java remains one of the most popular programming languages today. Over 1,000,000 websites use Java in some form, and [more than a third](https://www.statista.com/statistics/793628/worldwide-developer-survey-most-used-languages/) of software developers have Java in their toolbox.

Throughout its life, Java has undergone substantial evolution. One early advancement came in 1998 when Java introduced the Collection Framework (JCF), which simplified working with Java objects. The JCF provided a standardized interface and common methods for collections, reduced programming effort, and increased the speed of Java programs.

Understanding the distinction between Java collections and the Java Collections Framework is essential. Java collections are simply data structures representing a group of Java objects. Developers can work with collections in much the same way they work with other data types, performing common tasks such as searches or manipulating the collection's contents.

An example of a collection in Java is the Set Collection interface (java.util.Set). A Set is a collection that does not allow for duplicate elements and does not store elements in any particular order. The Set interface inherits its methods from Collection (java.util.Collection) and contains only those methods.

In addition to sets, there are queues (java.util.Queue) and maps (java.util.Map). Maps are not collections in the truest sense as they [don’t extend collection interfaces](https://howtodoinjava.com/interview-questions/useful-java-collection-interview-questions/), but developers can manipulate Maps as if they are collections. Sets, Queues, Lists, and Maps each have descendants, such as sorted sets (java.util.SortedSet) and navigable maps (java.util.NavigableMap).

In working with collections, developers need to be familiar with and understand some specific collections-related terminology:

* **Modifiable vs. unmodifiable**: As these terms suggest on their face, different collections may or may not support modification operations.
* **Mutable vs. immutable**: Immutable collections cannot be modified after creation. While there are situations where unmodifiable collections may still change due to access by other code, immutable collections prevent such changes. Collections that can guarantee that no changes are visible with the Collection objects are immutable, whereas unmodifiable collections are collections that do not allow modification operations such as ‘add’ or ‘clear.’
* **Fixed-size vs. variable size**: These terms refer only to the size of the collection and make no indication as to whether the collection is modifiable or mutable.
* **Random access vs. sequential access**: If a collection allows for the indexing of individual elements, it is random access. In sequential access collections, you must progress through all prior elements to reach a given element. Sequential access collections can be easier to extend but take more time to search.

Beginning programmers may find it difficult to grasp the difference between unmodifiable and immutable collections. Unmodifiable collections are not necessarily immutable. Indeed, unmodifiable collections are often wrappers around a modifiable collection that other code can still access and modify. Other code may actually be able to modify the underlying collection. It will take some time working with collections to gain a degree of comfort with unmodifiable and immutable collections.

As an example, consider creating a modifiable list of the top five cryptocurrencies by market capitalization. You can create an unmodifiable version of the underlying modifiable list using the java.util.Collections.unmodifiableList() method. You can still modify the underlying list, which will appear in the unmodifiable list. But you cannot directly modify the unmodifiable version.

**How do collections relate to the Java Collections Framework?**

Prior to the introduction of the JCF, developers could group objects using several special classes, namely the array, the vector, and the hashtable classes. Unfortunately, these classes had significant limitations. In addition to lacking a common interface, they were difficult to extend.

The JCF provided an overarching common architecture for working with collections. The Collections Interface contains several different components, including:

* **Common interfaces**: representations of the primary collection types, including sets, lists, and maps
* **Implementations**: specific implementations of the collection interfaces, ranging from general-purpose to special-purpose to abstract; in addition, there are legacy implementations related to the older array, vector, and hashtable classes
* **Algorithms**: static methods for manipulating collections
* **Infrastructure**: underlying support for the various collections interfaces.

The JCF offered developers many benefits compared to the prior object grouping methods. Notably, the JCF made Java programming more efficient by reducing the need for developers to write their own data structures.

But the JCF also fundamentally altered how developers worked with APIs. With a new common language for dealing with different APIs, the JCF made it simpler for developers to learn and design APIs and implement them. In addition, APIs became vastly more interoperable. An example is Eclipse Collections, an open source Java collections library [fully compatible](https://www.infoq.com/news/2022/02/eclipse-collections-11-0-0/) with different Java collections types.

Additional development efficiencies arose because the JCF provided structures that made it much easier to reuse code. As a result, development time decreased, and program quality increased.

The JCF has a defined hierarchy of interfaces. java.util.collection extends the superinterface Iterable. Within Collection there are [numerous descendant interfaces and classes](https://www.scientecheasy.com/2020/09/collection-hierarchy-in-java.html/), as shown below:

![Java collection hierarchy](https://user-images.githubusercontent.com/6400110/187201448-5d889ca7-dd91-4f14-9b28-fa4d3c85ac6c.jpeg)


As noted previously, Sets are unordered groups of unique objects. Lists, on the other hand, are ordered collections that may contain duplicates. While you can add elements at any point in a list, the remainder of the order is maintained.

Queues are collections where elements are added at one end and removed from the other end, i.e., it is a first-in, first-out (FIFO) interface. Deques (double-ended queues) allow for the addition or removal of elements from either end.

**Methods for working with Java collections**
Each interface in the JCF, including java.util.collection, has specific methods available for accessing and manipulating individual elements of the collection. Among the more common methods used in collections are:

* size (): returns the number of elements in a collection
* add (Collection element) / remove (Collection object): as suggested, these methods alter the contents of a collection; note that in the event a collection has duplicates, remove only affects a single instance of the element.
* equals (Collection object): compares an object for equivalence with a collection
* clear (): removes every element from a collection
* Each subinterface may have additional methods as well. For example, although the Set interface includes only the methods from the Collection interface, the List interface has many additional methods based on accessing specific list elements, including:

* get (int index): returns the list element from the specified index location
* set (int index, element): sets the contents of the list element at the specified index location
* remove (int,index): removes the element at the specified index location