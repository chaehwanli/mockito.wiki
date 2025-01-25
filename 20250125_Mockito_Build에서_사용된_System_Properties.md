## System.getProperty()

mockito-core\src\main\java\org\mockito\internal\creation\bytebuddy\InlineBytecodeGenerator.java:
``` java
  189      private static void preload() {
  190:         String preloads = System.getProperty(PRELOAD);
  191          if (preloads == null) {
```

mockito-core\src\main\java\org\mockito\internal\creation\bytebuddy\InlineDelegateByteBuddyMockMaker.java:
``` java
  122          // this issue ahead of time instead.
  123:         if (System.getProperty("os.name") == null) {
  124              throw new IllegalStateException(
```

mockito-core\src\main\java\org\mockito\internal\creation\bytebuddy\PlatformUtils.java:
``` java
  17      static boolean isAndroidPlatform() {
  18:         return System.getProperty("java.specification.vendor", "")
  19                  .toLowerCase()

  23      static boolean isProbablyTermuxEnvironment() {
  24:         boolean isLinux = System.getProperty("os.name", "").equalsIgnoreCase("linux");
  25          boolean isInTermuxData =
  26:                 System.getProperty("java.home", "").toLowerCase().contains("/com.termux/");
  27          return isLinux && isInTermuxData;
```

mockito-core\src\main\java\org\mockito\internal\creation\bytebuddy\SubclassInjectionLoader.java:
``` java
  31          if (!Boolean.parseBoolean(
  32:                         System.getProperty(
  33                                  "org.mockito.internal.noUnsafeInjection",
```

mockito-core\src\main\java\org\mockito\internal\util\Platform.java:
``` java
  12  
  13:     public static final String JAVA_VERSION = System.getProperty("java.specification.version");
  14:     public static final String JVM_VERSION = System.getProperty("java.runtime.version");
  15:     public static final String JVM_VENDOR = System.getProperty("java.vm.vendor");
  16:     public static final String JVM_VENDOR_VERSION = System.getProperty("java.vm.version");
  17:     public static final String JVM_NAME = System.getProperty("java.vm.name");
  18:     public static final String JVM_INFO = System.getProperty("java.vm.info");
  19:     public static final String OS_NAME = System.getProperty("os.name");
  20:     public static final String OS_VERSION = System.getProperty("os.version");
  21  

  24      public static boolean isAndroid() {
  25:         return System.getProperty("java.vendor", "").toLowerCase(Locale.US).contains("android");
  26      }
```

mockito-core\src\test\java\org\mockito\internal\util\PlatformTest.java:
``` java
  34  
  35:         assertThat(Platform.JVM_VERSION).isEqualTo(System.getProperty("java.runtime.version"));
  36:         assertThat(Platform.JVM_INFO).isEqualTo(System.getProperty("java.vm.info"));
  37:         assertThat(Platform.JVM_NAME).isEqualTo(System.getProperty("java.vm.name"));
  38:         assertThat(Platform.JVM_VENDOR).isEqualTo(System.getProperty("java.vm.vendor"));
  39:         assertThat(Platform.JVM_VENDOR_VERSION).isEqualTo(System.getProperty("java.vm.version"));
  40      }
```

mockito-extensions\mockito-android\src\main\java\org\mockito\android\internal\creation\AndroidTempFileLocator.java:
``` java
  18          try {
  19:             String user = System.getProperty("org.mockito.android.target");
  20              if (user != null) {
```

mockito-integration-tests\osgi-tests\src\test\java\org\mockito\osgitest\OsgiTest.java:
``` java
  40      private static final List<Path> TEST_RUNTIME_BUNDLES =
  41:             splitPaths(System.getProperty("testRuntimeBundles"));
  42      private static final String TEST_BUNDLE_SYMBOLIC_NAME = "testBundle";
```

## System.getenv()

mockito-core\src\test\java\org\mockito\MockitoEnvTest.java:
``` java
  21      public void uses_default_mock_maker_from_env() {
  22:         final String mockMaker = System.getenv("MOCK_MAKER");
  23          Assume.assumeThat(mockMaker, not(nullValue()));

  31      public void uses_mock_maker_from_env() {
  32:         final String mockMaker = System.getenv("MOCK_MAKER");
  33          Assume.assumeThat(mockMaker, not(nullValue()));

  41      public void uses_default_member_accessor_from_env() {
  42:         final String memberAccessor = System.getenv("MEMBER_ACCESSOR");
  43          Assume.assumeThat(memberAccessor, not(nullValue()));

  51      public void uses_member_accessor_from_env() {
  52:         final String memberAccessor = System.getenv("MEMBER_ACCESSOR");
  53          Assume.assumeThat(memberAccessor, not(nullValue()));
```