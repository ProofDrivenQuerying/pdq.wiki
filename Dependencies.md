# Dependencies

## common

The following are listed in [`pom.xml`](https://github.com/michaelbenedikt/pdq/blob/master/common/pom.xml).
Those that are struck through do not appear to be needed:

- jcommander 1.35
- ~~mysql-connector-java 5.1.30~~
- postgresql 9.1-901-1.jdbc4
- ~~derby 10.13.1.1~~
- ~~derbyclient 10.13.1.1~~
- junit 4.11
- log4j-1.2-api 2.0-rc1
- guava 16.0.1
- commons-lang3 3.3.1
- commons-collections4 4.0
- mockito-all 1.9.5
- ~~jgrapht 0.8.3~~
- ~~commons-io 2.4~~
- ~~javax.annotation-api 1.3.2~~
- ~~jaxb-api 2.4.0-b180725.0427~~
- jaxb-runtime 2.4.0-b180725.0644 (I suspect the two above this may be dependencies of this)

## pdq-planner

This requires the `jgrapht` that was removed from `common`
