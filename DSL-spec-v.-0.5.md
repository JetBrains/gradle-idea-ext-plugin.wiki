## Package prefix (requires IDEA 2019.1)

Since IDEA 2019.1, IDE supported the ability to set package prefixes for each source set in the module.

For example, we have a set of three source sets:

```
sourceSets {
  main.java.srcDirs = []
  main.java.srcDirs += "src"
  main.java.srcDirs += "src/main/java"
  main.java.srcDirs += "../other-root/src/main/java"
}
```

We can associate package prefixes for this source sets by `packagePrefix` map: 

```
idea {
  module {
    settings {
      packagePrefix["src"] = "org.example"
      packagePrefix["src/main/java"] = "org.example"
      packagePrefix["../other-root/src/main/java"] = "org.example"
    }
  }
}
```

## Encoding settings (requires IDEA 2019.1)

Since IDEA 2019.1, IDE supported the ability to set project encodings. There are seviral preperties to define:

 * Project encodings
 * BOM policy
 * Encodings of `.properties` files
 * Supporting of transparent native-to-ascii conversion
 * Manual encoding mappings 

Example of encoding assignment:

```
import org.jetbrains.gradle.ext.EncodingConfiguration.BomPolicy

idea {
  project {
    settings {
      encodings {
        encoding = 'windows-1251'
        bomPolicy = BomPolicy.WITH_NO_BOM
        properties {
          encoding = '<System Default>'
          transparentNativeToAsciiConversion = false
        }
        mapping['../sample-gradle-free/module'] = 'windows-1251'
        mapping['module'] = 'windows-1251'
        mapping['module2/src/main/java'] = 'windows-1251'
      }
    }
  }
}
```

`<System Default>` is string constant means that will be used system default encoding settings.

Also there are three kinds of BOM politics:

 * WITH_BOM
 * WITH_NO_BOM
 * WITH_BOM_ON_WINDOWS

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