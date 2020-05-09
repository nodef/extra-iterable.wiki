Checks if iterable ends with a suffix. [:running:] [:vhs:] [:package:] [:moon:]
> Alternatives: [compare], [map].

```javascript
iterable.isSuffix(x, y, [fn]);
// x:  an iterable
// y:  suffix?
// fn: compare function (a, b)
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4];
iterable.isSuffix(x, [3, 4]);
// true

iterable.isSuffix(x, [-3, -4]);
// false

iterable.isSuffix(x, [-3, -4], (a, b) => Math.abs(a) - Math.abs(b));
// true
```

### references

- [Data.List.isSuffixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isSuffixOf)
- [String.prototype.endsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
- [ends-with: @jonschlinkert](https://www.npmjs.com/package/ends-with)
- [List-Extra.isSuffixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isSuffixOf)

[compare]: https://github.com/nodef/extra-iterable/wiki/isSuffix
[map]: https://github.com/nodef/extra-iterable/wiki/isSuffixOn
[:running:]: https://npm.runkit.com/@extra-iterable/is-suffix
[:vhs:]: https://asciinema.org/a/v4Ejgosx0H0U0gH80t6IZmDgL
[:package:]: https://www.npmjs.com/package/@extra-iterable/is-suffix
[:moon:]: https://www.npmjs.com/package/@extra-iterable/is-suffix.min
