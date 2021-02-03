List all index-value pairs.

> Similar: [keys], [values], [entries].

<br>

```javascript
function entries(x)
// x: an iterable
```

```javascript
const xiterable = require('extra-iterable');

var x = ["A", "B", "C"];
[...xiterable.entries(x)];
// → [[0, "A"], [1, "B"], [2, "C"]]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)


[values]: https://github.com/nodef/extra-iterable/wiki/values
[entries]: https://github.com/nodef/extra-iterable/wiki/entries
[keys]: https://github.com/nodef/extra-iterable/wiki/keys
