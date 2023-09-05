## Compile, test and generate coverage report:

### Compile and test all platforms
```bash
sbt clean compile test:compile &&
sbt coverage coreJS/test coreJVM/test coverageReport &&
sbt coverageAggregate
```

### Compile and test JVM with coverage
```bash
sbt clean compile test:compile &&
sbt coverage coreJVM/test coverageReport &&
sbt coverageAggregate
```

### Compile and test Native with e2e tests
```bash
sbt clean compile test:compile &&
sbt coreNative/test
```

### Compile and test JS with web application
```bash
sbt clean compile test:compile &&
sbt coreJS/test
```


