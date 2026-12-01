## [1.5.3](https://github.com/Hatkom-io/lint-tools/compare/v1.5.2...v1.5.3) (2026-12-01)

### Bug Fixes

* skip api app dirs without a tsconfig ([2cf0b54](https://github.com/Hatkom-io/lint-tools/commit/2cf0b540dc73d1df9a4a7825ed338c27a261109b))

## [1.5.1](https://github.com/Hatkom-io/lint-tools/compare/v1.5.0...v1.5.1) (2026-11-21)


### Performance Improvements

* skip find-references for directly accessed service members and share one project per app ([a01c112](https://github.com/Hatkom-io/lint-tools/commit/a01c1121903c9e7b4919b9a645ca27c43ab1c493))
* skip the reference pass when an app has no candidate members ([dad0e8f](https://github.com/Hatkom-io/lint-tools/commit/dad0e8f83e0d60420c9714f4c3ba99ca907a74db))

# [1.5.0](https://github.com/Hatkom-io/lint-tools/compare/v1.4.0...v1.5.0) (2026-11-16)


### Features

* expose KeepUnused decorator for skipping linting unused code ([c162359](https://github.com/Hatkom-io/lint-tools/commit/c16235954dfb74d7ec0d761a55968ab371b081da))

# [1.4.0](https://github.com/Hatkom-io/lint-tools/compare/v1.3.0...v1.4.0) (2026-09-21)


### Features

* support multi api apps for linting ([4cc491d](https://github.com/Hatkom-io/lint-tools/commit/4cc491d09daaf8e6082c100cd29fbb5a9ffaf281))

# [1.3.0](https://github.com/Hatkom-io/lint-tools/compare/v1.2.1...v1.3.0) (2026-07-30)


### Features

* support several apis under monorepo ([394e036](https://github.com/Hatkom-io/lint-tools/commit/394e0369dfbcc6322009418c3fb33e13ce2c71e2))

## [1.2.1](https://github.com/Hatkom-io/lint-tools/compare/v1.2.0...v1.2.1) (2026-07-13)


### Bug Fixes

* parse @ResolveField parent type when @Parent() is auto-injected ([9f9f8d8](https://github.com/Hatkom-io/lint-tools/commit/9f9f8d8aa30af8077353fa8531ced244dee9c170))

# [1.2.0](https://github.com/Hatkom-io/lint-tools/compare/v1.1.0...v1.2.0) (2026-06-11)


### Features

* restore DTO dead-field detection in find-unused-graphql ([322d5ec](https://github.com/Hatkom-io/lint-tools/commit/322d5ec11e3f036ecdb4d5a7d216f93ac3bf3cd9))

# [1.1.0](https://github.com/Hatkom-io/lint-tools/compare/v1.0.0...v1.1.0) (2026-06-11)


### Features

* expose single binary command to run lint tools ([a83e824](https://github.com/Hatkom-io/lint-tools/commit/a83e824788e46cc9ab1773831aa0637d873a1e37))
