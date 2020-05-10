Checks if iterable starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [is], [isList], [isIterator], [isOnce], [isMany].<br>
> Similar: [isOnce], [isMany], [many].

```javascript
iterable.isPrefix(x, y, [fn]);
// x:  an iterable
// y:  prefix?
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isOnce(x);
// false

iterable.isOnce(x.values());
// true
```

[isOnce]: https://github.com/nodef/extra-iterable/wiki/isOnce
[isMany]: https://github.com/nodef/extra-iterable/wiki/isMany
[many]: https://github.com/nodef/extra-iterable/wiki/many
[:running:]: https://npm.runkit.com/@extra-iterable/is-prefix
[:vhs:]: https://asciinema.org/a/xjyG9AarSbVNAMBboWIRoHfNu
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-prefix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-prefix.min
