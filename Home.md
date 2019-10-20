Welcome to the **ts-unused-exports** wiki!

Contributions are welcome - for inspiration, see our [open issues](https://github.com/pzavolinsky/ts-unused-exports/issues).

# Roadmap:
- [x] merge the 4 PRs that were used in the fork `ts-unused-exports-updated`
- [x] add release doc CHANGELOG.md
- [x] release (minor patch?)
- [ ] up the TypeScript version to 3.x (recommend to have a separate release, in case this causes issues for older projects)
- [ ] release (major)

## CI build:
- [ ] basic Travis CI
- [ ] Travis CI publishing to npm
- [ ] Code coverage
- [ ] badges to match

## Tests:
- [ ] add more unit tests (there seem to be lot of false positives)
- [ ] add itests with `tsx` files - see https://github.com/pzavolinsky/ts-unused-exports/issues/27
- [ ] add more itests (add more examples)
- [ ] test and iteratively fix as needed #41 (false positives)

## Issues:
- [ ] what issues are the most important?

- [ ] #34 - Maximum call stack size exceeded
- [ ] #29 - Cannot find .d.ts file in subdirectory
- [ ] #31 - Support exports destructured from array
- [ ] fix import paths: #26, #37 - tsconfig aliases
- [ ] test/fix barreling (index.ts files)
- [ ] #30 - Add option to ignore exported names used only in same file

# Spikes:

- [ ] spike detecting unused exports via `eslint-typescript` - #19