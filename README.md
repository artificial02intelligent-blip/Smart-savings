Smart Savings
Smart Savings is an Android application for recording and tracking savings only. It is not an expense tracker.
Features
Add savings in Indian Rupees (₹), with Indian digit grouping.
View total savings on the dashboard.
Create multiple savings goals with target amounts and deadlines.
Track each goal with a progress bar.
View savings history grouped by month.
Edit or delete a savings record.
Use a daily savings challenge and track a streak.
View monthly summaries, month-to-month comparisons, and a six-month chart.
Choose light, dark, or system theme.
Technology
Kotlin
Jetpack Compose and Material 3
Room database for local storage
Gradle build system
Android requirements
Android 8.0 (API 26) or newer
Compile SDK: 34
Target SDK: 34
Java/JDK: 17 for building
Build the APK with GitHub Actions (using an Android phone)
The repository includes a GitHub Actions workflow at .github/workflows/build-apk.yml.
Extract the SmartSavings ZIP archive on your phone.
Create a GitHub repository, for example smart-savings.
Upload the contents of the extracted SmartSavings folder to the repository root. Keep hidden folders such as .github and all folder paths unchanged.
Commit the uploaded files to the main branch (or master).
Open the repository on GitHub and select the Actions tab.
Select Build APK.
If prompted, enable GitHub Actions for the repository.
The workflow can run automatically after a push, or choose Build APK and tap Run workflow.
Wait for the run to finish successfully.
Open the completed workflow run. Under Artifacts, download SmartSavings-debug-apk.
Extract the downloaded artifact ZIP. It contains app-debug.apk.
Tap app-debug.apk on your phone to install it. Android may ask you to allow installation from that browser or file manager; only allow this for the APK you built from your own project.
Build with Android Studio (computer)
Extract the archive.
Open the SmartSavings folder in Android Studio.
Allow Gradle to sync and download dependencies.
Select Build > Build Bundle(s) / APK(s) > Build APK(s).
The debug APK is normally created at:
app/build/outputs/apk/debug/app-debug.apk
Command-line build (computer)
The project workflow uses Gradle 8.9 and JDK 17. With a compatible Android SDK installed, run:
gradle assembleDebug
Data and privacy
Savings records are stored locally using the Room database. The app manifest enables Android backup (allowBackup="true"). The project does not declare network permissions in its Android manifest.
Notes
The included GitHub Actions workflow builds a debug APK for testing and personal installation. It is not a signed release build for publishing on Google Play.
The project has not been certified or security-audited. Test the app and verify its behavior before relying on it for important financial records.
