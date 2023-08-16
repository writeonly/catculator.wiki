
```bash
sbt clean coverage coreJS/test && sbt coverageReport
```

```bash
sbt clean coverage coreJS/test coverageReport && sbt coverageAggregate
sbt coveralls
```
