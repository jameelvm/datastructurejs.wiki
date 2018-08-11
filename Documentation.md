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