
```bash
sbt clean coverage coreJS/test
sbt coverageReport coveralls
```

```bash
sbt clean coverage coreJS/test coverageReport && sbt coverageAggregate
sbt coveralls
```
