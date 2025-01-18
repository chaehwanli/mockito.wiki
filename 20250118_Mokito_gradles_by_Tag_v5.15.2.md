Mockito 프로젝트의 Gradle 빌드 설정 (v5.15.2 태그 기준)을 분석하여, 플러그인 참조 관계, Gradle 호출 관계, 정의된 태스크(task)들을 표로 정리해 드리겠습니다.

**Mockito Gradle 빌드 구조 (v5.15.2 기준)**

| 분류           | 항목                                  | 설명                                                                                                                                                                                                                            | 관련 파일/모듈                       |
|----------------|--------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| **플러그인 (Plugins)** | `java-library`                    | Java 라이브러리 프로젝트를 위한 핵심 플러그인. 소스 코드 컴파일, JAR 파일 생성 등의 기본 기능 제공                                                                                                                                  | 모든 Java 모듈                        |
|                | `maven-publish`                    | Maven 저장소에 라이브러리 배포를 위한 플러그인                                                                                                                                                                              | 모든 Java 모듈                        |
|                | `net.ltgt.errorprone`              | Error Prone 정적 분석 도구 플러그인                                                                                                                                                                                  | 모든 Java 모듈                        |
|                | `signing`                       | Gradle 서명 플러그인, 릴리즈 artifact 에 서명 추가                                                                                                                                               | 모든 Java 모듈                        |
|                | `jacoco`                          | JaCoCo 코드 커버리지 플러그인                                                                                                                                                                                 | 테스트 관련 모듈 (`test` task 존재 모듈)            |
|                | `com.gradle.build-scan`                  | Gradle Build Scan 플러그인, 빌드 결과 분석 및 공유                                                                                                                                                                                 | 모든 모듈 |
|                | `mockito.java-conventions`          | Mockito Java 모듈의 공통 빌드 규칙을 정의하는 사용자 정의 플러그인 (플러그인 정의 코드 내 존재)                                                                                                                                          | 모든 Java 모듈                        |
|                | `mockito.test-conventions`         | Mockito 테스트 모듈의 공통 빌드 규칙을 정의하는 사용자 정의 플러그인 (플러그인 정의 코드 내 존재)                                                                                                                                        | `mockito-junit-jupiter` 및 테스트 관련 모듈         |
|                | `mockito.test-retry-conventions`     | 테스트 재시도 설정을 위한 사용자 정의 플러그인 (플러그인 정의 코드 내 존재)                                                                                                                                                            | `mockito-junit-jupiter` 및 테스트 관련 모듈         |
|                | `mockito.test-launcher-conventions`  | 테스트 실행 관련 설정을 위한 사용자 정의 플러그인 (플러그인 정의 코드 내 존재)                                                                                                                                                            | `mockito-junit-jupiter` 및 테스트 관련 모듈         |
| **Gradle 호출 관계**    | `settings.gradle.kts`              | 모든 하위 모듈을 포함하고, 모듈별로 다른 설정들을 적용하는 역할                                                                                                                                                                       | 루트 프로젝트 (`mockito`)       |
|                | `build.gradle.kts` (루트)         | 모든 하위 모듈에 공통적으로 적용되는 설정 (플러그인 적용, 저장소 설정 등) 정의.                                                                                                                                                             | 루트 프로젝트 (`mockito`)        |
|                | `build.gradle.kts` (모듈별)         | 각 모듈에 특화된 설정을 정의. 대부분의 모듈은 `mockito.java-library-conventions.gradle.kts` 또는 `mockito.test-conventions.gradle.kts` 설정 적용                                                                                     | 각 모듈                             |
|                | `mockito.java-library-conventions.gradle.kts` | Java 라이브러리 모듈의 공통 설정 정의 (Java 컴파일 설정, Maven 배포 설정 등)                                                                                                                                                    | Java 라이브러리 모듈                    |
|                | `mockito.test-conventions.gradle.kts`   | 테스트 관련 모듈의 공통 설정 정의 (테스트 실행 설정, JUnit 설정 등)                                                                                                                                                         | 테스트 관련 모듈                    |
|                | `gradle/libs.versions.toml`        | 의존성 관리 정보 (버전 정보) 정의                                                                                                                                                                                           | 루트 프로젝트(`mockito`) 및 모든 하위 모듈      |
|                | `gradle.properties`           | Gradle 빌드 속성 설정                                                                                                                                                                              | 루트 프로젝트 (`mockito`)                  |
| **태스크 (Tasks)**      | `compileJava`                 | Java 소스 코드 컴파일                                                                                                                                                                                                  | Java 관련 모듈                       |
|                | `test`                         | 테스트 실행                                                                                                                                                                                                  | 테스트 관련 모듈                    |
|                | `jar`                          | JAR 파일 생성                                                                                                                                                                                                 | Java 라이브러리 모듈                    |
|                | `javadoc`                      | Javadoc API 문서 생성                                                                                                                                                                                  | Java 라이브러리 모듈                    |
|                | `publishToMavenLocal`           | Maven Local 저장소에 배포                                                                                                                                                                                 | 모든 배포 가능한 모듈            |
|                | `publish`                | Maven 원격 저장소에 배포                                                                                                                                                                                 | 모든 배포 가능한 모듈            |
|                | `signing`                   | JAR 파일에 서명                                                                                                                                                                                 | 모든 배포 가능한 모듈            |
|                | `jacocoTestReport`                  | JaCoCo 테스트 커버리지 보고서 생성                                                                                                                                                                          | 테스트 관련 모듈                    |
|                | `check`                         | 코드 분석, 테스트 등을 종합적으로 실행                                                                                                                                                                                    | 모든 모듈                            |
|                | `build`                        | 모든 빌드 단계를 실행                                                                                                                                                                                     | 모든 모듈                            |

**세부 설명:**

*   **플러그인 (Plugins):**
    *   Mockito 프로젝트는 Java 라이브러리 프로젝트이므로 `java-library` 플러그인을 사용합니다.
    *   `maven-publish` 플러그인을 사용하여 Maven Central과 같은 저장소에 라이브러리를 배포합니다.
    *   `errorprone` 플러그인을 사용하여 코드의 잠재적 버그를 검사합니다.
    *   Mockito 자체적으로 정의한 플러그인 (`mockito.java-conventions`, `mockito.test-conventions` 등)을 사용하여, 공통 빌드 설정들을 모듈에 적용합니다.
*   **Gradle 호출 관계:**
    *   `settings.gradle.kts` 파일은 다중 모듈 프로젝트에서 하위 모듈들을 설정하고, 전체 프로젝트의 구조를 정의합니다.
    *   루트 `build.gradle.kts` 파일은 모든 하위 모듈에 공통적인 설정을 적용합니다.
    *   각 모듈의 `build.gradle.kts` 파일은 해당 모듈에 특화된 설정을 정의하며, 필요에 따라 공통 설정 파일을 적용합니다.
    *   `mockito.java-library-conventions.gradle.kts` 와  `mockito.test-conventions.gradle.kts` 파일은 각 모듈별 설정을 일관성 있게 관리하고 재사용성을 높입니다.
*   **태스크 (Tasks):**
    *   `compileJava`는 Java 소스 코드를 컴파일하는 태스크입니다.
    *   `test`는 테스트 코드를 실행하는 태스크입니다.
    *   `jar`는 JAR 파일을 생성하는 태스크입니다.
    *   `javadoc`은 Java API 문서를 생성하는 태스크입니다.
    *   `publishToMavenLocal`, `publish`는 각각 Maven Local 저장소 및 원격 저장소에 라이브러리를 배포하는 태스크입니다.
    *   `signing` 은 생성된 artifact에 서명하는 태스크입니다.
    *   `jacocoTestReport`는 JaCoCo 코드 커버리지 보고서를 생성하는 태스크입니다.
    *   `check`는 코드 분석, 테스트 실행 등을 포함한 통합적인 검증 작업을 수행합니다.
    *    `build`는 모든 빌드 단계를 실행하는 태스크입니다.

**참고 사항:**

*   이 표는 Mockito v5.15.2 태그를 기준으로 작성되었습니다.
*   실제 프로젝트 구조는 변경될 수 있으며, 최신 브랜치와는 다를 수 있습니다.
*   일부 사용자 정의 태스크 및 설정은 생략되었을 수 있습니다.

이 표가 Mockito 프로젝트의 Gradle 빌드 설정을 이해하는 데 도움이 되기를 바랍니다. 추가적인 질문이 있으시면 언제든지 물어보세요.
