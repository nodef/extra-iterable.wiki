Finds all values passing a test. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
iterable.findAll(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4, 5];
[...iterable.findAll(x, v => v % 2 === 1)];
// [ 1, 3, 5 ]

[...iterable.findAll(x, v => v % 2 === 0)];
// [ 2, 4 ]
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [iterable_filter: PHP](https://www.php.net/manual/en/function.iterable-filter.php)

[map]: https://github.com/nodef/extra-iterable/wiki/map
[filter]: https://github.com/nodef/extra-iterable/wiki/filter
[reduce]: https://github.com/nodef/extra-iterable/wiki/reduce
[accumulate]: https://github.com/nodef/extra-iterable/wiki/accumulate
[:running:]: https://npm.runkit.com/@extra-iterable/find-all
[:package:]: https://www.npmjs.com/package/@extra-iterable/find-all
[:moon:]: https://www.npmjs.com/package/@extra-iterable/find-all.min
[:ledger:]: https://unpkg.com/@extra-iterable/find-all/
[find]: https://github.com/nodef/extra-iterable/wiki/find
[findRight]: https://github.com/nodef/extra-iterable/wiki/findRight
[findAll]: https://github.com/nodef/extra-iterable/wiki/findAll
[search]: https://github.com/nodef/extra-iterable/wiki/search
[scan]: https://github.com/nodef/extra-iterable/wiki/scan
[:vhs:]: https://asciinema.org/a/339746
