Remove or replaces existing values.

<br>

```javascript
function splice(x, i, n, ...vs)
// x:  an iterable
// i:  remove index [0]
// n:  number of values to remove [rest]
// vs: values to insert
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.splice(x, 2)];
// → [1, 2]

[...xiterable.splice(x, 2, 2)];
// → [1, 2, 5]

[...xiterable.splice(x, 2, 2, 30, 40)];
// → [1, 2, 30, 40, 5]
```

<br>
<br>


## References

- [Array.prototype.splice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)
