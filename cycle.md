Gives values that cycle through an array.

```javascript
array.cycle(x, n);
// x: an array
// n: number of values
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3];
array.cycle(x, 2);
// [1, 2]

array.cycle(x, 4);
// [1, 2, 3, 1]

array.cycle(x, 6);
// [1, 2, 3, 1, 2, 3]
```

### references

- [List-Extra.cycle(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#cycle)
- [Data.List.cycle(): Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:cycle)
