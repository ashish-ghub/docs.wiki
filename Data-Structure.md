
**dsa-interviews-java**
 https://www.scaler.com/topics/course/dsa-beginners-java/

[**must go once**] https://www.scaler.com/topics/course/dsa-interviews-java/video/539/ 

[**DSA Blog**] https://www.scaler.com/topics/data-structures/


**trie-data-structure**
https://www.scaler.com/topics/data-structures/trie-data-structure/

### LinkedList:( Java implementation java.util.LinkedList)

https://www.geeksforgeeks.org/what-is-linked-list

**Advantages of Linked Lists over arrays:**
- Dynamic Array.
- Ease of Insertion/Deletion.

**Drawbacks of Linked Lists:**
- Random access is not allowed. We have to access elements sequentially starting from the first node(head node).
So we cannot do a binary search with linked lists efficiently with its default implementation. 
- Extra memory space for a pointer is required with each element of the list. 
- Not cache friendly. Since array elements are contiguous locations, there is locality of reference which is not there in case of linked lists.

**Types of Linked Lists:**
1) Simple Linked List – In this type of linked list, one can move or traverse the linked list in only one direction
2) Doubly Linked List – In this type of linked list, one can move or traverse the linked list in both directions (Forward and Backward)
3) Circular Linked List – In this type of linked list, the last node of the linked list contains the link of the first/head node of the linked list in its next pointer and the first/head node contains the link of the last node of the linked list in its prev pointer


Java Collection on LinkedList
a) java.util.LinkedList (doubly linkedlist)
b) LinkedHashMap : Hash table and linked list implementation of the Map interface, with predictable iteration order.
c) LinkedHashSet via LinkedHashMap it uses it (main implementation is there in LinkedList & LinkedHashMap)

https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html

source code java util:
- https://hg.openjdk.java.net/jdk8/jdk8/jdk/file/687fd7c7986d/src/share/classes/java/util/LinkedList.java 
- https://hg.openjdk.java.net/jdk8/jdk8/jdk/file/687fd7c7986d/src/share/classes/java/util/LinkedHashMap.java


## Queue:

- https://www.geeksforgeeks.org/queue-set-1introduction-and-array-implementation/


![queue_working](https://media.geeksforgeeks.org/wp-content/uploads/20220816162225/Queue.png)


- Circular Queue

  https://www.geeksforgeeks.org/circular-queue-set-2-circular-linked-list-implementation/?ref=rp

- Deque
  
  https://www.geeksforgeeks.org/implement-stack-queue-using-deque/?ref=lbp



## Binary Tree

[Binary Tree Algorithms for Technical Interviews - Full Course youtube](https://www.youtube.com/watch?v=fAAZixBzIAI)
- introduction 

https://www.geeksforgeeks.org/introduction-to-binary-tree-data-structure-and-algorithm-tutorials/

- Binary properties 

 https://www.geeksforgeeks.org/binary-tree-set-2-properties/?ref=lbp

- Types of Binary tree

https://www.geeksforgeeks.org/binary-tree-set-3-types-of-binary-tree/?ref=lbp

- Binary tree diameter 

https://www.geeksforgeeks.org/diameter-of-a-binary-tree/?ref=lbp

## Graph
[Video: Graph Algorithms for Technical Interviews - Full Course Youtube](https://www.youtube.com/watch?v=tWVWeAqZ0WU&t=15s)

[Article: BFS](https://www.geeksforgeeks.org/breadth-first-search-or-bfs-for-a-graph/)