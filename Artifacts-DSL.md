# IdeArtifacts

Allows specifying IDEA artifacts.

Sample

    idea.project.settings {
      ideArtifacts {
        artifact("Name of Artifact") {
          archive("main.jar") {                 // pack stuff into archive
            moduleOutput(idea.module.name)      // module production classes
            dir("META-INF") {
              file("Mainfest.MF")               // file(..) arguments will be resolved according to Project.files(..)
            }
          }
          directory("lib") {                    // "directory" and "archive" can be nested
            libraryFiles(configurations.myCfg)  // will collect idea libraries from dependencies of a configuration
          }
        }
      }
    }

also, artifacts can be built by Gradle task of type `org.jetbrains.gradle.ext.BuildIdeArtifact`

    task buildMyArtifact(type: org.jetbrains.gradle.ext.BuildIdeArtifact) {
      artifact = idea.project.settings.ideArtifacts["Name of Artifact"]
      outputDirectory= new File("Custom output")   // optional, default output dir is "build/ide-artifacts/<artifact_name>"
    }

## DSL elements
Each `ideArtifact(name)` can be configured with following methods
 * `directory(String name, Closure config)` - create a directory with `name`, configure directory content with `config`
 * `archive(String name, Closure config)` - create a zip/jar with `name`, configure archive content with `config`
 * `libraryFiles(Configuration configuration)` - copy library classes of dependencies in configuration
 * `moduleOutput(String moduleName)` - copy production module output
 * `moduleTestOutput(String moduleName)` - copy test module ouput
 * `moduleSrc(String moduleName)` - copy module sources
 * `artifact(String artifactName)` - insert content of other ide artifact
 * `file(Object... files)` - copy files. Each argument is resolved according to `project.files`
 * `directoryContent(Object... dirs)` - copy directory contents. Each argument is resolved according to `project.files`
 * `extractedDirectory(Object... archivePaths)` -  extract archives content. Each argument is resolved according to `project.files`