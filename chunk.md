Splits iterable into chunks of given size.

```javascript
iterable.chunk(x, [n]);
// x: an iterable
// n: chunk size (1)
// --> ...chunks
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
[...iterable.chunk(x, 2)];
// [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]

[...iterable.chunk(x, 3)];
// [ [ 1, 2, 3 ], [ 4, 5 ] ]
```

### references

- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [List-Extra.groupsOf(): elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
