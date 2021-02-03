Discard last n values only.

> Alternatives: [drop], [dropRight], [dropWhile], [dropWhileRight].<br>
> Similar: [take], [drop].

<br>

```javascript
function dropRight(x, n)
// x: an iterable
// n: number of values [1]
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.dropRight(x, 2)];
// → [1, 2, 3]

[...xiterable.dropRight(x, 3)];
// → [1, 2]
```

<br>
<br>


## References

- [Data.List.drop: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:drop)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)


[dropWhile]: https://github.com/nodef/extra-iterable/wiki/dropWhile
[take]: https://github.com/nodef/extra-iterable/wiki/take
[dropRight]: https://github.com/nodef/extra-iterable/wiki/dropRight
[dropWhileRight]: https://github.com/nodef/extra-iterable/wiki/dropWhileRight
[drop]: https://github.com/nodef/extra-iterable/wiki/drop
