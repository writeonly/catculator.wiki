## Compile, test and generate coverage report:

### Compile and test all platforms
```bash
sbt scalafixAll &&
sbt scalafmtAll &&
sbt clean compile Test/compile &&
sbt test
```

### Compile and test JVM with coverage
```bash
sbt clean compile Test/compile &&
sbt coverage coreJVM/test coverageReport &&
sbt coverageReport
```

### Compile and test Native (with e2e tests)
```bash
sbt clean compile Test/compile &&
sbt coreNative/test
```

### Compile and test JS (with web application)
```bash
sbt clean compile Test/compile &&
sbt coreJS/test
```
### Jekyll
```bash
cd docs
bundle exec jekyll serve
```
