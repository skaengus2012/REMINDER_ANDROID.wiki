We created `Test CI v3` to apply modularization.  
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
- sample: app:JacocoTestReport, app:jacocoDebugUnitTestReport, app:jacocoReleaseUnitTestReport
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

By using the top-level `jacocoTestReport` command, it is possible to make reports of all modules.  
All report can show on **codecov site**. 👉 [Go to codecove](https://app.codecov.io/gh/skaengus2012/REMINDER_ANDROID) 
  
  
<img width="838" alt="스크린샷 2023-05-05 오전 1 24 25" src="https://user-images.githubusercontent.com/8651334/236265418-58385d4a-a360-4bc9-bd8c-2a5007c951a0.png">
/skaengus2012/REMINDER_ANDROID)
