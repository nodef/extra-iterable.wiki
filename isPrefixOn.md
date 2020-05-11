Checks if iterable starts with a prefix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isPrefixOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   prefix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isPrefixOn(x, [1, 2]);
// true

iterable.isPrefixOn(x, [-1, -2]);
// false

iterable.isPrefixOn(x, [-1, -2], v => Math.abs(v));
// true
```

### references

- [Data.List.isPrefixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [List-Extra.isPrefixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)
- [String.prototype.startsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [iterable-starts-with: @oprogramador](https://www.npmjs.com/package/iterable-starts-with)

[compare]: https://github.com/nodef/extra-iterable/wiki/isPrefix
[map]: https://github.com/nodef/extra-iterable/wiki/isPrefixOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-prefix-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-prefix-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-prefix-on.min
[:vhs:]: https://asciinema.org/a/328744
[:ledger:]: https://unpkg.com/@extra-iterable/is-prefix-on/
