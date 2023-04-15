We created `Test CI v2` to apply modularization.  
If the Jacoco plugin is used for each module, the coverage of each module can be checked.

### Plugins: 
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










