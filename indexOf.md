Finds first index of a value. [:running:] [:vhs:] [:package:] [:moon:] [:ledger:]

> Alternatives: [indexOf], [lastIndexOf].<br>
> Similar: [search], [indexOf], [hasValue], [includes].

<br>

```javascript
iterable.indexOf(x, v, [i]);
// x: an iterable
// v: search value
// i: start index (0)
```

```javascript
const iterable = require("extra-iterable");

var x = [1, 2, 3, 2, 5];
iterable.indexOf(x, 2);
// 1        ^

var x = [1, 2, 3, 2, 5];
iterable.indexOf(x, 2, 2);
// 3              ^
```

<br>
<br>


## References

- [List-Extra.elemIndex: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndex)
- [Array.prototype.indexOf: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf)

[:running:]: https://npm.runkit.com/@extra-iterable/index-of
[:package:]: https://www.npmjs.com/package/@extra-iterable/index-of
[:moon:]: https://www.npmjs.com/package/@extra-iterable/index-of.min
[:ledger:]: https://unpkg.com/@extra-iterable/index-of/
[indexOf]: https://github.com/nodef/extra-iterable/wiki/indexOf
[lastIndexOf]: https://github.com/nodef/extra-iterable/wiki/lastIndexOf
[search]: https://github.com/nodef/extra-iterable/wiki/search
[hasValue]: https://github.com/nodef/extra-iterable/wiki/hasValue
[includes]: https://github.com/nodef/extra-iterable/wiki/includes
[:vhs:]: https://asciinema.org/a/339760
