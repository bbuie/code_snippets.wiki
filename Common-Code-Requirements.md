#Table of contents

1. [General](#general)
1. [JavaScript](#javascript)
1. [Angular](#angular)
1. [Node.js](#nodejs)
1. [PHP](#php)

#General

1. Don't confuse
 1. Always think through what future developers will think when seeing your code
 1. Simple code always wins. If it is too confusing, you may have to simplify. 

1. Self documenting code
 1. The general rule is that your code should be human readable. It should read like a book, but a book of code. 
 1. In a perfect world, every line of code should be understandable even without seeing much of its context
   1. This isn't always possible, but to the extent we can, we do
 1. Variables/properties/function argument names should represent what they are (e.g. recommend `var permissionsCommaSeparated = 'string'` not `var p = 'string`
 1. Boolean variables/proerties/function argument should be named as questions (e.g. recommend `var loadingSomething = true` not `var spinner = true`
 1. Function names should describe what they do. (e.g. recommend `function getSomethingSpecific(){}` not `function s(){}`)
   1. Avoid anonymous functions whenever possible. 

1. Don't leave commented code
 - The only reason to leave commented code is if you're only commenting it temporarily
 - If you do leave commented code, leave a comment why and the issue number related to the change

1. Comments in code
 - If you leave a to do comment or other explanation comment in your code, please also leave an issue number

#JavaScript

1. Use `forEach` over `for` to loop through arrays of items (e.g. `arr.forEach(eachItem)`)
 1. Although forEach is less efficient, it is more readable and satisfactory for most use cases
 1. If you absolutely must use for(...){}, make sure to assign the iterated variables first thing withing the for enclosure
  1. For example, `for(...){var item = items[i];)`


#Angular
1. Code organization
  1. Contollers/Directives need to have a setup/init function where all controller variables and any functions that are run immediately are declared. 
    ```
    function setup(){
      vm.someArray = [];
      getSomeData();
    }
    ```

#Node.js

#PHP