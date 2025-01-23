ref : [Dependency Generate Graph (Gradle Plugin) 설명, 설치 및 시각화 사용 방법](https://chaehwanli.wordpress.com/2025/01/23/depgraph-gradle-plugin/)

# 1. *`build.gradle.kts`* `plugins` 추가

```kotlin
plugins {
    id("eclipse")
    id("com.github.ben-manes.versions") version "0.51.0"
    id("mockito.root.releasing-conventions")

    // **Added**
    id("com.vanniktech.dependency.graph.generator").version("0.8.0")
    // **~Added**
    
    // Top-level android plugin declaration required for :mockito-integration-tests:android-tests to work
    alias(libs.plugins.android.application) apply false
}
```

# 2. task 실행
``` bash
C:\GitHubRepo\mockito> ./gradlew generateDependencyGraph                                                                                                                                     

> Configure project :
Building version '5.15.3-SNAPSHOT'
  - reason: shipkit-auto-version deduced snapshot based on tag: 'v5.15.2'

BUILD SUCCESSFUL in 37s
34 actionable tasks: 1 executed, 23 from cache, 10 up-to-date
```

# 3. all module 적용
*`build.gradle.kts`*
``` kotlin

// Allows running: ./gradlew generateDependencyGraph
//apply(plugin = "com.vanniktech.dependency.graph.generator")

allprojects {
    // Applied to every project separately in order to allow running: ./gradlew :module:generateDependencyGraph
    apply(plugin = "com.vanniktech.dependency.graph.generator")
}
```

# 4. results
``` bash
> Task :mockito-bom:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-bom\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-bom\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-bom\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-core:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-core\build\reports\dependency-graph\dependency-graph.dot                                                                                                          
C:\GitHubRepo\mockito\mockito-core\build\reports\dependency-graph\dependency-graph.png                                                                                                          
C:\GitHubRepo\mockito\mockito-core\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:mockito-errorprone:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\mockito-errorprone\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-extensions\mockito-errorprone\build\reports\dependency-graph\dependency-graph.png                                                                                 
C:\GitHubRepo\mockito\mockito-extensions\mockito-errorprone\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:mockito-proxy:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\mockito-proxy\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-extensions\mockito-proxy\build\reports\dependency-graph\dependency-graph.png                                                                                      
C:\GitHubRepo\mockito\mockito-extensions\mockito-proxy\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:mockito-subclass:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\mockito-subclass\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-extensions\mockito-subclass\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-extensions\mockito-subclass\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:mockito-android:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\mockito-android\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-extensions\mockito-android\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-extensions\mockito-android\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:mockito-junit-jupiter:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\mockito-junit-jupiter\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-extensions\mockito-junit-jupiter\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-extensions\mockito-junit-jupiter\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:groovy-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-tests\build\reports\dependency-graph\dependency-graph.png                                                                                
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-tests\build\reports\dependency-graph\dependency-graph.svg                                                                                

> Task :mockito-integration-tests:groovy-inline-tests:generateDependencyGraph                                                                                                                   
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-inline-tests\build\reports\dependency-graph\dependency-graph.dot                                                                         
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-inline-tests\build\reports\dependency-graph\dependency-graph.png                                                                         
C:\GitHubRepo\mockito\mockito-integration-tests\groovy-inline-tests\build\reports\dependency-graph\dependency-graph.svg                                                                         

> Task :mockito-integration-tests:extensions-tests:generateDependencyGraph                                                                                                                      
C:\GitHubRepo\mockito\mockito-integration-tests\extensions-tests\build\reports\dependency-graph\dependency-graph.dot                                                                            
C:\GitHubRepo\mockito\mockito-integration-tests\extensions-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\extensions-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:java-21-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\java-21-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\java-21-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\java-21-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:inline-mocks-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\inline-mocks-tests\build\reports\dependency-graph\dependency-graph.dot                                                                          
C:\GitHubRepo\mockito\mockito-integration-tests\inline-mocks-tests\build\reports\dependency-graph\dependency-graph.png                                                                          
C:\GitHubRepo\mockito\mockito-integration-tests\inline-mocks-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:junit-jupiter-extension-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-extension-tests\build\reports\dependency-graph\dependency-graph.dot                                                               
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-extension-tests\build\reports\dependency-graph\dependency-graph.png                                                               
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-extension-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-extensions:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-extensions\build\reports\dependency-graph\dependency-graph.dot                                                                                                    
C:\GitHubRepo\mockito\mockito-extensions\build\reports\dependency-graph\dependency-graph.png                                                                                                    
C:\GitHubRepo\mockito\mockito-extensions\build\reports\dependency-graph\dependency-graph.svg

> Task :generateDependencyGraph
C:\GitHubRepo\mockito\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\build\reports\dependency-graph\dependency-graph.png                                                                                                                       
C:\GitHubRepo\mockito\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:kotlin-release-coroutines-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-release-coroutines-tests\build\reports\dependency-graph\dependency-graph.dot                                                             
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-release-coroutines-tests\build\reports\dependency-graph\dependency-graph.png                                                             
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-release-coroutines-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:junit-jupiter-parallel-tests:generateDependencyGraph                                                                                                          
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-parallel-tests\build\reports\dependency-graph\dependency-graph.dot                                                                
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-parallel-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-parallel-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:junit-jupiter-inline-mock-maker-extension-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-inline-mock-maker-extension-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-inline-mock-maker-extension-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\junit-jupiter-inline-mock-maker-extension-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:kotlin-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\kotlin-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:memory-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\memory-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\memory-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\memory-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:programmatic-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\programmatic-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\programmatic-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\programmatic-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:osgi-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\osgi-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\osgi-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\osgi-tests\build\reports\dependency-graph\dependency-graph.svg

> Task :mockito-integration-tests:module-tests:generateDependencyGraph
C:\GitHubRepo\mockito\mockito-integration-tests\module-tests\build\reports\dependency-graph\dependency-graph.dot
C:\GitHubRepo\mockito\mockito-integration-tests\module-tests\build\reports\dependency-graph\dependency-graph.png
C:\GitHubRepo\mockito\mockito-integration-tests\module-tests\build\reports\dependency-graph\dependency-graph.svg
```
