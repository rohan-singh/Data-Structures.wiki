Welcome to the Data-Structures wiki!
### Library to Data Structures in C++
######List ADT :
Operations
- Clear contents from the list, to make it empty.
- Insert an element at the current location
- Append an element at the end of the list
- Remove and return the current element.
- Set the current position to the start of the list
- Set the current position to the end of the list
- Move the current position one step left. No change if already at beginning
- Move the current position one step right. No change if already at end.
- Return: The number of elements in the list
- Return: The position of the current element.
- Set current position.
- Return: The current element. 

Implementation
- [Array List] (https://github.com/rohan-singh/Data-Structures/blob/master/arrayList.cpp).
- [Linked List] (https://github.com/rohan-singh/Data-Structures/blob/master/linkedList.cpp).

######Stack ADT :
Operations
- Push an element onto the top of the stack.
- Pop an element from the top of the stack.
- Return: A copy of the top element.
- Return: The number of elements in the stack

Implementation
- [Array based Stack] (https://github.com/rohan-singh/Data-Structures/blob/master/arrayStack.cpp)
- [Link based Stack] (https://github.com/rohan-singh/Data-Structures/blob/master/linkedStack.cpp)

######Queue ADT :
Operations
- Place an element at the rear of the queue.
- Remove and return element at the front of the queue.
- Return: A copy of the front element. 
- Return: The number of elements in the queue.

Implementation
- [Array based Queue] (https://github.com/rohan-singh/Data-Structures/blob/master/arrayQueue.cpp)
- [Link based Queue] (https://github.com/rohan-singh/Data-Structures/blob/master/linkedQueue.cpp)

######Dictionary ADT : 
Operations
- Insert a record
- Remove and return a record
- Remove and return an arbitrary record from dictionary
- Return: A record matching "k" (NULL if none exists).
- Return the number of records in the dictionary.

######Graph ADT :
Operations
- Initialize a graph of n vertices
- Return: the number of vertices and edges
- Return v’s first neighbour
- Return v’s next neighbour
- Set the weight for an edge
- Delete an edge
- Determine if an edge is in the graph
- Return an edge’s weight
