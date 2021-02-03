Copy part of iterable within.

> Alternatives: [copy], [copyWithin].<br>
> Similar: [copy], [fill].

<br>

```javascript
function copyWithin(x, j, i, I)
// x: an iterable
// j: write index [0]
// i: read start index [0]
// I: read end index [END]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.copyWithin(x, 3)];
// → [1, 2, 3, 1, 2]

[...xiterable.copyWithin(x, 3, 1)];
// → [1, 2, 3, 2, 3]

[...xiterable.copyWithin(x, 3, 1, 2)];
// → [1, 2, 3, 2, 5]
```

<br>
<br>


## References

- [Array.prototype.copyWithin: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/copyWithin)
- [immutable-prototype: @azu](https://github.com/azu/immutable-prototype)


[copyWithin]: https://github.com/nodef/extra-iterable/wiki/copyWithin
[fill]: https://github.com/nodef/extra-iterable/wiki/fill
[copy]: https://github.com/nodef/extra-iterable/wiki/copy
