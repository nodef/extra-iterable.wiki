Find smallest entry.

> Similar: [min], [minEntry], [max], [maxEntry], [range], [rangeEntries].

<br>

```javascript
function minEntry(x, fc, fm)
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.minEntry(x);
// → [3, -4]

xiterable.minEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [0, 1]

xiterable.minEntry(x, null, v => Math.abs(v));
// → [0, 1]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)


[min]: https://github.com/nodef/extra-iterable/wiki/min
[range]: https://github.com/nodef/extra-iterable/wiki/range
[max]: https://github.com/nodef/extra-iterable/wiki/max
[minEntry]: https://github.com/nodef/extra-iterable/wiki/minEntry
[maxEntry]: https://github.com/nodef/extra-iterable/wiki/maxEntry
[rangeEntries]: https://github.com/nodef/extra-iterable/wiki/rangeEntries
