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