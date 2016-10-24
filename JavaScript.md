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

### Scope vs Context

###Bind vs Call vs Apply

### Memory management. Call stack, heap, webApi, event loop, task/callback queue

### Memory leaks