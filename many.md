Updates values based on map function. [:running:] [:vhs:] [:package:] [:moon:]
> Similar: [isOnce], [isMany], [many].

```javascript
iterable.map(x, fn, [ths]);
// x:   an iterable
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2].values();
[...x, ...x];
// [ 1, 2 ]
// ("x" cant be iterated multiple times)

var x = [1, 2].values();
var y = iterable.many(x);
[...y, ...y];
// [ 1, 2, 1, 2 ]
// ("y" can be)
```

[:running:]: https://npm.runkit.com/@extra-iterable/map
[:vhs:]: https://asciinema.org/a/1QdC9RRGnNEw4fM1yb3uHoQqp
[:package:]: https://www.npmjs.com/package/@extra-iterable/map
[:moon:]: https://www.npmjs.com/package/@extra-iterable/map.min
