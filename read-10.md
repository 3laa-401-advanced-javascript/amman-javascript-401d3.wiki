# Stacks and Queues

Stack Definition:
 data structure which follows a particular order in which the operations are performed it consists of nodes each node refer to the next Node but it doesn't refer to its previous 

# terminologies in stack 

1. push: which adds an element to the collection in the stack
2. pop: nodes and items that are popped from the stack if the stack is empty it will throw an error 
3. top: is the top of the stack 
4. peek: its the top value in  the stack
5. isEmpty to check if the stack is empty it will return true otherwise false

# concepts of stack
FILO:(First in Last out) means the firs  node you  add to the stack will be the last one to be poped 
LIFO:(last in first out) means the last node you add to the stack will be the first to be poped

# Stack Understanding
the top item in the stack will be the top when you push new node it will be the next top and when you pop a node pop the current top and set the next top as top. next 

> pushing a node to the stack will be always O(1) because it will take the same amount of time no matter how many nodes(n)
you have 

#  Pushing node O(1) steps 
* having a Node that you want to add to the stack
* assign the next property in of the new node reference to the top node
* Node its added to the class but there's you cant make sure that its the first node reference the top to the current node

# Popping a Node steps

>poping a node in the stack its the action of removing the node the top node will be the node below it  before you
try to pop try to use is empty to check if the stack is empty.

* creating a temp variable that will create a reference points the same as top
*  you now need to re-assign top to the value that the next property is referencing.
* clear out the next property in your current temp reference

# Peek O(1)
>check isEmpty before conducting a peek. This will ensure that an exception is not raised

What is a Queue
# terminologies in Queue
Enqueue: Nodes or items that are added to the queue
Dequeue - Nodes or items that are removed from the queue
Front - This is the front/first node of the queue.
Rear - This is the rear/last node of the queue.
Peek - When you peek you will view the value of the front Node in the queue. 
IsEmpty - returns true when queue is empty otherwise returns false.


concepts of Queue
FIFO: This means that the first item in the queue will be the first item out of the queue.
LILO: This means that the last item in the queue will be the last item out of the queue.







