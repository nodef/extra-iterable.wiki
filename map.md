Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [map], [filter], [reject], [reduce], [accumulate].

<br>

```javascript
iterable.map(x, fm);
// x:  an iterable
// fm: map function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
[...iterable.map(x, v => v * 2)];
// [ 2, 4, 6, 8 ]
```

<br>
<br>


## References

- [Data.List.map: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)
- [Array.prototype.map: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [array_map: PHP](https://www.php.net/manual/en/function.array-map.php)

[:running:]: https://npm.runkit.com/@extra-iterable/map
[:package:]: https://www.npmjs.com/package/@extra-iterable/map
[:moon:]: https://www.npmjs.com/package/@extra-iterable/map.min
[:ledger:]: https://unpkg.com/@extra-iterable/map/
[map]: https://github.com/nodef/extra-iterable/wiki/map
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[reject]: https://github.com/nodef/extra-iterable/wiki/reject
[:vhs:]: https://asciinema.org/a/339791
