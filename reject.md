Discard the values which pass a test.

> Alternatives: [reject], [rejectAt].<br>
> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
function reject(x, ft)
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.reject(x, v => v % 2 === 1)];
// → [2, 4]

[...xiterable.reject(x, v => v % 2 === 0)];
// → [1, 3, 5]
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
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[rejectAt]: https://github.com/nodef/extra-iterable/wiki/rejectAt
[map]: https://github.com/nodef/extra-iterable/wiki/map
