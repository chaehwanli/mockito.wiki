## ${project.xxx}

buildSrc\src\main\kotlin\mockito.java-library-conventions.gradle.kts:
``` kotlin
  10  if (!project.name.startsWith("mockito-")) {
  11:     throw GradleException("Published project module should be prefixed with `mockito-` : ${project.projectDir})")
  12  }
```

buildSrc\src\main\kotlin\mockito.javadoc-conventions.gradle.kts:
``` kotlin
   8      title.convention(project.name)
   9:     docTitle.convention("<h1>${project.name}</h1>")
  10  }

  15      inputs.dir(javadocConfigDir)
  16:     description = "Creates javadoc html for ${project.name}."
  17  

  42              group("Main package", "org.mockito")
  43:             links("https://junit.org/junit4/javadoc/${project.libs.versions.junit4.get()}/")
  44              linksOffline(
```

buildSrc\src\main\kotlin\mockito.publication-conventions.gradle.kts:
``` kotlin
  136              destination.readText().let { pomContent ->
  137:                 require(pomContent.contains("<artifactId>${project.base.archivesName.get()}</artifactId>")) {
  138:                     "POM file does not contain the correct artifactId: ${project.base.archivesName.get()}"
  139                  }
  140:                 require(pomContent.contains("<name>${project.base.archivesName.get()}</name>")) {
  141:                     "POM file does not contain the correct name: ${project.base.archivesName.get()}"
  142                  }
```

buildSrc\src\main\kotlin\mockito.root.releasing-conventions.gradle.kts:
``` kotlin
  59      packageGroup = "org.mockito"
  60:     repositoryDescription = provider { "Mockito ${project.version}" }
  61  
```

mockito-bom\build.gradle.kts:
``` kotlin
  8  if (!base.archivesName.get().startsWith("mockito-")) {
  9:     logger.warn("Project module should be prefixed with `mockito-` : ${project.projectDir})")
  10      base.archivesName = "mockito-" + project.name
```

mockito-core\build.gradle.kts:
``` kotlin
   52  mockitoJavadoc {
   53:     title = "Mockito ${project.version} API"
   54      docTitle =
   55:         """<h1><a href="org/mockito/Mockito.html">Click to see examples</a>. Mockito ${project.version} API.</h1>"""
   56  }

  106                  # https://bnd.bndtools.org/macros/version_cleanup.html
  107:                 Bundle-Version: ${'$'}{version_cleanup;${project.version}}
  108  
```

mockito-extensions\mockito-junit-jupiter\build.gradle.kts:
``` kotlin
  18  mockitoJavadoc {
  19:     title = "Mockito JUnit Jupiter ${project.version} API"
  20:     docTitle = """<h1>Mockito JUnit Jupiter ${project.version} API.</h1>"""
  21  }

  42                  # https://bnd.bndtools.org/macros/version_cleanup.html
  43:                 Bundle-Version: ${'$'}{version_cleanup;${project.version}}
  44  
```

mockito-integration-tests\java-21-tests\build.gradle.kts:
``` kotlin
  45                      listOf(
  46:                         "-javaagent:${project(":mockito-core").tasks.jar.get().archiveFile.get()}"
  47                          // "-Djdk.instrument.traceUsage",
```