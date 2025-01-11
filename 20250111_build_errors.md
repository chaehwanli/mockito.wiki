# 해결됨

# 해결 방법
- 최신 [AdoptOpenJDK](https://adoptium.net/temurin/releases/) 으로 새로 설치함
``` bash
> java -version
openjdk version "21.0.5" 2024-10-15 LTS
OpenJDK Runtime Environment Temurin-21.0.5+11 (build 21.0.5+11-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.5+11 (build 21.0.5+11-LTS, mixed mode, sharing)
```
- 기존 사용하던 [AdoptOpenJDK](https://adoptium.net/temurin/releases/) 가 21년에 설치된 것
``` bash
AdoptOpenJDK\jdk-11.0.11.9-openj9\bin>java.exe -version
openjdk version "11.0.11" 2021-04-20
OpenJDK Runtime Environment AdoptOpenJDK-11.0.11+9 (build 11.0.11+9)
Eclipse OpenJ9 VM AdoptOpenJDK-11.0.11+9 (build openj9-0.26.0, JRE 11 Windows 10 amd64-64-Bit Compressed References 20210421_976 (JIT enabled, AOT enabled)
OpenJ9   - b4cc246d9
OMR      - 162e6f729
JCL      - 7796c80419 based on jdk-11.0.11+9)
```

***

# Task :buildSrc:generatePrecompiledScriptPluginAccessors FAILED

```bash
 ./gradlew.bat build
> Task :buildSrc:generatePrecompiledScriptPluginAccessors FAILED

FAILURE: Build failed with an exception.
                                                                                                                                                                
* What went wrong:
Execution failed for task ':buildSrc:generatePrecompiledScriptPluginAccessors'.
> Failed to generate type-safe Gradle model accessors for the following precompiled script plugins:
   - src/main/kotlin/mockito.library-conventions.gradle.kts
   > java.lang.UnsupportedClassVersionError: JVMCFRE003 잘못된 주 버전; 클래스=aQute/bnd/gradle/BndBuilderPlugin, 오프셋=6

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Get more help at https://help.gradle.org.

Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/8.10.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.   

BUILD FAILED in 55s
5 actionable tasks: 2 executed, 3 up-to-date
```

네, `Execution failed for task ':buildSrc:generatePrecompiledScriptPluginAccessors'` 에러와 함께 `java.lang.UnsupportedClassVersionError: JVMCFRE003 잘못된 주 버전` 에러가 발생하는 것은 Java 버전 호환성 문제로 인한 일반적인 오류입니다. 특히 Gradle 플러그인이나 라이브러리가 사용하는 Java 버전과 프로젝트에서 사용하는 Java 버전이 다를 때 발생합니다.

**에러 원인 분석:**

*   `java.lang.UnsupportedClassVersionError: JVMCFRE003 잘못된 주 버전; 클래스=aQute/bnd/gradle/BndBuilderPlugin, 오프셋=6` 에러는 `aQute/bnd/gradle/BndBuilderPlugin` 클래스가 현재 프로젝트의 Java 버전보다 높은 버전으로 컴파일되었음을 의미합니다.
*   `'src/main/kotlin/mockito.library-conventions.gradle.kts'` 파일과 관련된 빌드 오류는 이 플러그인이 사용 중인 Java 버전과 호환되지 않음을 의미합니다.
*   Mockito 프로젝트의 `buildSrc`는 Gradle 플러그인 코드를 포함하며, 이 코드는 프로젝트 빌드에 사용됩니다.

**해결 방법:**

이 오류를 해결하려면 다음 단계를 시도해 볼 수 있습니다.

1.  **프로젝트 Java 버전 확인:**
    *   Mockito 프로젝트가 사용하는 Java 버전을 확인합니다. 일반적으로 `gradle.properties` 파일이나 `build.gradle` 파일에서 Java 버전을 명시합니다.
    *   `gradle.properties` 파일에서 `org.gradle.jvmargs=-Xmx2g` 부분 아래에 다음 설정을 확인하거나 추가합니다.
        ```properties
        kotlin.jvm.target.version=1.8   # 또는 11, 17, (일반적으로 1.8 이상)
        ```
    *   `build.gradle` 파일에서 `java.sourceCompatibility`와 `java.targetCompatibility` 설정을 확인합니다.
        ```gradle
        java {
            sourceCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
            targetCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
        }
        ```
    *   이 설정이 프로젝트에서 사용하려는 Java 버전과 일치하는지 확인합니다.

2.  **JDK 버전 일치:**
    *   프로젝트에서 사용하는 Java 버전과 시스템에 설치된 JDK 버전이 일치하는지 확인합니다.
    *   터미널에서 `java -version` 명령어를 실행하여 현재 사용 중인 Java 버전을 확인합니다.
    *   필요에 따라 프로젝트에서 사용하는 Java 버전과 일치하는 JDK 버전을 설치하고 환경 변수를 업데이트합니다.

3.  **Gradle 설정 확인:**
    *   `gradle.properties` 파일에서 Gradle JVM을 설정하는 부분을 확인합니다.
    *   `org.gradle.jvmargs` 설정을 확인하여 JVM 메모리 설정을 수정합니다 (필요한 경우).
    *   `org.gradle.java.home` 설정을 사용하여 사용할 JDK 경로를 명시적으로 지정합니다.

4.  **Gradle 버전 확인:**
    *   Mockito 프로젝트에서 사용하는 Gradle 버전과 시스템에 설치된 Gradle 버전이 호환되는지 확인합니다.
    *   `gradlew -v` 명령어를 사용하여 현재 사용 중인 Gradle 버전을 확인합니다.
    *   필요에 따라 Gradle 버전을 업데이트하거나, 프로젝트의 `gradle/wrapper/gradle-wrapper.properties` 파일에서 Gradle 버전을 수정합니다.
        ```properties
        distributionUrl=https\://services.gradle.org/distributions/gradle-8.5-bin.zip  # 최신 버전 또는 호환되는 버전
        ```

5.  **Bnd 플러그인 버전 확인 (필요시):**
    *   에러 메시지에 `aQute/bnd/gradle/BndBuilderPlugin`과 관련된 문제가 있으므로 이 플러그인 버전을 확인합니다.
    *   Mockito 프로젝트에서 사용하는 Bnd 플러그인 버전이 최신 버전인지 확인합니다.
    *   `build.gradle` 파일에서 `bnd` 플러그인 의존성을 확인하고 필요에 따라 업데이트합니다.
        ```gradle
        plugins {
            id("biz.aQute.bnd.builder") version "5.1.0" // 또는 최신 버전
        }
        ```

6.  **Gradle 캐시 정리:**
    *   Gradle 캐시가 손상되었을 경우에도 빌드 오류가 발생할 수 있습니다.
    *   터미널에서 다음 명령어를 실행하여 Gradle 캐시를 정리합니다.
        ```bash
        ./gradlew clean --stop
        ```
        (Windows에서는 `gradlew.bat clean --stop`)

7.  **재빌드:**
    *   위 단계를 모두 완료한 후 다시 빌드 명령어를 실행합니다.
        ```bash
        ./gradlew build
        ```
        (Windows에서는 `gradlew.bat build`)

**세부 해결 단계:**

1.  **`gradle.properties` 파일 확인 및 수정:**
    *   Mockito 프로젝트 루트 디렉토리에서 `gradle.properties` 파일을 열고 다음 설정을 확인하거나 추가합니다.
        ```properties
        kotlin.jvm.target.version=1.8
        org.gradle.jvmargs=-Xmx2g
        org.gradle.java.home=/path/to/your/jdk   # JDK 경로 명시적으로 설정 (예: C:/Program Files/Java/jdk-1.8.0_361)
        ```
2.  **`build.gradle` 파일 수정:**
    *   Mockito 프로젝트 루트 디렉토리의 `build.gradle` 파일에서 다음 설정을 확인하거나 수정합니다.
       ```gradle
        java {
            sourceCompatibility = JavaVersion.VERSION_1_8
            targetCompatibility = JavaVersion.VERSION_1_8
        }

        plugins {
            id("biz.aQute.bnd.builder") version "5.1.0" // Bnd 플러그인 버전 확인
        }
       ```
3.  **JDK 버전 일치 확인 및 변경:**
    *   터미널에서 `java -version`을 실행하여 현재 JDK 버전을 확인하고, 필요에 따라 JDK를 재설치하거나 환경 변수를 업데이트합니다.
    *   VS Code 재시작

4.  **Gradle Wrapper 확인 및 업데이트:**
    *   `gradle/wrapper/gradle-wrapper.properties` 파일을 열고 `distributionUrl`을 확인하여 Gradle 버전을 확인하고 최신 버전으로 업데이트합니다.
    *   Gradle 캐시를 정리하고 다시 빌드합니다.

**주의 사항:**
*   JDK 버전과 Gradle 버전은 서로 호환되는 버전을 사용해야 합니다. JDK 1.8의 경우, Gradle 7.x 또는 8.x 버전을 사용하는 것이 일반적입니다.
*   위의 설정 변경 후에는 VS Code를 재시작하거나, 터미널을 닫았다가 다시 열어 변경 사항을 적용합니다.

위 단계를 차례대로 실행해 보면 `Execution failed for task ':buildSrc:generatePrecompiledScriptPluginAccessors'` 에러를 해결하고 Mockito 프로젝트를 성공적으로 빌드할 수 있을 것입니다. 만약 위의 단계를 모두 시도해도 문제가 해결되지 않으면, 추가적인 오류 메시지나 프로젝트 설정을 알려주시면 더 자세한 도움을 드릴 수 있습니다.


***

# Mockito 프로젝트에서 사용하는 java version 확인 방법
Mockito 프로젝트에서 사용하는 Java 버전을 확인하는 방법은 여러 가지가 있습니다. 가장 확실하고 정확한 방법들을 중심으로 설명해 드리겠습니다.

**1. `gradle.properties` 파일 확인:**

*   Mockito 프로젝트의 루트 디렉토리에는 `gradle.properties` 파일이 있습니다. 이 파일은 Gradle 빌드에 사용되는 설정들을 포함하고 있습니다.
*   이 파일에서 `kotlin.jvm.target.version` 속성을 찾습니다. 이 속성은 Kotlin 코드가 컴파일될 때 사용되는 JVM 버전을 지정합니다.
    ```properties
    kotlin.jvm.target.version=1.8  # 또는 11, 17 등
    ```
*   만약 이 속성이 없다면, `org.gradle.jvmargs` 설정에서 `-source` 또는 `-target` 옵션을 찾아봅니다 (드물게 사용됨).

**2. `build.gradle` 또는 `build.gradle.kts` 파일 확인:**

*   Mockito 프로젝트 루트 디렉토리에는 `build.gradle` (Groovy) 또는 `build.gradle.kts` (Kotlin) 파일이 있습니다. 이 파일은 프로젝트의 빌드 설정과 의존성을 정의합니다.
*   **Groovy DSL (`build.gradle`)** 파일에서 `java` 블록을 찾아 `sourceCompatibility`와 `targetCompatibility` 속성을 확인합니다.
    ```groovy
    java {
        sourceCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
        targetCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
    }
    ```
*   **Kotlin DSL (`build.gradle.kts`)** 파일에서 `java` 블록을 찾고 `sourceCompatibility`와 `targetCompatibility` 속성을 확인합니다.
    ```kotlin
    java {
        sourceCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
        targetCompatibility = JavaVersion.VERSION_1_8  // 또는 VERSION_11, VERSION_17
    }
    ```
*   `sourceCompatibility`는 소스 코드를 컴파일할 때 사용할 Java 버전을 지정하고, `targetCompatibility`는 컴파일된 코드가 실행될 수 있는 최소 Java 버전을 지정합니다. 일반적으로 이 두 속성은 동일한 값으로 설정됩니다.

**3. Gradle Task를 사용한 정보 확인:**

*   Gradle은 프로젝트의 다양한 정보를 확인하는 데 사용할 수 있는 Task를 제공합니다.
*   VS Code 터미널 또는 명령줄에서 다음 명령어를 실행하여 Java 버전을 포함한 프로젝트 정보를 확인할 수 있습니다.
    ```bash
    ./gradlew properties  # macOS/Linux
    gradlew.bat properties # Windows
    ```
*   출력 결과에서 `java.sourceCompatibility`와 `java.targetCompatibility` 속성을 찾아보면 됩니다.
*   또한 출력에서 `kotlin.jvm.target.version` 정보도 함께 확인할 수 있습니다.

**4. IDE (VS Code 또는 IntelliJ IDEA) 활용:**

*   **VS Code:** VS Code에서 프로젝트를 열고 `build.gradle` 또는 `build.gradle.kts` 파일을 열면, Java 확장 기능이 이 파일에서 사용되는 Java 버전을 자동으로 인식하여 보여줍니다.
*   **IntelliJ IDEA:** IntelliJ IDEA에서 프로젝트를 열면, Gradle 설정에서 Java 버전을 확인하거나, `File` > `Project Structure` 메뉴를 통해 프로젝트의 설정된 Java 버전을 확인할 수 있습니다.

**5. Java 버전 추론:**

*   위의 방법으로 명시적으로 Java 버전이 설정되지 않은 경우, 일반적으로 다음 규칙을 따릅니다.
    *   `sourceCompatibility`와 `targetCompatibility`가 명시되지 않은 경우, Gradle은 기본적으로 프로젝트가 실행되는 환경의 Java 버전을 사용합니다. (하지만 프로젝트 빌드를 위해 의도적으로 명시하는 것이 좋습니다.)
    *   Kotlin 프로젝트는 `kotlin.jvm.target.version` 설정을 따르며, 이 설정이 없으면 Gradle 설정에 따른 기본 JVM 버전이 사용됩니다.

**주의 사항:**

*   Mockito 프로젝트는 일반적으로 Java 8, Java 11, 또는 Java 17과 같은 LTS (Long-Term Support) 버전을 사용합니다.
*   프로젝트의 Java 버전은 빌드 환경 (JDK)과 일치해야 하며, 그렇지 않으면 컴파일 오류 또는 런타임 오류가 발생할 수 있습니다.
*   만약 Java 버전이 명시적으로 설정되어 있지 않다면, 명시적으로 설정하여 빌드 및 실행 환경의 호환성을 높이는 것이 좋습니다.

**Mockito GitHub 저장소 예시:**

*   Mockito의 GitHub 저장소([https://github.com/mockito/mockito](https://github.com/mockito/mockito))에서 `gradle.properties` 파일을 확인하면 `kotlin.jvm.target.version`을 확인할 수 있으며 `build.gradle.kts` 파일을 확인하면 `sourceCompatibility`와 `targetCompatibility`를 확인할 수 있습니다.

이러한 방법들을 통해 Mockito 프로젝트에서 사용하는 Java 버전을 정확하게 확인할 수 있습니다. 프로젝트 빌드 시 Java 버전 관련 오류가 발생하면, 이 정보를 참고하여 해결할 수 있습니다. 혹시 다른 궁금한 점이 있다면 언제든지 다시 질문해주세요.

***
# `mockito.test.java=auto` 설명

`mockito.test.java=auto` 설정은 Mockito 프로젝트에서 테스트 코드를 자동으로 찾고 실행하는 기능을 활성화하는 데 사용되는 설정입니다. 이 설정은 주로 Gradle 빌드 시스템과 함께 사용되며, 테스트 코드의 발견 및 실행 방식을 제어합니다.

**`mockito.test.java=auto` 설정의 의미**

*   **`mockito.test.java`**: 이 속성은 Mockito 프로젝트 내부에서 테스트 코드를 처리하는 방식을 제어하는 사용자 정의 속성입니다.
*   **`auto`**: 이 값은 테스트 코드를 자동으로 검색하고 실행하는 기능을 활성화한다는 의미입니다.

**동작 방식**

`mockito.test.java=auto` 설정이 활성화되면 Mockito 프로젝트의 Gradle 빌드 스크립트는 다음과 같은 동작을 수행합니다.

1.  **테스트 코드 자동 검색:**
    *   Gradle은 프로젝트의 소스 코드 디렉토리를 자동으로 검색하여 테스트 코드를 찾습니다.
    *   일반적으로 `src/test/java` 또는 `src/test/kotlin` 디렉토리에 위치한 테스트 코드를 찾습니다.
    *   테스트 코드는 `JUnit` 또는 `TestNG`와 같은 테스트 프레임워크를 사용하여 작성됩니다.

2.  **테스트 코드 실행:**
    *   Gradle의 `test` task가 실행되면, 자동으로 찾은 테스트 코드를 실행합니다.
    *   테스트 결과는 빌드 로그에 출력되고, 테스트 통과 또는 실패 여부를 확인할 수 있습니다.

3.  **테스트 실행 설정 자동화:**
    *   `mockito.test.java=auto` 설정은 테스트 코드 발견 및 실행에 필요한 설정을 자동으로 구성하여 개발자가 별도로 설정을 변경할 필요를 줄여줍니다.

**Mockito 프로젝트에서의 사용 예시**

Mockito 프로젝트에서 `mockito.test.java=auto` 설정은 주로 `gradle.properties` 파일에 정의됩니다. 이 설정은 테스트 코드 자동 실행을 활성화하는 간단한 토글 역할을 합니다.

```properties
mockito.test.java=auto
```

**Gradle 빌드 스크립트에서의 활용**

`mockito.test.java=auto` 설정은 주로 `build.gradle` 또는 `build.gradle.kts` 파일에서 다음과 같이 활용됩니다.

*   **Groovy DSL (`build.gradle`)**

    ```groovy
    if (project.hasProperty('mockito.test.java') && project.mockito.test.java == 'auto') {
        // 테스트 자동 실행 설정 활성화
        test {
            useJUnitPlatform() // JUnit 5 플랫폼 사용 (필요에 따라)
            testLogging {
              events 'passed', 'skipped', 'failed'
           }
        }
    }
    ```

*   **Kotlin DSL (`build.gradle.kts`)**

    ```kotlin
    if (project.hasProperty("mockito.test.java") && project.property("mockito.test.java") == "auto") {
        tasks.test {
            useJUnitPlatform() // JUnit 5 플랫폼 사용 (필요에 따라)
            testLogging {
              events("passed", "skipped", "failed")
           }
       }
    }
    ```

**`mockito.test.java=auto` 설정의 장점**

*   **자동화:** 테스트 코드 검색 및 실행을 자동으로 처리하여 개발 편의성을 높입니다.
*   **편의성:** 테스트 실행을 위해 별도의 설정을 변경하거나 구성할 필요가 없습니다.
*   **유연성:** 필요에 따라 `mockito.test.java` 속성을 `auto` 또는 다른 값으로 변경하여 테스트 방식을 조절할 수 있습니다.

**주의사항**

*   `mockito.test.java=auto` 설정은 Mockito 프로젝트 내에서 사용되는 사용자 정의 속성이므로, 다른 프로젝트에서는 동일한 속성이 없을 수 있습니다.
*   이 설정은 Gradle 빌드 스크립트에서 사용되어야 하며, 단순히 속성을 정의하는 것만으로는 동작하지 않습니다.

**요약**

`mockito.test.java=auto` 설정은 Mockito 프로젝트에서 테스트 코드를 자동으로 찾고 실행하는 기능을 활성화하는 데 사용되는 사용자 정의 속성입니다. 이 설정을 통해 테스트 코드 실행을 자동화하고, 개발 편의성을 높일 수 있습니다. 테스트 코드 관리에 유연성을 제공하며, 개발자가 테스트 실행 설정을 일일이 관리할 필요성을 줄여줍니다.

궁금한 점이 있으면 언제든지 다시 질문해주세요.
