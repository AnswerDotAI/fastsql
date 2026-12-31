# Release notes

<!-- do not remove -->

## 2.1.7

### Bug Fixes

- Support quoted identifiers in table lookups and view creation ([#35](https://github.com/AnswerDotAI/fastsql/pull/35)), thanks to [@jph00](https://github.com/jph00)


## 2.1.6

### Bug Fixes

- Honor bind parameters and result names in Connection.sql ([#34](https://github.com/AnswerDotAI/fastsql/pull/34)), thanks to [@jph00](https://github.com/jph00)


## 2.1.5

### Bug Fixes

- Support table objects in membership checks and import generated field types ([#33](https://github.com/AnswerDotAI/fastsql/pull/33)), thanks to [@jph00](https://github.com/jph00)


## 2.1.4

### Breaking Changes

- Remove ignored table options and reject unsupported scoped upserts ([#32](https://github.com/AnswerDotAI/fastsql/pull/32)), thanks to [@jph00](https://github.com/jph00)


## 2.1.3

### Bug Fixes

- Fix scoped reads and writes ([#31](https://github.com/AnswerDotAI/fastsql/pull/31)), thanks to [@jph00](https://github.com/jph00)


## 2.1.2

### New Features

- add engine kwargs ([#28](https://github.com/AnswerDotAI/fastsql/pull/28)), thanks to [@comhar](https://github.com/comhar)


## 2.1.1

### New Features

- add support for migrations with multiple statements ([#26](https://github.com/AnswerDotAI/fastsql/pull/26)), thanks to [@comhar](https://github.com/comhar)


## 2.1.0

### Breaking Changes

- Align fastsql core with fastlite-style APIs ([#23](https://github.com/AnswerDotAI/fastsql/pull/23)), thanks to [@ncoop57](https://github.com/ncoop57)

### New Features

- Add fastmigrate system ([#24](https://github.com/AnswerDotAI/fastsql/pull/24)), thanks to [@ncoop57](https://github.com/ncoop57)
- add markdown to doc output ([#20](https://github.com/AnswerDotAI/fastsql/issues/20))


## 2.0.3

### New Features

- Use new fastcore `UNSET` as `asdict` ([#18](https://github.com/AnswerDotAI/fastsql/issues/18))


## 2.0.2

### New Features

- Support dict and kwarg update args ([#14](https://github.com/AnswerDotAI/fastsql/issues/14))


## 2.0.1

### New Features

- `xtra` support in `insert` ([#10](https://github.com/AnswerDotAI/fastsql/issues/10))

### Bugs Squashed

- square brackets not accepted by all dbs ([#11](https://github.com/AnswerDotAI/fastsql/issues/11))


## 2.0.0

- Init release of v2, supporting the MiniDataAPI spec
