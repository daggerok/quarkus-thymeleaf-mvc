# quarkus-resteasy-html-thymeleaf [![Build Status](https://travis-ci.org/daggerok/quarkus-thymeleaf-mvc.svg?branch=master)](https://travis-ci.org/daggerok/quarkus-thymeleaf-mvc)
## Build and run

Requires JDK 8 or 11 (Quarkus 1.0 CR1 era; built and tested on Zulu 8 and 11, CI uses 11); the Maven wrapper is included, no local Maven needed.

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 11)   # macOS; on Linux point it to any JDK 11 (or 8)
./mvnw -B package                                  # build and run the tests (QuarkusTest)
java -jar target/*-runner.jar                      # run, then open http://localhost:8080
```

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml), builds with JDK 11.

Quarkus MVC by using Thymeleaf, RESTEasy HTML and Undertow (native doesn't work)
