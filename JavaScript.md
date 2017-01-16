# How to set default value?
### BEST

```javascript
 function foo(a, b)
 {
   a = typeof a !== 'undefined' ? a : 42;
   b = typeof b !== 'undefined' ? b : 'default_b';
 }
```

### COMMON, BUT NOT BEST
```javascript
function read_file(file, delete_after) {
    delete_after = delete_after || "my default here";
    //rest of code
}
```

> This approach does not work if you want to pass in a _falsey_ value i.e. **false, null, undefined, 0** or **""**

> [Answer](http://stackoverflow.com/questions/894860/set-a-default-parameter-value-for-a-javascript-function)

###About memory in JavaScript. Messages(Event) queue(s), event loop, stack heap;
###MemoryLeaks

[https://developer.mozilla.org/en/docs/Web/JavaScript/EventLoop](https://developer.mozilla.org/en/docs/Web/JavaScript/EventLoop)

[http://javascript.info/tutorial/memory-leaks](http://javascript.info/tutorial/memory-leaks)

[https://danmartensen.svbtle.com/events-concurrency-and-javascript](https://danmartensen.svbtle.com/events-concurrency-and-javascript)

### What is event bubbling and capturing?
[http://stackoverflow.com/questions/4616694/what-is-event-bubbling-and-capturing](http://stackoverflow.com/questions/4616694/what-is-event-bubbling-and-capturing)

[http://www.quirksmode.org/js/events_order.html](http://www.quirksmode.org/js/events_order.html)

### Difference between function Declaration and Expression.
```javascript
expression(); // expression is undefined because of hoisting
myFunc(); //will run ok.

var expression = function(){
...
}

function myFunc(){
...
}
```

### How to make private properties in object?<br\>
```javascript
function winClass (posX, posY, w, h) {
  var x = posX || 0;
  var y = posY || 0;
  var width = w || 0;
  var height = h || 0;

  this.getX = function() {return(x);}
  this.setX = function(newX) {x = newX;}
}

var win1 = new winClass (10, 10, 100, 100);
alert(win1.getX());   // alerts 10
```

### How to create modules is JS?<br\)
[http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html)

### What closures are? Give good examples:
[http://stackoverflow.com/questions/111102/how-do-javascript-closures-work?rq=1](http://stackoverflow.com/questions/111102/how-do-javascript-closures-work?rq=1)