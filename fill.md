Fill with given value.

> Similar: [copy], [fill].

<br>

```javascript
function fill(x, v, i, I)
// x: an iterable
// v: value
// i: start index [0]
// I: end index [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...xiterable.fill(x, 2)];
// → [2, 2, 2, 2]

[...xiterable.fill(x, 2, 1)];
// → [1, 2, 2, 2]

[...xiterable.fill(x, 2, 1, 3)];
// → [1, 2, 2, 4]
```

<br>
<br>


## References

- [Array.prototype.fill: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)


[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
