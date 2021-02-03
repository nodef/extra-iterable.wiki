Converts a once iterable to many. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Similar: [isOnce], [isMany], [many].

<br>

```javascript
iterable.many(x, [now]);
// x:   an iterable
// now: consume immediately? (false)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3].values();
[...x, ...x];
// [ 1, 2, 3 ]
// ("x" cant be iterated multiple times)

function* from1ToN(n) {
  for(var i=1; i<=n; i++) {
    console.log("yielding", i);
    yield i;
  }
}
var x = from1ToN(3);
var y = iterable.many(x);
for(var v of y) console.log("read", v);
// yielding 1
// read 1
// yielding 2
// read 2
// yielding 3
// read 3
for(var v of y) console.log("read", v);
// read 1
// read 2
// read 3

var x = from1ToN(3);
var y = iterable.many(x, true);
// yielding 1
// yielding 2
// yielding 3
for(var v of y) console.log("read", v);
// read 1
// read 2
// read 3
for(var v of y) console.log("read", v);
// read 1
// read 2
// read 3
```

[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[many]: https://github.com/nodef/extra-iterable/wiki/many
[:running:]: https://npm.runkit.com/@extra-iterable/many
[:package:]: https://www.npmjs.com/package/@extra-iterable/many
[:moon:]: https://www.npmjs.com/package/@extra-iterable/many.min
[:ledger:]: https://unpkg.com/@extra-iterable/many/
[:vhs:]: https://asciinema.org/a/339790
