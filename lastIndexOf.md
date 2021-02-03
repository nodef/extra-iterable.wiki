Finds last index of a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [indexOf], [lastIndexOf].<br>
> Similar: [search], [indexOf], [hasValue], [includes].

<br>

```javascript
iterable.lastIndexOf(x, v, [i]);
// x: an iterable
// v: search value
// i: start index (X-1)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 2, 5];
iterable.lastIndexOf(x, 2);
// 3              ^

var x = [1, 2, 3, 2, 5];
iterable.lastIndexOf(x, 2, 2);
// 1        ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.lastIndexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/lastIndexOf)

[indexOf]: https://github.com/nodef/extra-iterable/wiki/indexOf
[lastIndexOf]: https://github.com/nodef/extra-iterable/wiki/lastIndexOf
[:running:]: https://npm.runkit.com/@extra-iterable/last-index-of
[:package:]: https://www.npmjs.com/package/@extra-iterable/last-index-of
[:moon:]: https://www.npmjs.com/package/@extra-iterable/last-index-of.min
[:ledger:]: https://unpkg.com/@extra-iterable/last-index-of/
[search]: https://github.com/nodef/extra-iterable/wiki/search
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[includes]: https://github.com/nodef/extra-iterable/wiki/includes
[:vhs:]: https://asciinema.org/a/339787
