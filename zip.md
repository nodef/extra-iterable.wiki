Combines values from n iterables.

```javascript
iterable.zip(x, [fn], [ths]);
// xs:  iterables
// fn:  combine function (a, b, c, ...)
// ths: this argument
// --> combined values
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3].values();
var y = [4, 5, 6].values();
var z = [0, 0, 0].values();
[...iterable.zip([x, y])];
// [ [ 1, 4 ], [ 2, 5 ], [ 3, 6 ] ]

[...iterable.zip([x, y, z])];
// [ [ 1, 4, 0 ], [ 2, 5, 0 ], [ 3, 6, 0 ] ]

[...iterable.zip([x, y], (a, b) => a + b)];
// [ 5, 7, 9 ]
```

### references

- [Data.List.zipWith(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [List-Extra.zip(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
