This page describes additional entities, arrived since [IDEA ext DSL v0.1](https://github.com/JetBrains/gradle-idea-ext-plugin/wiki/DSL-spec-v.-0.1)

# New TestNG run configuration

Allows to create TestNG run configurations, very similar to JUnit
 * `packageName`, `className`, `method`, `group`, `suite`, `pattern` - `String` defining a test to run. If multiple properties are set, **fist not null** is used
 * `String workingDirectory` - working directory
 * `String vmParameters` - jvm arguments string for tests
 * `Boolean passParentEnvs` - if pass parent process environment, defaults to `true`
 * `String moduleName` - name of Idea module containing tests
 * `Map<String, String> envs` - environment values

    runConfigurations {
      "A Test method"(TestNG) {
        method "my.test.ClassName#methodName"
        moduleName idea.module.name
      }
    }

# Gradle tasks triggers settings