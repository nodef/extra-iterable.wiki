Transform values of an iterable.

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function map(x, fm)
// x:  an iterable
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...xiterable.map(x, v => v * 2)];
// → [2, 4, 6, 8]
```

<br>
<br>


## References

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)


[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[map]: https://github.com/nodef/extra-iterable/wiki/map
