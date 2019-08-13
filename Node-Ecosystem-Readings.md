## Node
> As an asynchronous event driven JavaScript runtime, Node is designed to build scalable network applications.

`node` is used to execute JavaScript files, or a JS REPL if used without an argument

`process.argv` displays all command line tokens

imports modules using CommonJS syntax: `require(./file.js)`

`fs` module -- file system functions for working with files and directories

`http` module -- functionality for running HTTP servers and making HTTP requests

## ES6
### Arrow functions and let keyword
    let square = x => x * x;
    let add = (a, b) => a + b;
    let pi = () => 3.1415;

    console.log(square(5)); // 25
    console.log(add(3, 4)); // 7
    console.log(pi()); // 3.1415

### Block scopes
    var x = 0;
    // i is not accessible outside block
    for (let i = 0; i < 10; i++) {
      // x is still accessible
      x += 10;
    }

### Classes and inheritance
new keywords: `class`, `constructor`, `extends`, `super` and `get`

### Default parameters
    function sayMsg(msg='This is a default message.') {
      console.log(msg);
    }

### Destructured assignment
    let [one, two] = [1, 2];
    let {three, four} = {three: 3, four:  4};

### Generators
    function* range(start, end, step) {
      while (start < end) {
        yield start;
        start += step;
      }
    }

### Iterators
    for (let v of arr) {
      sum += v;
    }

### Maps
Maps can use any value as key besides strings but objects can’t.

### Promises

### Rest parameters
    function format(str, ...args) {
      return str.replace(/\{\s*(\d+)\s*\}/g, function(m, n) {
        return args[n];
      });
    }

### Sets
    let x = new Set([1, 2, 3, 4, 4, 4, 5]);

### Spread operator
    let nums = [5, 4];
    console.log(add(...nums));

### Template Literals
    let person = {name: 'John Smith'};
    let tpl = `My name is ${person.name}.`;

## Test-Driven Development (TDD)
* It forces one to think.
* It makes debugging easier.
* It makes coding more fun.

Red -> Green -> Refactor