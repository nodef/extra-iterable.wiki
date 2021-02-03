Find smallest and largest values.

> Similar: [min], [minEntry], [max], [maxEntry], [range], [rangeEntries].

<br>

```javascript
function range(x, fc, fm)
// x:  an iterable
// fc: compare function (a, b)
// fm: map function (v, i, x)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, -3, -4];
xiterable.range(x);
// → [-4, 2]

xiterable.range(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [1, -4]

xiterable.range(x, null, v => Math.abs(v));
// → [1, -4]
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
