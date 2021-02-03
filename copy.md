Copy part of iterable to another.

> Alternatives: [copy], [copyWithin].<br>
> Similar: [copy], [fill].

<br>

```javascript
function copy(x, y, j, i, I)
// x: target iterable
// y: source iterable
// j: write index [0]
// i: read start index [0]
// I: read end index [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
var y = [10, 20, 30];
[...xiterable.copy(x, y)];
// → [10, 20, 30, 4, 5]

[...xiterable.copy(x, y, 1)];
// → [1, 10, 20, 30, 5]

[...xiterable.copy(x, y, 1, 1)];
// → [1, 20, 30, 4, 5]

[...xiterable.copy(x, y, 1, 1, 2)];
// → [1, 20, 3, 4, 5]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [Collections.copy: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#xiterable.copy(java.util.List,%20java.util.List))


[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
