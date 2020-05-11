Checks if iterable ends with a suffix. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]
> Alternatives: [compare], [map].

```javascript
iterable.isSuffixOn(x, y, [fn], [ths]);
// x:   an iterable
// y:   suffix?
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isSuffixOn(x, [3, 4]);
// true

iterable.isSuffixOn(x, [-3, -4]);
// false

iterable.isSuffixOn(x, [-3, -4], v => Math.abs(v));
// true
```

### references

- [Data.List.isSuffixOf: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [String.prototype.endsWith: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)
- [List-Extra.isSuffixOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isSuffix
[map]: https://github.com/nodef/extra-iterable/wiki/isSuffixOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-suffix-on
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-suffix-on
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-suffix-on.min
[:vhs:]: https://asciinema.org/a/328748
[:ledger:]: https://unpkg.com/@extra-iterable/is-suffix-on/
