Keep values from right, while a test passes.

> Alternatives: [take], [takeRight], [takeWhile], [takeWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
function takeWhileRight(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.takeWhileRight(x, v => v >= 3)];
// → [3, 4, 5]

[...xiterable.takeWhileRight(x, v => v >= 4)];
// → [4, 5]
```

<br>
<br>


## References

- [Data.List.takeWhile: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:takeWhile)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[takeWhile]: https://github.com/nodef/extra-iterable/wiki/takeWhile
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
[takeRight]: https://github.com/nodef/extra-iterable/wiki/takeRight
[takeWhileRight]: https://github.com/nodef/extra-iterable/wiki/takeWhileRight
[take]: https://github.com/nodef/extra-iterable/wiki/take
