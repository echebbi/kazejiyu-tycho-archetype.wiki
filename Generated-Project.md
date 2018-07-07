The archetype follows [Lars Vogel advices](http://www.vogella.com/tutorials/EclipseTycho/article.html) on how a Tycho project should be structured. More specifically, it generates the following architecture:

```
│   pom.xml
│
├───.mvn
│       extensions.xml
│
├───bundles
│       pom.xml
│
├───features
│       pom.xml
│
├───releng
│   │   pom.xml
│   │
│   ├───<artifactId>.releng.p2
│   │       .project
│   │       category.xml
│   │       pom.xml
│   │
│   └───<artifactId>.releng.targetplatform
│           .project
│           <artifactId>.releng.targetplatform.target
│           pom.xml
│
└───tests
        pom.xml
```

The only difference with Lars Vogel's advices is that the configuration is specified directly within the root `pom.xml` file instead of putting everything in a `releng/<artifactId>.releng.configuration` module.