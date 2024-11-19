 Doubly Linked List in Data Structures:

**Project Overview::**__
This project implements a Doubly Linked List data structure in C++. It is a type of linked list where each node contains two pointers: one pointing to the next node and the other pointing to the previous node. This allows traversal in both directions, which is more efficient for certain operations compared to a singly linked list.

**Key Features::**
Two-way Traversal: Each node stores references to both its next and previous nodes, enabling efficient forward and backward traversal.
Dynamic Size: Unlike arrays, a doubly linked list can grow and shrink dynamically by adding or removing nodes at various positions.
Operations Supported:
Insertion at the head, tail, and specific positions.
Deletion of nodes at specific positions (head, tail, or after a target node).
Searching for elements.
Displaying the list.
Technologies Used
**Programming Language**: C++
Libraries: Standard C++ library for input/output operations.
Advantages of a Doubly Linked List
Efficient Insertions/Deletions: Insertions and deletions can be done in constant time at both ends or at any given position, unlike arrays, where shifting elements is necessary.
Bidirectional Traversal: It is easy to traverse the list in both forward and backward directions.* 1. ****
**Core Functions::**
insert(): Adds a new node with a given value at the tail of the list.
addAtHead(): Adds a new node with a given value at the head of the list.
insertAtTail(): Adds a node at the end of the list.
addBefore(): Inserts a new node before a node with a specified value.
addAfter(): Inserts a new node after a node with a specified value.
deleteAtHead(): Removes the node at the head of the list.
deleteAtTail(): Removes the node at the tail of the list.
deleteAfter(): Deletes the node immediately following a node with a given value.
search(): Finds and returns the node containing a specific value.
deleteAtPosition(): Deletes a node at a specified position in the list.
getLength(): Returns the length of the list.
Project Implementation Details
The implementation is based on the Node class, which contains:

info: Stores the value of the node.
next: Pointer to the next node in the list.
prev: Pointer to the previous node in the list.
The DoublyLinkedList class provides an interface to manage the list, which includes functions to add, delete, and search for elements.

**Code Structure::**
The Node class defines the structure of each node, with a constructor to initialize values and pointers to null by default.
The DoublyLinkedList class implements all the required operations, ensuring the list is correctly maintained after each insertion or deletion.
**Contributors::**
No.