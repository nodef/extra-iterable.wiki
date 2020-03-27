Finds index of leftmost value passing the test.
> Alternatives: [left], [all].

```javascript
array.findIndex(x, fn, [ths]);
// x:   an array
// fn:  test function (v, i, x)
// ths: this argument
// --> index of value, -1 if not found
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.findIndex(x, v => v % 2 == 0);
// 1        ^

var x = [1, 2, 3, 4, 5];
array.findIndex(x, v => v % 2 == 1);
// 0     ^
```

### references

- [Data.List.findIndices(): Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:findIndices)
- [List-Extra.findIndices(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#findIndices)

[left]: https://github.com/nodef/extra-array/wiki/findIndex
[all]: https://github.com/nodef/extra-array/wiki/findIndices
