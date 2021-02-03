Finds all values passing a test.

> Alternatives: [find], [findRight], [findAll].<br>
> Similar: [search], [scan], [find].

<br>

```javascript
xiterable.findAll(x, ft);
// x:  an iterable
// ft: test function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...xiterable.findAll(x, v => v % 2 === 1)];
// → [1, 3, 5]

[...xiterable.findAll(x, v => v % 2 === 0)];
// → [2, 4]
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [filter: PHP](https://www.php.net/manual/en/function.filter.php)
