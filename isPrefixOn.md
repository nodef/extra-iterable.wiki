Checks if array starts with a prefix.
> Alternatives: [compare], [map].

```javascript
array.isPrefixOn(x, y, [fn], [ths]);
// x:   an array
// y:   prefix?
// fn   map function (v, i, x)
// ths: this argument
// --> true if prefix
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4];
array.isPrefixOn(x, [1, 2]);
// true

array.isPrefixOn(x, [-1, -2]);
// false

array.isPrefixOn(x, [-1, -2], v => Math.abs(v));
// true
```

### references

- [Data.List.isPrefixOf(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:isPrefixOf)
- [String.prototype.startsWith(): MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith)
- [array-starts-with: @oprogramador](https://www.npmjs.com/package/array-starts-with)
- [List-Extra.isPrefixOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#isPrefixOf)

[compare]: https://github.com/nodef/extra-array/wiki/isPrefix
[map]: https://github.com/nodef/extra-array/wiki/isPrefixOn
