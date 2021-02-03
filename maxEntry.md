Find largest entry.

> Similar: [min], [minEntry], [max], [maxEntry], [range], [rangeEntries].

<br>

```javascript
function maxEntry(x, fc, fm)
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.maxEntry(x);
// → [1, 2]

xiterable.maxEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [3, -4]

xiterable.maxEntry(x, null, v => Math.abs(v));
// → [3, -4]
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)


[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[max]: https://github.com/nodef/extra-iterable/wiki/max
[minEntry]: https://github.com/nodef/extra-iterable/wiki/minEntry
[maxEntry]: https://github.com/nodef/extra-iterable/wiki/maxEntry
[rangeEntries]: https://github.com/nodef/extra-iterable/wiki/rangeEntries
