Keep the values which pass a test.

> Alternatives: [filter], [filterAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function filter(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.filter(x, v => v % 2 === 1)];
// → [1, 3, 5]

[...xiterable.filter(x, v => v % 2 === 0)];
// → [2, 4]
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [filter: PHP](https://www.php.net/manual/en/function.filter.php)


[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[filterAt]: https://github.com/nodef/extra-iterable/wiki/filterAt
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[map]: https://github.com/nodef/extra-iterable/wiki/map
