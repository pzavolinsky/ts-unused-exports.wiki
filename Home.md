Welcome to the **ts-unused-exports** wiki!

Contributions are welcome - for inspiration, see our [open issues](https://github.com/pzavolinsky/ts-unused-exports/issues) or our roadmap below.

# Roadmap:
- [x] merge the 4 PRs that were used in the fork `ts-unused-exports-updated`
- [x] add release doc CHANGELOG.md
- [x] release (minor patch?)
- [x] up the TypeScript version to 3.x (recommend to have a separate release, in case this causes issues for older projects)
- [x] release (major)

- [x] Make exit code follow eslint convention
[#60](https://github.com/pzavolinsky/ts-unused-exports/issues/60)

- [in progress] allow parse of d.ts files
[#59](https://github.com/pzavolinsky/ts-unused-exports/issues/59)

## CI build:
- [x] basic Travis CI
- [ ] Travis CI publishing to npm
- [x] Code coverage
- [x] badges to match
- [ ] Add `node 14` to travis yml, when it is released (May 2020?) - [ref](https://nodejs.org/en/about/releases/)

## Tests:
- [x] move tests to cucumber
- [x] add more unit tests (try to cover any false positives)
- [x] add itests with `tsx` files - see [#27](https://github.com/pzavolinsky/ts-unused-exports/issues/27)
- [ ] add more itests (add more examples)
- [ ] test and iteratively fix as needed #41 (false positives)

## Tools:
- [x] fix linting 
- [x] replace tslint with eslint-typescript 
- [x] add prettier
- [ ] script npm publish with changelog update
- [x] add CONTRIBUTING.md [#75](https://github.com/pzavolinsky/ts-unused-exports/issues/75)
- [ ] lint-staged

## Issues:
- [ ] what issues are the most important?

- [x] [fixed?] [#34](https://github.com/pzavolinsky/ts-unused-exports/issues/34) - Maximum call stack size exceeded
- [x] [fixed?] [#29](https://github.com/pzavolinsky/ts-unused-exports/issues/29) - Cannot find .d.ts file in subdirectory
- [ ] [#31](https://github.com/pzavolinsky/ts-unused-exports/issues/31) - Support exports destructured from array
- [x] fix import paths: [#26](https://github.com/pzavolinsky/ts-unused-exports/issues/26), [#37](https://github.com/pzavolinsky/ts-unused-exports/issues/37) - tsconfig aliases
- [x] test/fix barreling (index.ts files)
- [x] [#13](https://github.com/pzavolinsky/ts-unused-exports/issues/13) Support dynamic imports
- [ ] [#30](https://github.com/pzavolinsky/ts-unused-exports/issues/30) Add option to ignore exported names used only in same file

# Spikes:

- [ ] [#19](https://github.com/pzavolinsky/ts-unused-exports/issues/19) Spike detecting unused exports via `eslint-typescript`
- [ ] [#93](https://github.com/pzavolinsky/ts-unused-exports/issues/93) Spike auto-fix feature
