# Usage

The module contains a traverser function that extend the Array.prototype, so it will be available directly on your array.

`let iter = [1,2,3,4].traverser()`

The traverser functions return an iterator-object that contains the functions **_next_** and **_prev_**, and the boolean properties _atStart_ and _atEnd_.

`iter.next() // 1`

`iter.next() // 2`

`iter.prev() // 2` 

`iter.prev() // 1`

When calling next you will iterate to the next slot, but return the value of the slot you iterated from. This means that you are in the first slot when instantiating the iterator, but you will have to iterate to the next slot to recive the value from the first slot. This also means that if you change direction, the new value will be the same as the one you just recently recieved, as shown in the snippets above.

### Improved usage

In order to skip seeing the same value twice, when changing between comming and recent values, you should create a wrapper function that performs the extra steps needed, in order for a smoother transition.


**1. Create a boolean for tracking wich direction you are currently iterating trough.**

`let forward = iter.atStart`

**2. Create the new next() function for smoother traversal**

``` 

function next() {

    if(!iter.atEnd) {
       if(!forward) {
           iter.next()
           forward = true
       }
       
       //This is where you call next to recieve the value

       console.log(iter.next())
   }
 }
```
**3. Create the new prev() function for smoother traversal**
```

function prev() {
   if(!iter.atStart) {
       if(forward ) {
           iter.prev()
           forward = false
       }
       
       //Instead of logging the value, example of other usage

       document.querySelector('#someElement').textContent = iter.prev()
   }
 }
```







