
# Compile, test and generate coverage report:
```bash
sbt clean compile test:compile core/test &&
sbt coverage coreJS/test coreJVM/test coverageReport &&
sbt coverageAggregate
```
