Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:]

```javascript
iterable.map(x, fn, [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
[...iterable.map(x, v => v * 2)];
// [2, 4, 6, 8]
```

### references

- [Array.prototype.map(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [iterable_filter: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Data.List.map(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)

[:running:]: https://npm.runkit.com/@extra-iterable/map
[:vhs:]: https://asciinema.org/a/1QdC9RRGnNEw4fM1yb3uHoQqp
[:package:]: https://www.npmjs.com/package/@extra-iterable/map
[:moon:]: https://www.npmjs.com/package/@extra-iterable/map.min
