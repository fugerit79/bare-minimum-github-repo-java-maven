# Base Minimum GitHub repo - Java Maven Edition

Minimum quality guidelines for maintainable GitHub projects, edited for Java Maven.

Full guidelines can be found [bare-minimum-github-repo](https://github.com/fugerit79/bare-minimum-github-repo) project.

[![Keep a Changelog v1.1.0 badge](https://img.shields.io/badge/changelog-Keep%20a%20Changelog%20v1.1.0-%23E05735)](CHANGELOG.md)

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