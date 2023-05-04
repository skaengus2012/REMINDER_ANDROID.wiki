We created `Test CI v2` to apply modularization.  
If the Jacoco plugin is used for each module, the coverage of each module can be checked.

## Plugins
By adding the plugin, it is possible to generate Jacoco reports.  
Let's check the following plugin:
```
- jvm Library: nlab.jvm.application.jacoco
- android application: nlab.android.application.jacoco
- android Library: nlab.android.library.jacoco
```

After applying the plugin to the module, it is possible to check a task that extracts a report for multiple mutations.  
The format for mutations is structured as follows:
```
- [module]:jacoco[Variant]UnitTestReport
- sample: app:jacocoDebugUnitTestReport, app:jacocoReleaseUnitTestReport
```
```css
REMINADER_ANDROID
 └─ app
     └─ build
         └─ reports
             └─ jacoco
                 └─ jacocoDebugUnitTestReport
                     └─ html
                         └─ index.html          // html report
                     └─ jacocoTestReport.xml    // xml report
                 └─ jacocoReleaseUnitTestReport
                     └─ html
                         └─ index.html         // html report
                     └─ jacocoTestReport.xml   // xml report
```

By using the top-level `jacocoTestReport` command, it is possible to merge the test reports of all modules.  
Let's execute `jacocoTestReport` and check the file structure below.
```css
REMINADER_ANDROID
 └─ build
     └─ reports
         └─ jacoco
             └─ jacocoTestReport
                 └─ html
                     └─ index.html           // html report
                 └─ jacocoTestReport.xml     // xml report
```

## Limitations

### Issue with AGP support for Jacoco aggregation
`jacoco-report-aggregation` is not yet officially supported in AGP.  
(Here is the [link](https://docs.gradle.org/current/userguide/jacoco_report_aggregation_plugin.html) for the reference)
```
The JaCoCo Report Aggregation plugin does not currently work with the com.android.application plugin.
```

So we created a [custom plugin](https://github.com/skaengus2012/REMINDER_ANDROID/blob/v0.0.1/build-logic/convention/src/main/kotlin/CoverageAggregationPlugin.kt) to aggregate coverage reports until AGP officially supports jacoco aggregation.  
Let's try using this plugin until AGP supports jacoco aggregation.


### Kotlin version issue: 
When applying Kotlin 1.8.20, an error occurs in the Android library dependency configuration.  
This issue should be further investigated when applying Kotlin 1.8.20 in [nowInAndroid](https://github.com/android/nowinandroid)  
Please provide the error message for reference:    
`The consumer was configured to find a component for use during runtime, preferably optimized for android, as well as attribute 'com.android.build.api.attributes.buildtypeattr' with value 'debug', attribute 'com.android.build.api.attributes.agpversionattr' with value '8.0.0', attribute 'org.jetbrains.kotlin.platform.type' with value 'androidjvm'. however we cannot choose between the following variants of project`

### Variant sources duplication issue: 
If there are multiple variants in Android with the same name of source code, only one code can be included in the coverage report.  
For example, if there are classes with the same name `A` in `debug and release builds`, only one of the two variants will be included in the report.  
To include all the code, it is necessary to use different names for multiple variants and to make the client depend on an interface.  

Please find the details of `HelloAndroidLibrary.kt` below:
- [DebugHelloAndroidLibrary](https://github.com/skaengus2012/REMINDER_ANDROID/blob/v0.0.1/mylibrary/src/debug/kotlin/com/example/mylibrary/DebugHelloAndroidLibrary.kt)
- [ReleaseHelloAndroidLibrary](https://github.com/skaengus2012/REMINDER_ANDROID/blob/v0.0.1/mylibrary/src/release/kotlin/com/example/mylibrary/ReleaseHelloAndroidLibrary.kt)
```css
mylibrary
 └─ src
     └─ debug
         └─ kotlin
             └─ com.example.mylibrary
                 └─ html
                     └─ DebugHelloAndroidLibrary.kt
     └─ release
         └─ kotlin
             └─ com.example.mylibrary
                 └─ html
                     └─ ReleaseHelloAndroidLibrary.kt         
```









