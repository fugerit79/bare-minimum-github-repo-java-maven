# Bare Minimum GitHub repo - Java Maven Edition

Minimum quality guidelines for maintainable GitHub projects, with Java Maven-specific examples and configurations.

This is the Java Maven edition of the [bare-minimum-github-repo](https://github.com/fugerit79/bare-minimum-github-repo) project, featuring:

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](CHANGELOG.md)
[![GitHub pages](https://img.shields.io/badge/GitHub-PAGES-%233557E0)](https://bareminimumjavamaven.fugerit.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](https://opensource.org/licenses/MIT)
[![code of conduct](https://img.shields.io/badge/conduct-Contributor%20Covenant-purple.svg)](https://github.com/fugerit-org/fj-universe/blob/main/CODE_OF_CONDUCT.md)
[![Contributing](https://img.shields.io/badge/guidelines-contributing-yellow.svg)](CONTRIBUTING.md)

[![CI workflow](https://github.com/fugerit79/bare-minimum-github-repo-java-maven/actions/workflows/ci.yml/badge.svg)](https://github.com/fugerit79/bare-minimum-github-repo-java-maven/actions/workflows/ci.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=fugerit79_bare-minimum-github-repo-java-maven&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=fugerit79_bare-minimum-github-repo-java-maven)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=fugerit79_bare-minimum-github-repo-java-maven&metric=coverage)](https://sonarcloud.io/summary/new_code?id=fugerit79_bare-minimum-github-repo-java-maven)

> [!NOTE]
> 🌍 **Universal principles**
>
> While this guide focuses on Java Maven projects, the core quality principles apply to any software project.

## Requirements

[![Java version](https://img.shields.io/badge/build%20on-java%2021+-%234400ED.svg?style=for-the-badge&logo=openjdk&logoColor=white)](https://universe.fugerit.org/src/docs/versions/java21.html)
[![Apache Maven](https://img.shields.io/badge/Apache%20Maven-3.9.0+-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white)](https://universe.fugerit.org/src/docs/versions/maven3_9.html)

## Quickstart

Just run the project with : 

```shell
mvn clean install
```

Maven will build and run tests, on test case will output : 

```md
My sample title XML


| Name | Surname | Title  |
|---------------|---------------|---------------|
| Luthien | Tinuviel | Queen  |
| Thorin | Oakshield | King  |
```

To modify the sample template edit : 

[document.ftl](src/main/resources/bare-minimum-github-repo-java-maven/template/document.ftl)

To modify the sample junit edit : 

[DocHelperTest.java](src/test/java/test/org/fugerit/java/demo/bareminimumgithubrepojavamaven/DocHelperTest.java)

Refer to [Venus Fugerit Doc Guide](https://venusdocs.fugerit.org/guide/) to explore full framework potential.

## Appendix A : Creation command

This is a sample project configured using [fj-doc-maven-plugin init plugin](https://venusdocs.fugerit.org/guide/#maven-plugin-goal-init).

This project was created with the command :

```shell
mvn org.fugerit.java:fj-doc-maven-plugin:init \
-DgroupId=org.fugerit.java.demo \
-DartifactId=bare-minimum-github-repo-java-maven
```