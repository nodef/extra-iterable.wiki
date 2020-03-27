Keeps similar values together and in order.
> Alternatives: [compare], [map].

```javascript
array.groupOn(x, [fn], [ths]);
// x:   an array
// fn:  map function (v, i, x)
// ths: this argument
```

```javascript
const array = require('extra-array');

var x = [1, 2, 2, -2, -2, 4];
array.groupOn(x);
// [[1], [2, 2], [-2, -2], [4]]

array.groupOn(x, v => Math.abs(v));
// [[1], [2, 2, -2, -2], [4]]
```

### references

- [Data.List.groupBy(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:groupBy)
- [List-Extra.group(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#group)
- [List-Extra.groupWhile(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupWhile)

[compare]: https://github.com/nodef/extra-array/wiki/group
[map]: https://github.com/nodef/extra-array/wiki/groupOn
