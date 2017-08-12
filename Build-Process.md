This project operates under a CI (Continuous Integration) process. Every pull request is automatically built in [TravisCI](https://travis-ci.org/) and an analysis around code coverage and code quality is performed via [coveralls](https://coveralls.io) and [sonarcloud](https://sonarcloud.io)

## Build process
The following commands can be used to build the project locally

Clean previous build artifacts
```sh
mvn clean
```

Execute unit tests
```sh
mvn test
```

Compile, run unit tests, package into .jar and generate unit-test, surefire reports
```sh
mvn package
```

Deploy in the local maven repo
```
mvn deploy
```

Update version, release in maven Central and reset version to SNAPSHOT
```
mvn versions:set -DnewVersion=<MAJOR>.<MINOR>.<PATCH>
mvn clean deploy -P release
mvn versions:set -DnewVersion=<MAJOR>.<MINOR+1>.<PATCH>-SNAPSHOT
```

