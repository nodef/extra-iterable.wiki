Picks an arbitrary permutation.
> Alternatives: [default], [update].

```javascript
iterable.permutation$(x, [n], [r]);
// x: an iterable (updated)
// n: number of values (-1 => any)
// r: random seed 0->1
// --> x
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.permutation$(x, 5);
// [ 2, 4, 5, 1, 3 ]

x;
// [ 2, 4, 5, 1, 3 ]

var x = [1, 2, 3, 4, 5];
iterable.permutation$(x, 5, 0.3);
// [ 5, 3, 1, 2, 4 ]

var x = [1, 2, 3, 4, 5];
iterable.permutation$(x, 3, 0.3);
// [ 5, 3, 1 ]
```

### references

- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-iterable: @pazguille](https://www.npmjs.com/package/shuffle-iterable)
- [shuffle(): PHP](https://www.php.net/manual/en/function.shuffle.php)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)

[default]: https://github.com/nodef/extra-iterable/wiki/permutation
[update]: https://github.com/nodef/extra-iterable/wiki/permutation$
