Estimate new values between existing ones.

> Similar: [interleave], [intermix], [interpolate], [intersperse].

<br>

```javascript
function interpolate(x, fc)
// x:  an iterable
// fc: combine function (a, b)
```

```javascript
const xiterable = require('extra-iterable');

var x = [1, 2, 3];
[...xiterable.interpolate(x, (a, b) => (a + b)/2)];
// → [1, 1.5, 2, 2.5, 3]
```

[interleave]: https://github.com/nodef/extra-iterable/wiki/interleave
[intermix]: https://github.com/nodef/extra-iterable/wiki/intermix
[intersperse]: https://github.com/nodef/extra-iterable/wiki/intersperse
[interpolate]: https://github.com/nodef/extra-iterable/wiki/interpolate
