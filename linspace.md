Returns evenly spaced values within given interval.

```javascript
iterable.linspace(v, V, [n]);
// v: start of interval
// V: end of interval
// n: no. of values in between (100)
```

```javascript
const iterable = require('extra-iterable');

iterable.linspace(0, 1, 3);
// [0, 0.5, 1]

iterable.linspace(0, -1, 5);
// [0, -0.25, -0.5, -0.75, -1]

iterable.linspace(0, 1);
// [0, ..., 1]  (100 values)
```

### references

- [linspace(): MATLAB](https://in.mathworks.com/help/matlab/ref/linspace.html)
