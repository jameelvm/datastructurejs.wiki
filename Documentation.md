# Javascript library for using common computer science data structures

## How to use?
You don't need to explictly create instance of the each datastructure class , instead just call like below. 

 `var stackObj = Stack();`

        stackObj.push(1).push(2);

        stackObj.push(3);
 
 ## Stack
 ### Methods 
**Some methods support chaining.For example push(1).push(2) to push multiple elements.**

`push(item) //Add a new item in to the stack(chainable).`

`pop()//removes the top item from the stack(chainable).`

`peek()//returns the top element from the stack`

`clear()//removes all the elements from the stack`

`isEmpty()//to check whether the stack is empty or not`

`size()//return number of elements in the stack`


 ## Queue
`enqueue(element) //Add a new item to the back of the queue(chainable)`

`dequeue()//Removes first element from the queue(chainable)`

`front() //Returns first element from the queue`

`isEmpty()//to check whether the queue is empty or not`

`size()//return number of elements in the queue`

 ## PriorityQueue
`enqueue(element,priority) //Add a new item to the back of the queue based on the priority(chainable)`

`dequeue()//Removes first element from the queue(chainable)`

`front() //Returns first element from the queue`

`isEmpty()//to check whether the queue is empty or not`

`size()//return number of elements in the queue`

 ## LinkedList

`append(element)` //Add a new item at the end

`removeAt(position)` //remove item based on the position

`size()` //length of the list

`insert(position,element)` //insert element to a specified position

`indexOf(element)` //return position or index of the element

`remove(element)` //remove by element value

`isEmpty()` //to check whether the list is empty or not


`getHead()` //to return the get head node from the list

`toString()` //string with all the elements appended

# **Doubly Linked List**
`append(element)` //Add a new item at the end

`removeAt(position)` //remove item based on the position

`size()` //length of the list

`insert(position,element)` //insert element to a specified position

`indexOf(element)` //return position or index of the element

`remove(element)` //remove by element value

`isEmpty()` //to check whether the list is empty or not


`getHead()` //to return the  head node from the list

`getTail()` //to return the tail node from the list

`toString()` //string with all the elements appended

# **Circular Linked List**

`insert(position,element)` //insert element to a specified position

`removeAt(position)` //remove item based on the position

`indexOf(element)` //return position or index of the element

`remove(element)` //remove by element value

`size()` //length of the list

`isEmpty()` //to check whether the list is empty or not

`getHead()` //to return the  head node from the list

`getTail()` //to return the tail node from the list

`toString()` //string with all the elements appended

# **Set**

`add(value)` //to add new value in to the set without duplicate

`union(otherSet)` //to get union from two sets

`intersection(otherSet)` //This means that x (the element) exists in Set A and x exists in Set B

`difference(otherSet)` //This means that x (the element) exists in Set A and x does not exist in Set B

`subset(otherSet)` //This means that for every x (element) that exists in Set A it also needs to exist in Set B

`remove(value)` //to remove a value from the set

`has(value)` //to check the set has this value

`clear()` //to clear the set

`size()` //to get number of values in the set

`values()` //to get all the values in the set
