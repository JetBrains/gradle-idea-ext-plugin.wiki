## Package prefix (requires IDEA 2019.1)

## Encoding settings (requires IDEA 2019.1)

## Shorten Command Line settings (requires IDEA 2018.3)

`shortenCommandLine` property controls command line shortening settings for a run configuration.
Values:
 * NONE
 * MANIFEST
 * CLASSPATH_FILE
 * ARGS_FILE
  
Applicable to `JUnit`, `TestNG` and `Application` run configurations

    import static org.jetbrains.gradle.ext.ShortenCommandLine.*;
    runConfigurations {
      "MyTest"(Junit) {
        className = "org.sample.MyTestClass"
        shortenCommandLine = MANIFEST
      }
    }