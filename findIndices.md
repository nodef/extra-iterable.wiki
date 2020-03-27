Finds indices of all values passing the test.
> Alternatives: [left], [all].

```javascript
iterable.findIndices(x, fn, [ths]);
// x:   an iterable
// fn:  test function (v, i, x)
// ths: this argument
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.findIndices(x, v => v % 2 == 0)];
// [1, 3]   ^     ^

var x = [1, 2, 3, 4, 5];
[...iterable.findIndices(x, v => v % 2 == 1)];
// [0, 2, 4]   ^     ^
```

### references

- [Data.List.findIndices(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[left]: https://github.com/nodef/extra-iterable/wiki/findIndex
[all]: https://github.com/nodef/extra-iterable/wiki/findIndices
