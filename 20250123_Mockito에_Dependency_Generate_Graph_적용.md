[Dependency Generate Graph (Gradle Plugin) 설명, 설치 및 시각화 사용 방법](https://chaehwanli.wordpress.com/2025/01/23/depgraph-gradle-plugin/)

1. build.gradle.kts plugin 추가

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