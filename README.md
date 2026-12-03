# Food Order System — 100-class analysis subset

Source: https://github.com/zxt0828/Food-order-System. Based on Sky Take Out by Sonder-MX, as attributed in ORIGINAL_README.md. Apache-2.0 license retained.

Exactly 100 ordinary Java class declarations, plus 21 original non-class support types needed for the build or conservatively retained. Total 121 Java files. The scanner exclusions limit analysis to the 100 class-bearing files. No original Java source modified. This is an analysis subset, not a full replacement application.

## Build and scan (Windows PowerShell)

Install JDK 17, Maven 3.9+, SonarScanner CLI and a running compatible SonarQube server. Ensure tools are on PATH. From this directory:

```powershell
java -version
mvn -version
mvn clean install -DskipTests
if ($LASTEXITCODE -ne 0) { throw 'Build failed' }
mvn dependency:copy-dependencies '-DoutputDirectory=target/sonar-dependencies' '-DincludeScope=compile'
if ($LASTEXITCODE -ne 0) { throw 'Dependency copy failed' }
$env:SONAR_HOST_URL = 'http://localhost:9000'
$env:SONAR_TOKEN = 'YOUR_TOKEN'
sonar-scanner
```

Create the project with key `food-order-system-100` in SonarQube and use an analysis token. For SonarQube Cloud set SONAR_HOST_URL to https://sonarcloud.io and supply your actual organization and project key using `-Dsonar.organization=...` and `-Dsonar.projectKey=...`. Do not commit tokens. On Linux use `export` instead of PowerShell environment syntax.

Do not run scanner until build succeeds and all three target/classes directories exist. Verify scanner log reports 100 Java source files in scope; server metrics may differ from declaration counts. The original build has not been proven successful in this environment. See validation report. Runtime requires MySQL, Redis, external configuration and credentials; static analysis does not require launching the application.
