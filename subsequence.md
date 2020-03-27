Picks an arbitrary subsequence.

```javascript
iterable.subsequence(x, [n], [r]);
// x: an iterable
// n: number of values (-1 => any)
// r: random seed 0->1
```

```javascript
const iterable = require('extra-iterable');

var x = [1, 2, 3, 4, 5];
iterable.subsequence(x);
// [ 1, 2 ]

iterable.subsequence(x, 3, 0.3);
// [ 1, 3, 5 ]

iterable.subsequence(x, 2, 0.3);
// [ 3, 5 ]
```

### references

- [shuffle-seed: @webcaetano](https://www.npmjs.com/package/shuffle-seed)
- [shuffle-iterable: @pazguille](https://www.npmjs.com/package/shuffle-iterable)
- [shuffle(): PHP](https://www.php.net/manual/en/function.shuffle.php)
- [Seeding the random number generator in Javascript](https://stackoverflow.com/a/47593316/1413259)
