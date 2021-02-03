Gives a function that iterates over values. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [callable], [fromCall].

<br>

```javascript
iterable.callable(x);
// x: an iterable
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 4];
var f = iterable.callable(x);

for(var i=0; i<8; i++)
  console.log(f());
// 1
// 2
// 3
// 4
// undefined
// undefined
// undefined
// undefined
```

<br>
<br>


## References

- [Math.random: MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random)

[:running:]: https://npm.runkit.com/@extra-iterable/callable
[:package:]: https://www.npmjs.com/package/@extra-iterable/callable
[:moon:]: https://www.npmjs.com/package/@extra-iterable/callable.min
[:ledger:]: https://unpkg.com/@extra-iterable/callable/
[:vhs:]: https://asciinema.org/a/345810
