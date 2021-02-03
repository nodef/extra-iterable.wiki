Reduce values of iterable to a single value.

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function reduce(x, fr, acc?)
// x:   an iterable
// fr:  reduce function (acc, v, i, x)
// acc: initial value
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4];
xiterable.reduce(x, (acc, v) => acc+v);
// → 10

xiterable.reduce(x, (acc, v) => acc+v, 100);
// → 110
```

<br>
<br>


## References

- [Data.List.reduce: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:reduce)
- [Array.prototype.reduce: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)
- [reduce: PHP](https://www.php.net/manual/en/function.reduce.php)


[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[map]: https://github.com/nodef/extra-iterable/wiki/map
