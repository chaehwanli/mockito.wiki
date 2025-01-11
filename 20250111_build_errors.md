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


***
