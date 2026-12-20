# awesome-javascript

JavaScript resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [developer.mozilla.org/en-US/docs/Web/JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [tc39.es/ecma262](https://tc39.es/ecma262/)
- [nodejs.org/api](https://nodejs.org/api/)
- [vitest.dev](https://vitest.dev/)

## Practical comparison

Combine independent requests with one rejection and one slow success. Test cancellation on navigation.

Compare Promise.all and Promise.allSettled when the interface can show partial results.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
