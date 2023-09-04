# Compile, test and generate coverage report:

## Only JS
```bash
sbt clean compile test:compile &&
sbt coverage coreJS/test coverageReport &&
sbt coverageAggregate
```

## All
```bash
sbt clean compile test:compile core/test &&
sbt coverage coreJS/test coreJVM/test coverageReport &&
sbt coverageAggregate
```
