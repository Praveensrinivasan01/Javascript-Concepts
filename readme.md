
1. Hoisting:
   Default javascript behaviour to move the variables and functions to the top of their scope.
   var will be hoisted and initialized with the value of undefined
   let and const will be hoisted but not initialized, if we we try to access it before declaration
   They are placed in a TDZ until the start of the scope reached the declartion, It will throw reference error

   Temporal dead zone (TDZ)
   Period of time between the creation of the variable binding in its scope and the actual execution of its declaration.
   It cannot be accessible during this time.

   {
   console.log(b)
   let b=10
   }

   Here b is hoisted and in its own TDZ, It cannot be accessed until actual execution of declaration happens (for example let b=10)
