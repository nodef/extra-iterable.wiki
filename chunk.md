Splits array into chunks of given size.

```javascript
array.chunk(x, [n]);
// x: an array
// n: chunk size (1)
// --> chunks
```

```javascript
const array = require('extra-array');

var x = [1, 2, 3, 4, 5];
array.chunk(x, 2);
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

array.chunk(x, 3);
// [ [ 1, 2, 3 ], [ 4, 5 ] ]
```

### references

- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [array.chunk: @zhiyelee](https://www.npmjs.com/package/array.chunk)
- [chunk-array: @haio](https://www.npmjs.com/package/chunk-array)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [List-Extra.groupsOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
