Keep last n values only.

> Alternatives: [take], [takeRight], [takeWhile], [takeWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
function takeRight(x, n)
// x: an iterable
// n: number of values [1]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.takeRight(x, 2)];
// → [4, 5]

[...xiterable.takeRight(x, 3)];
// → [3, 4, 5]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[takeWhile]: https://github.com/nodef/extra-iterable/wiki/takeWhile
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[takeRight]: https://github.com/nodef/extra-iterable/wiki/takeRight
[takeWhileRight]: https://github.com/nodef/extra-iterable/wiki/takeWhileRight
[take]: https://github.com/nodef/extra-iterable/wiki/take
