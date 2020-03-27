Keeps values which pass a test.
> Alternatives: [default], [update].

```javascript
array.filter$(x, fn, [ths]);
// x:   an array (updated)
// fn:  test function (v, i, x)
// ths: this argument
// --> x
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.filter$(x, v => v % 2 === 0);
// [2, 4]

x;
// [2, 4]
```

### references

- [Array.prototype.filter(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [Data.List.filter(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)

[default]: https://github.com/nodef/extra-array/wiki/filter
[update]: https://github.com/nodef/extra-array/wiki/filter$
