# Getting started

The module contains a traverser function that extend the Array.prototype, so it will be available directly on your array.

`let iter = [1,2,3,4].traverser()`

The traverser functions return an iterator-object that contains the functions next and prev, and the boolean properties atStart and atEnd.

`iter.next() // 1`

`iter.next() // 2`

`iter.prev() // 2` 

`iter.prev() // 1`

When calling next you will iterate to the next slot, but return the value of the slot you iterated from, so if you change direction the new value will be the same as the one you just recently recieved.


//DOCS


//If you are familliar with list iterators in java, it works mostly the same way.
//Your returnvalue will always be at the previous iteration of where you are actually at

// function prev() {
//   if(!iter.atStart) {
//       if(forward ) {
//           iter.prev()
//           forward = false
//       }
//       h1.textContent = iter.prev()
//   }
// }

// function next() {
    
//   if(!iter.atEnd) {
//       if(!forward) {
//           iter.next()
//           forward = true
//       }
//       h1.textContent = iter.next()
//   }
// }

In order to skip seeing the same value twice, when changing between comming and recent value, you should create a wrapper function that performs the extra steps needed, in order for a smoother transition.

``





