As the size of collections grows, they can develop noticeable performance issues. And it turns out that the [proper selection of collection types](https://www.researchgate.net/publication/313820944_Empirical_Study_of_Usage_and_Performance_of_Java_Collections) and associated collection design can also substantially affect performance.

The ever-increasing amount of data [available to developers](https://www.waveapps.com/freelancing/full-stack-developer-resources) and applications led Java to introduce new ways to process collections to increase overall performance. In Java 8, released in 2014, Java introduced Streams - new functionality whose purpose was to simplify and increase the speed of bulk object processing. Since their introduction, Streams have [had numerous improvements](https://www.baeldung.com/java-8-streams-introduction).

It is essential to understand that streams are not themselves data structures. Instead, as Java explains it, streams are "Classes that support functional-style operations on streams of elements, such as map-reduced transformations on collections."

Streams use pipelines of methods to process data received from a data source such as a collection. Every stream method is either an intermediate method (methods that return new streams that can be further processed) or a terminal method (after which no additional stream processing is possible). Intermediate methods in the pipeline are lazy; that is, they are evaluated only when necessary.

Both parallel and [sequential execution options](https://www.geeksforgeeks.org/what-is-java-parallel-streams/) exist for streams. Streams are sequential by default.

![Sequential vs parallel Stream](https://user-images.githubusercontent.com/6400110/187201883-b7e371b4-5352-4b82-a876-53a644589e91.jpeg)

**Applying parallel processing to improve performance**

Processing large collections in Java can be cumbersome. While Streams simplified dealing with large collections and coding operations on large collections, it was not always a guarantee of improved performance; indeed, programmers frequently found that using Streams [actually slowed processing](https://blogs.oracle.com/javamagazine/post/java-parallel-streams-performance-benchmark).

As is well known with respect to websites, in particular, users will only allow a matter of seconds for loads before they move on out of frustration. So to provide the best possible customer experience and [maintain the developer’s reputation](https://www.getweave.com/reputation-management/) for offering quality products, developers must consider how to optimize processing efforts for large data collections. And while parallel processing cannot guarantee improved speeds, it is a promising place to start.

Parallel processing, i.e., breaking the processing task into smaller chunks and running them simultaneously, offers one way to reduce the processing overhead when dealing with large collections. But even parallel stream processing [can lead to decreased performance](https://www.infoq.com/presentations/parallel-java-se-8/), even if it is simpler to code. In essence, the overhead associated with managing multiple threads can offset the benefits of running threads in parallel.

Because collections are not thread-safe, parallel processing can result in thread interference or memory inconsistency errors (when parallel threads do not see changes made in other threads and therefore have differing views of the same data). The Collections Framework attempts to prevent thread inconsistencies during parallel processing using synchronization wrappers. While the wrapper can make a collection thread-safe, allowing for more efficient parallel processing, it can have undesirable effects. Specifically, synchronization can cause thread contention, which can result in threads executing more slowly or ceasing execution.

Java has a native parallel processing function for collections: Collection.parallelstream. One significant difference between the default sequential stream processing and parallel processing is that the order of execution and output, which is always the same when processing sequentially, can vary from execution to execution when using parallel processing.

As a result, parallel processing is particularly effective in situations where processing order does not affect the final output. However, in situations where the state of one thread can affect the state of another, parallel processing can create problems.

Consider a simple example where we create a list of current accounts receivables for a list of 1000 customers. We want to determine how many of those customers have receivables in excess of $25,000. We can perform this check either sequentially or in parallel with differing processing speeds.

To set the example up for parallel processing, we will use the


Code execution [demonstrates that parallel processing](https://www.tutorialspoint.com/compile_java_online.php) may lead to performance improvements when processing data collections:

![Performance](https://user-images.githubusercontent.com/6400110/187203552-e5a6a385-111e-44b5-abc6-1ba6f6ac0a60.jpeg)

Note, however, that each time you execute the code, you will obtain different results. In some instances, sequential processing will still outperform parallel processing.

![1figure-5-1661263465544](https://user-images.githubusercontent.com/6400110/187203701-7a5e7ddb-4341-4385-93af-5d76d6c98d6a.jpeg)

In this example, we used Java’s native processes for splitting the data and assigning threads.

Unfortunately, Java’s native parallel processing efforts are not always faster in every situation than sequential processing, and indeed, they are frequently slower.

As one example, parallel processing is not useful when dealing with linked lists. Whereas data sources like ArrayLists are simple to split for parallel processing, the same is not true of LinkedLists. TreeMaps and HashSets lie somewhere in between.

One method for making decisions about whether to utilize parallel processing is [Oracle’s NQ model](https://developer.ibm.com/articles/j-java-streams-5-brian-goetz/). In the NQ model, N represents the number of data elements to be processed. Q, in turn, is the amount of computation required per data element. In the NQ model, you calculate the product of N and Q, with higher numbers indicating higher possibilities that parallel processing will lead to performance improvements.

When using the NQ model, there is an inverse relationship between N and Q. That is, the higher amount of computing required per element, the smaller the data set can be for parallel processing to have benefits. A rule of thumb is that for low computational requirements, a minimum data set of 10,000 is the baseline for using parallel processing.

Although beyond the scope of this article, there are more advanced methods for optimizing parallel processing in Java collections. For example, advanced developers can adjust the partitioning of data elements in the collection to maximize parallel processing performance. There are also [third-party add-ons and replacements for the JCF](https://www.infoq.com/articles/Refactoring-to-Eclipse-Collections/) that can improve performance. But beginners and intermediate developers, however, should focus on understanding which operations will benefit from Java’s native parallel processing features for data collections.

