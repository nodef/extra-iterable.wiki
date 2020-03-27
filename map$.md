Updates values based on map function.
> Alternatives: [default], [update].

```javascript
iterable.map$(x, fn, [ths]);
// x:   an iterable (updated)
// fn:  map function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.map$(x, v => v * 2);
// [2, 4, 6, 8]

x;
// [2, 4, 6, 8]
```

### references

- [iterable.prototype.map(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/iterable/map)
- [iterable_filter: PHP](https://www.php.net/manual/en/function.iterable-reduce.php)
- [Data.List.map(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:map)

[default]: https://github.com/nodef/extra-iterable/wiki/map
[update]: https://github.com/nodef/extra-iterable/wiki/map$
