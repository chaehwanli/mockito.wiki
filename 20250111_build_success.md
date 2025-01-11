``` bash
PS C:\GitHubRepo\mockito> java -version
openjdk version "21.0.5" 2024-10-15 LTS
OpenJDK Runtime Environment Temurin-21.0.5+11 (build 21.0.5+11-LTS)
PS C:\GitHubRepo\mockito> gradle -v

------------------------------------------------------------
Gradle 8.4
------------------------------------------------------------

Build time:   2023-10-04 20:52:13 UTC
Revision:     e9251e572c9bd1d01e503a0dfdf43aedaeecdc3f

Kotlin:       1.9.10
Groovy:       3.0.17
Ant:          Apache Ant(TM) version 1.10.13 compiled on January 4 2023
JVM:          21.0.5 (Eclipse Adoptium 21.0.5+11-LTS)
OS:           Windows 11 10.0 amd64

PS C:\GitHubRepo\mockito> ./gradlew.bat build
Starting a Gradle Daemon, 1 incompatible and 1 stopped Daemons could not be reused, use --status for details

> Task :buildSrc:generatePrecompiledScriptPluginAccessors
Building version '5.15.3-SNAPSHOT'
  - reason: shipkit-auto-version deduced snapshot based on tag: 'v5.15.2'

> Configure project :
Building version '5.15.3-SNAPSHOT'
  - reason: shipkit-auto-version deduced snapshot based on tag: 'v5.15.2'

> Task :mockito-core:compileJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.
Note: C:\GitHubRepo\mockito\mockito-core\src\main\java\org\mockito\internal\configuration\plugins\DefaultMockitoPlugins.java uses or overrides a deprecated API that is marked for removal.
Note: Recompile with -Xlint:removal for details.
Note: Some input files use unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.                                                                                             

> Task :mockito-extensions:mockito-proxy:test



> Task :mockito-extensions:mockito-subclass:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:groovy-inline-tests:test                                                                                     



> Task :mockito-extensions:mockito-proxy:test

  6 passing (45.4s)


> Task :mockito-integration-tests:groovy-tests:test



> Task :mockito-extensions:mockito-subclass:test

  2 passing (44.6s)


> Task :mockito-integration-tests:inline-mocks-tests:test



OpenJDK 64-Bit Server VM warning:
> Task :mockito-integration-tests:java-21-tests:testWithBytebuddyAgent



Sharing is only supported for boot loader classes because bootstrap classpath has been appended                                                
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:groovy-inline-tests:test

  1 passing (1m 8s)


> Task :mockito-extensions:mockito-junit-jupiter:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:java-21-tests:testWithBytebuddyAgent

  8 passing (31.8s)


> Task :mockito-integration-tests:java-21-tests:testWithEnableDynamicAgentLoading



> Task :mockito-core:compileTestFixturesJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.                                                                                           

> Task :mockito-integration-tests:inline-mocks-tests:test

  63 passing (1m 9s)

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:junit-jupiter-extension-tests:test                                                                           



> Task :mockito-integration-tests:groovy-tests:test

  1 passing (1m 48s)

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:junit-jupiter-inline-mock-maker-extension-tests:test                                                         



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-extensions:mockito-errorprone:compileTestJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:junit-jupiter-inline-mock-maker-extension-tests:test                                                         

  6 passing (26.2s)


> Task :mockito-integration-tests:junit-jupiter-extension-tests:test

  1 passing (31.9s)


> Task :mockito-integration-tests:junit-jupiter-parallel-tests:test



> Task :mockito-integration-tests:java-21-tests:testWithEnableDynamicAgentLoading

  8 passing (1m 27s)


> Task :mockito-extensions:mockito-errorprone:test


WARNING: package com.sun.tools.javac.type not in jdk.compiler                                                                                  

> Task :mockito-extensions:mockito-junit-jupiter:test

  42 passing (1m 56s)

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:java-21-tests:testWithMockitoAgent



> Task :mockito-integration-tests:junit-jupiter-parallel-tests:test

  14 passing (1m 5s)


> Task :mockito-integration-tests:memory-tests:compileTestJava
Note: C:\GitHubRepo\mockito\mockito-integration-tests\memory-tests\src\test\java\org\mockito\memorytest\LocationFactoryAllocationRateTest.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

> Task :mockito-integration-tests:memory-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:kotlin-tests:test



> Task :mockito-core:compileTestJava
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.                                                                                           
Note: Some input files use or override a deprecated API that is marked for removal.
Note: Recompile with -Xlint:removal for details.
Note: Some input files use unchecked or unsafe operations.
Note: Recompile with -Xlint:unchecked for details.

> Task :mockito-integration-tests:java-21-tests:testWithMockitoAgent

  8 passing (1m 2s)


> Task :mockito-integration-tests:kotlin-release-coroutines-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:module-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:java-21-tests:test



> Task :mockito-extensions:mockito-errorprone:test

  14 passing (1m 51s)


OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:osgi-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:kotlin-release-coroutines-tests:test                                                                         

  5 passing (47.1s)


> Task :mockito-integration-tests:module-tests:test
  org.mockito.moduletest.ModuleAccessTest - cannot_read_unopened_private_field_but_exception_includes_cause

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:programmatic-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:module-tests:test
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_java_util_module[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_reading_module[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_non_reading_module[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_closed_module[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_non_opened_non_exported_module_if_unsafe_injection[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_reading_private_module[0]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_non_reading_non_exporting_module[0]
  org.mockito.moduletest.ModuleHandlingTest - cannot_define_class_in_non_opened_non_exported_module_if_lookup_injection[0]

> Task :mockito-integration-tests:memory-tests:test

  2 passing (1m 27s)


OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:kotlin-tests:test

  26 passing (1m 13s)


> Task :mockito-integration-tests:osgi-tests:test

  3 passing (35.1s)


> Task :mockito-integration-tests:module-tests:test
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_java_util_module[1]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_reading_module[1]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_non_reading_module[1]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_closed_module[1]                                                             
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_non_opened_non_exported_module_if_unsafe_injection[1]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_reading_private_module[1]
  org.mockito.moduletest.ModuleHandlingTest - can_define_class_in_open_non_reading_non_exporting_module[1]
  org.mockito.moduletest.ModuleHandlingTest - cannot_define_class_in_non_opened_non_exported_module_if_lookup_injection[1]

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:java-21-tests:test

  8 passing (1m)

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-integration-tests:module-tests:test                                                                                            

  5 passing (1m 20s)
  17 pending


> Task :mockito-integration-tests:extensions-tests:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-core:test



OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

> Task :mockito-integration-tests:extensions-tests:test

  14 passing (39.9s)


> Task :mockito-integration-tests:programmatic-tests:test

  8 passing (1m 11s)


> Task :mockito-core:test
  org.mockito.AnnotationsAreCopiedFromMockedTypeTest - mock_should_have_annotations_copied_from_mocked_type_at_class_level
  org.mockito.MockTest - should_have_matching_enum_in_strictness_enum[TEST_LEVEL_DEFAULT]
  org.mockito.MockitoEnvTest - uses_mock_maker_from_env
  org.mockito.MockitoEnvTest - uses_default_mock_maker_from_env
  org.mockito.MockitoEnvTest - uses_default_member_accessor_from_env
  org.mockito.MockitoEnvTest - uses_member_accessor_from_env
  org.mockito.MockitoTest - shouldGiveExplanationOnStaticMockingWithoutInlineMockMaker
  org.mockito.MockitoTest - shouldGiveExplanationOnConstructionMockingWithoutInlineMockMaker
  org.mockito.PrematureGarbageCollectionTest - provoke_premature_garbage_collection
  org.mockito.internal.runners.DefaultInternalRunnerTest - does_not_fail_second_test_when_first_test_fail
  org.mockito.internal.stubbing.defaultanswers.ReturnsMocksTest - should_return_null_for_final_class_if_unsupported
  org.mockitointegration.NoJUnitDependenciesTest - pure_mockito_should_not_depend_JUnit___ByteBuddy
  org.mockitousage.annotation.SpyAnnotationTest - should_report_private_inner_not_supported
  org.mockitousage.bugs.GenericsMockitoAnnotationsTest - should_not_throw_class_cast_exception
  org.mockitousage.bugs.MultithreadedStubbingHalfManualTest - tryToRevealTheProblem
  org.mockitousage.bugs.injection.ParentTestMockInjectionTest$ImplicitTest - noNullPointerException

OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended              

> Task :mockito-core:test                                                                                                                      
  org.mockitousage.jls.JLS_15_12_2_5Test - with_variable_arg_and_matcher_String_cast
  org.mockitousage.jls.JLS_15_12_2_5Test - with_single_arg_and_null_Object_reference
  org.mockitousage.jls.JLS_15_12_2_5Test - with_variable_arg_and_null_Object_array
  org.mockitousage.jls.JLS_15_12_2_5Test - with_variable_arg_and_matcher_String_array_cast
  org.mockitousage.jls.JLS_15_12_2_5Test - with_single_arg_and_matcher_cast
  org.mockitousage.jls.JLS_15_12_2_5Test - with_variable_arg_and_null_Object_arg
  org.mockitousage.jls.JLS_15_12_2_5Test - with_variable_arg
  org.mockitousage.jls.JLS_15_12_2_5Test - with_single_arg
  org.mockitousage.junitrunner.ModellingVerboseMockitoTest - shouldLogUnusedStubbingWarningWhenTestFails
  org.mockitousage.junitrunner.ModellingVerboseMockitoTest - shouldNotLogAnythingWhenNoWarnings
  org.mockitousage.matchers.MatchersMixedWithRawArgumentsTest - shouldAllowMixingRawArgumentsWithMatchers
  org.mockitousage.matchers.VarargsTest - shouldNotVerifyExactlyOneVarArg_any
  org.mockitousage.misuse.DetectingFinalMethodsTest - shouldFailWithUnfinishedVerification
  org.mockitousage.misuse.DetectingFinalMethodsTest - shouldFailWithUnfinishedStubbing
  org.mockitousage.misuse.DetectingMisusedMatchersTest - shouldSayUnfinishedVerificationButNotInvalidUseOfMatchers
  org.mockitousage.misuse.InvalidUsageTest - shouldNotAllowMockingFinalClassesIfDisabled
  org.mockitousage.performance.LoadsOfMocksTest - testSomething
  org.mockitousage.performance.StubOnlyAvoidMemoryConsumptionTest - without_stub_only_mocks_will_store_invocations_leading_to_an_OutOfMemoryError
  org.mockitousage.spies.PartialMockingWithSpiesTest - shouldStackTraceGetFilteredOnUserExceptionsReflectionForJava21AndHigher
  org.mockitousage.spies.PartialMockingWithSpiesTest - shouldStackTraceGetFilteredOnUserExceptionsReflectionForJavaOfVersionLessThan21
  org.mockitousage.spies.SpyingOnRealObjectsTest - shouldSayNiceMessageWhenSpyingOnPrivateClass
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldMentionFinalAndObjectMethodsWhenVerifying
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldMentionFinalAndObjectMethodsWhenMissingMockCall
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayNoMoreInteractions
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldScreamWhenNullPassedInsteadOfAnInterface
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - makeSureStateIsValidatedInTheVeryFirstTestThanksToTheRunner
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldScreamWhenExtraInterfacesEmpty
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooFewInvocationsInAtLeastMode
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooManyInvocations
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayWantedButNotInvoked
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooFewInvocations
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldScreamWhenExtraIsTheSame
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayNeverWantedButInvokedHere
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldShowExampleOfCorrectArgumentCapturing
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldScreamWhenExtraInterfacesIsANullArray
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldPointOutUnfinishedStubbing
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldShowActualAndExpected
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooManyInvocationsInOrder
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayWantedButNotInvokedInOrder
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooFewInvocationsInOrder
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldMentionSpiesWhenVoidMethodIsToldToReturnValue
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayUnstubbedMethodWasInvokedHere
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldMentionFinalAndObjectMethodsWhenMisplacedArgumentMatcher
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldPointOutInteractionsOnMockWhenOrdinaryVerificationFails
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldSayTooFewInvocationsInAtLeastModeInOrder
  org.mockitousage.stacktrace.ModellingDescriptiveMessagesTest - shouldScreamWhenNonInterfacePassed
  org.mockitousage.verification.DescriptiveMessagesWhenVerificationFailsTest - should_print_method_name_and_arguments_of_other_interactions_of_same_method
  org.mockitousage.verification.DescriptiveMessagesWhenVerificationFailsTest - test1
  org.mockitousage.verification.DescriptiveMessagesWhenVerificationFailsTest - test2
  org.mockitousage.verification.VerificationWithAfterAndCaptorTest - shouldReturnListOfArgumentsWithSameSizeAsGivenInTimesVerification
  org.mockitousage.verification.VerificationWithAfterAndCaptorTest - shouldReturnListOfArgumentsWithSameSizeAsGivenInAtLeastVerification       
  org.mockitousage.verification.VerificationWithAfterTest - should_fail_early_when_only_is_used
  org.mockitousage.verification.VerificationWithAfterTest - should_fail_early_when_time_x_is_used
  org.mockitousage.verification.VerificationWithTimeoutTest - should_verify_with_only_and_fail
  org.mockitousage.verification.VerificationWithTimeoutTest - should_verify_with_only_and_fail_early
  org.mockitousage.verification.VerificationWithTimeoutTest - should_verify_with_timeout_and_fail_early

  2191 passing (2m 50s)
  72 pending


Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/8.10.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD SUCCESSFUL in 15m 59s
161 actionable tasks: 128 executed, 33 up-to-date

Publishing build scan...
https://gradle.com/s/c7l3suzvrfmie

PS C:\GitHubRepo\mockito> 
```