Binary searches value in [sorted] array.
> Alternatives: [left], [right], [any], [closest].

```javascript
array.bsearchAny(x, v, [fn]);
// x:  an array (sorted)
// v:  search value
// fn: compare function (a, b)
// --> index of value | ~(index of closest value)
```

```javascript
const array = require('extra-array');

array.bsearchAny([1, 3, 5, 7], 5);
// 2                    ^ found

array.bsearchAny([1, 3, 5, 7], 4);
// -3 (~2)              ^ not found, closest

array.bsearchAny([4, 4, 4, 4], 4);
// 2                    ^ not left/right most

array.bsearchAny(['b', 'GB', 'KB', 'MB'], 'kB', (a, b) => {
  return a.toLowerCase().localeCompare(b.toLowerCase());
});
// 2                          ^ case insensitive
```

### references

- [array-binsearch: @krisselden](https://www.npmjs.com/package/array-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)
- [binary-search: @darkskyapp](https://www.npmjs.com/package/binary-search)

[sorted]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
[left]: https://github.com/nodef/extra-array/wiki/bsearch
[right]: https://github.com/nodef/extra-array/wiki/bsearchRight
[any]: https://github.com/nodef/extra-array/wiki/bsearchAny
[closest]: https://github.com/nodef/extra-array/wiki/bsearchClosest
