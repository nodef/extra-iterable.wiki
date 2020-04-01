Keeps the values which pass a test.

```javascript
iterable.filter(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.filter(x, v => v % 2 === 0)];
// [2, 4]
```

### references

- [Array.prototype.filter(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [iterable_filter: PHP](https://www.php.net/manual/en/function.iterable-filter.php)
- [Data.List.filter(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
