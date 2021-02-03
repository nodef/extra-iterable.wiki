Append values from iterables.

> Similar: [concat], [join].

<br>

```javascript
function concat(...xs)
// xs: iterables
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2];
var y = [3, 4];
[...xiterable.concat(x, y)];
// → [1, 2, 3, 4]

[...xiterable.concat(x, y, y)];
// → [1, 2, 3, 4, 3, 4]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)


[join]: https://github.com/nodef/extra-iterable/wiki/join
[concat]: https://github.com/nodef/extra-iterable/wiki/concat
