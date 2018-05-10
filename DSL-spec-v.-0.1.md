This page describes syntax available in 0.1 version of plugin.
The plugin data can be imported by IDEA 2018.1+ 

# Project level settings

Project level settings are and extension to `idea.project` section:

    idea {
      project {
        settings {
          runConfigurations { }
          copyright { }
           // other project level settings
          }
        }
      }

Following top level elements are available in `idea.project.settings`
 * `compiler` - Java compiler settings
 * `groovyCompiler` - Groovy compiler settings 
 * `codeStyle` - narrow set of code style settings
 * `copyright` - settings for copyright plugin
 * `runConfigurations` - container for run configuration settings
 * `doNotDetectFrameworks` - explicitly turn off some framework detection.


## compiler

Following properties are available for `compiler` configuration object
 
 * `String resourcePatterns`
 * `Integer processHeapSize` - in megabytes
 * `Boolean autoShowFirstErrorInEditor`
 * `Boolean displayNotificationPopup`
 * `Boolean clearOutputDirectory`
 * `Boolean addNotNullAssertions`
 * `Boolean enableAutomake`
 * `Boolean parallelCompilation`
 * `Boolean rebuildModuleOnDependencyChange`
 * `Boolean additionalVmOptions`

## groovyCompiler

Following properties are available for `groovyCompiler` configuration object

 * `Integer heapSize` - in megabytes
 * `excludes` - allows to exclude some resources from compilation explicitly. 

Sample usage for `groovyCompiler`
 
    groovyCompiler {
      heapSize = 2048
      excludes {
        file("/path/to/file") // exclude single file
        dir("/path/to/dir", includeSubdirectories = false) // exclude a directory (with recursion flag)
      }
    }

## codeStyle  

Limited set of code style parameters. Consists of general parameters and language specific parameters for `java` and `groovy`

    codestyle {
      hardWrapAt = 80 // Integer,
      keepControlStatementnOneLine = true // boolean
      
      java { }
      groovy { }

    }

Language-specific settings have common set of properties (applicable for both languages) and language-specific set of properties

### common properties

 * `Integer hardWrapAt`
 * `Boolean wrapCommentsAtRightMargin`
 * `ForceBraces ifForceBraces`
 * `ForceBraces doWhileForceBraces`
 * `ForceBraces whileForceBraces`
 * `ForceBraces forForceBraces`
 * `Boolean keepControlStatementInOneLine`

 where `ForceBraces` is enum of `DO_NOT_FORCE`,`FORCE_BRACES_IF_MULTILINE` and `FORCE_BRACES_ALWAYS`

### `java` properties 
 * `Integer classCountToUseImportOnDemand`
 * `Boolean alignParameterDescriptions`
 * `Boolean alignThrownExceptionDescriptions`
 * `Boolean generatePTagOnEmptyLines`
 * `Boolean keepEmptyParamTags`
 * `Boolean keepEmptyThrowsTags`
 * `Boolean keepEmptyReturnTags`

### `groovy` properties
 * `Integer classCountToUseImportOnDemand`
 * `Boolean alignMultilineNamedArguments`

## copyright 
 Configure copyright headers, best illustrated by following sample:

    copyright {
      useDefault = "MyDefaultCopyright" // copyright profile to use by default
      profiles {                        // container for named profiles
        MyDefaultCopyright {                      // name of a profile
          notice = "My License text Here"         // license text, usually multi line
          keyword = "keywords"                
        }
        UnusedLicense {
          notice = "Another license text"
        }
    }

## runConfigurations

Container for run configurations.
Following run configuration types are supported:
 * `Application` - Run a java application (by `main`)
 * `Remote` - Remote debug session
 * `JUnit`  - Run a Unit test

using `runConfigurations` a named run configuration can be created, or default settings can be updated

    runConfigurations {
      "MyApp"(Application) {                       // Create new run configuration "MyApp" that will run class foo.App
        mainClass = 'foo.App'
        moduleName = getProject().idea.module.name
      }

      defaults(JUnit) {
        vmParameters = "-Xmx2g -DmyKey=myVal"       // default parameters for all JUnit run configurations
      }
    }

## doNotDetectFrameworks
 Top level method accepting list of frameworks' ids

    idea.settings {
      doNotDetectFrameworks("android", "web")
    }

# Module level settings