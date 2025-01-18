## 재현 가능한 빌드 체크리스트 (Reproducible Build Checklist) - 표 형식

이 표는 빌드 설정에서 재현 가능한 빌드를 방해할 수 있는 요소들을 점검하고, 이를 개선하기 위한 작업들을 포함합니다.

**[영문] Reproducible Build Checklist (English)**

| ID | Task                                  | Description                                                                                | Check |
|----|---------------------------------------|--------------------------------------------------------------------------------------------|-------|
| I  | **Build Environment Analysis and Isolation** |                                                                                             |       |
| I.1| Analyze Build Environment             | Identify current build environment (OS, Java, Gradle, env vars).                          |  ☐    |
| I.2| Isolate Build Environment            | Use Docker/Vagrant to ensure consistent builds.                                          |  ☐    |
| II | **Build Tool and Settings Adjustment**   |                                                                                             |       |
| II.1| Review Gradle Settings                | Examine `build.gradle.kts` for issues hindering reproducibility.                             |  ☐    |
| II.2| Remove Timestamps                     | Ensure file timestamps are removed in archive files. (`isPreserveFileTimestamps = false`)   |  ☐    |
| II.3| Fix File Order                       | Ensure consistent file order within archive files. (`isReproducibleFileOrder = true`)        |  ☐    |
| II.4| Eliminate External Configurations     | Minimize use of external configuration files or environment variables.                    |  ☐    |
| II.5| Remove Random Elements                | Avoid random values or operations during the build.                                       |  ☐    |
| II.6| Manage Dependencies Precisely         | Use exact versions for dependencies; avoid ranges. Use Gradle Version Catalog.            |  ☐    |
| II.7| Handle Dependency Download Failures    | Consider using cached dependencies.                                                      |  ☐    |
| III | **Source Code Management**           |                                                                                             |       |
| III.1| Manage Source Code Changes            | Track changes using Git; specify commits for builds.                                    |  ☐    |
| III.2| Record Important Changes             | Clearly document changes that affect reproducibility in commit messages.                  |  ☐    |
| IV  | **Testing and Validation**           |                                                                                             |       |
| IV.1| Verify Reproducibility              | Run builds repeatedly; ensure identical results.                                           |  ☐    |
| IV.2| Compare Build Result Hashes           | Compare SHA-256/MD5 hashes of built files.                                                |  ☐    |
| IV.3| Compare Build Output                 | Compare file contents and order in build artifacts.                                        |  ☐    |
| V  | **Documentation and Automation**      |                                                                                             |       |
| V.1| Document Build Process                | Document all steps for reproducible builds.                                             |  ☐    |
| V.2| Automate Build Process                | Use scripts/tools; consider CI/CD like GitHub Actions.                                    |  ☐    |
| VI | **Continuous Maintenance**            |                                                                                             |       |
| VI.1| Manage Build Environment Changes      | Ensure reproducibility is maintained when build environments/tools change.                 |  ☐    |
| VI.2| Manage New Dependencies              | Ensure new dependencies are added with reproducibility in mind.                            |  ☐    |

**[한글] 재현 가능한 빌드 체크리스트 (Korean)**

| ID | 작업                               | 설명                                                                                       | 확인 |
|----|------------------------------------|--------------------------------------------------------------------------------------------|-----|
| I  | **빌드 환경 분석 및 격리**          |                                                                                             |     |
| I.1| 빌드 환경 분석                     | 현재 빌드 환경 (OS, Java, Gradle, 환경 변수 등)을 파악합니다.                                |  ☐  |
| I.2| 빌드 환경 격리                     | Docker/Vagrant 등을 사용하여 일관된 빌드 환경을 보장합니다.                                   |  ☐  |
| II | **빌드 도구 및 설정 조정**          |                                                                                             |     |
| II.1| Gradle 설정 검토                   | `build.gradle.kts` 파일에서 재현성을 방해하는 요소를 확인합니다.                                 |  ☐  |
| II.2| 타임스탬프 제거                   | 아카이브 파일 생성 시 파일 타임스탬프를 제거합니다. (`isPreserveFileTimestamps = false`)        |  ☐  |
| II.3| 파일 순서 고정                     | 아카이브 파일 내 파일 순서를 일정하게 유지합니다. (`isReproducibleFileOrder = true`)        |  ☐  |
| II.4| 외부 설정 제거                     | 외부 설정 파일이나 환경 변수 사용을 최소화합니다.                                            |  ☐  |
| II.5| 랜덤 요소 제거                     | 빌드 과정에서 랜덤 값 또는 작업을 사용하지 않습니다.                                           |  ☐  |
| II.6| 의존성 정확히 관리                 | 의존성 버전을 정확하게 지정하고, 범위 지정을 피합니다. Gradle 버전 카탈로그를 사용합니다.       |  ☐  |
| II.7| 의존성 다운로드 실패 처리             | 캐시된 의존성을 사용하는 것을 고려합니다.                                                  |  ☐  |
| III| **소스 코드 관리**                |                                                                                             |     |
| III.1| 소스 코드 변경 관리                | Git을 사용하여 모든 변경 사항을 추적하고 빌드 시 특정 커밋을 사용합니다.                       |  ☐  |
| III.2| 중요 변경 사항 기록                | 재현성에 영향을 미치는 변경 사항을 커밋 메시지에 명확하게 기록합니다.                           |  ☐  |
| IV | **테스트 및 검증**                |                                                                                             |     |
| IV.1| 재현성 검증                       | 빌드를 반복 실행하여 결과가 동일한지 확인합니다.                                             |  ☐  |
| IV.2| 빌드 결과 해시 비교                 | 빌드된 파일의 SHA-256/MD5 해시를 비교합니다.                                                |  ☐  |
| IV.3| 빌드 결과 비교                     | 빌드 결과물의 파일 내용 및 파일 순서를 비교합니다.                                            |  ☐  |
| V  | **문서화 및 자동화**              |                                                                                             |     |
| V.1| 빌드 과정 문서화                   | 재현 가능한 빌드 단계를 문서화합니다.                                                        |  ☐  |
| V.2| 빌드 자동화                       | 스크립트/도구를 사용; GitHub Actions와 같은 CI/CD를 고려합니다.                              |  ☐  |
| VI | **지속적인 유지보수**             |                                                                                             |     |
| VI.1| 빌드 환경 변경 관리               | 빌드 환경/도구가 변경될 때 재현성을 유지하도록 합니다.                                      |  ☐  |
| VI.2| 새로운 의존성 관리                 | 새로운 의존성을 추가할 때 재현성을 염두에 두고 추가합니다.                                       |  ☐  |

**사용 방법:**

*   각 항목에 대해 해당 작업을 완료했으면 "☐"를 "☑"로 체크합니다.
*   체크리스트를 사용하여 재현 가능한 빌드를 구성하는 데 도움이 되기를 바랍니다.

