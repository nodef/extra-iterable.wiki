Find smallest and largest entries.

> Similar: [min], [minEntry], [max], [maxEntry], [range], [rangeEntries].

<br>

```javascript
function rangeEntries(x, fc, fm)
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.rangeEntries(x);
// → [[3, -4], [1, 2]]

xiterable.rangeEntries(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [[0, 1], [3, -4]]

xiterable.rangeEntries(x, null, v => Math.abs(v));
// → [[0, 1], [3, -4]]
```

<br>
<br>


## References

- [range: MATLAB](https://www.mathworks.com/help/stats/range.html)


[max]: https://github.com/nodef/extra-iterable/wiki/max
[range]: https://github.com/nodef/extra-iterable/wiki/range
[min]: https://github.com/nodef/extra-iterable/wiki/min
[minEntry]: https://github.com/nodef/extra-iterable/wiki/minEntry
[maxEntry]: https://github.com/nodef/extra-iterable/wiki/maxEntry
[rangeEntries]: https://github.com/nodef/extra-iterable/wiki/rangeEntries
