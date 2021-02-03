Call a function for each value.

<br>

```javascript
function forEach(x, fp)
// x:  an iterable
// fp: process function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.forEach(x, v => console.xiterable.log(v));
// → 1
// → 2
// → -3
// → -4
```

<br>
<br>


## References

- [Array.prototype.forEach: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
- [array_walk: PHP](https://www.php.net/manual/en/function.array-walk.php)
