# Masterton Garden Planner — v1.0 (draft)

A mobile-first annual garden task planner for Masterton, Wairarapa. No accounts, ads or server database. This is source code, not a signed APK or published website.

## Choose an installation method

### A. Recommended: install the web app on Android (no Android Studio)
1. Unzip this archive on a computer. In GitHub, create a new public repository, e.g. `masterton-garden`. Do not upload private journal/backup files.
2. In the repository, use Add file > Upload files. Upload the CONTENTS of the `web` folder (not the folder itself); commit to `main`. `index.html` must be in the repository root. All seven web files must be present, including the service worker and both icons.
3. Go to Settings > Pages. Under Build and deployment choose Deploy from a branch; choose `main` and `/ (root)` then Save. Once the deployment is successful, the Pages screen displays the actual site address. Typically `https://YOUR-USERNAME.github.io/masterton-garden/`.
4. Open that address in Chrome on your Android phone, allow the first load to complete, then use the three-dot menu > Install app / Add to home screen > Install. If the in-app Install button appears in Data, you can use that too. Launch from the new icon.
5. Open Data and check offline status. Turn on airplane mode and reopen the app to verify that the calendar works offline. Turn airplane mode off afterwards. If the icon is a shortcut rather than an installed app, ensure HTTPS and a complete deployment, then try the Chrome menu again.

GitHub Pages is public: only upload the app source and non-private starter dataset. Your journal and checked tasks are held in local browser storage; never commit a personal export. The app does not send records to GitHub. Clearing site data, removing the app or changing browser/device can lose records; export a JSON backup first.

### B. Native Android APK (optional, computer required)
The `android` folder contains the native Java WebView project, bundling the same calendar and UI. It requests no Internet permission and does not need a hosted website. This project has not been compiled or device-tested in the authoring environment.
1. Download Android Studio from https://developer.android.com/studio. Install Android SDK Platform 36 and SDK Build Tools using SDK Manager. Use a JDK 17+ compatible with AGP 8.13 (Android Studio's embedded JDK is suitable if compatible).
2. Open the extracted `android` folder as a project. The project specifies Android Gradle Plugin 8.13.0 and Gradle 8.13. The Gradle wrapper scripts/JAR are not included. If Android Studio cannot initialise Gradle, download Gradle 8.13 from https://gradle.org/releases/, unzip it, and run its `bin/gradle` (Windows: `bin\gradle.bat`) from the `android` folder with `wrapper --gradle-version 8.13`. Then reopen the project and sync Gradle. Initial sync needs Internet. Resolve any SDK/license prompts.
3. On your Samsung phone, Settings > About phone > Software information > tap Build number 7 times. Enable USB debugging in Developer options, connect the USB cable, and approve the debugging prompt for your own computer. Select your phone in Android Studio and click Run. Android Studio builds and installs a debug app. Disable USB debugging after testing if no longer required.
4. To make an APK file instead, Android Studio Build menu > Generate App Bundles or APKs > Generate APKs (wording varies); or run `./gradlew assembleDebug` (Windows `gradlew.bat assembleDebug`). Find `app/build/outputs/apk/debug/app-debug.apk`. Transfer it to your phone; tap it in My Files and temporarily allow installation from that trusted source if prompted. Disable that permission afterwards. Do not distribute debug builds publicly.
5. Test monthly checkboxes, restart persistence, editor, journal, CSV import/export, JSON restore and airplane-mode access on your phone before relying on it. The web and native app use separate storage; transfer data using JSON backup/restore.

### C. Google Play publication (not needed for personal use)
Register a Play Console developer account, set a unique applicationId, and update versionCode for each release. In Android Studio choose Build > Generate Signed Bundle / APK > Android App Bundle; make and securely back up your upload key. Upload the signed AAB to Play Console. Complete the store listing (description, screenshots, icon), data safety and applicable privacy/content declarations, target audience and testing requirements. Check current policies before submitting. New personal accounts created after 13 November 2023 must generally have at least 12 testers opted into a closed test continuously for 14 days before applying for production access. The source targets API 36. No approval is guaranteed.

## Calendar provenance and original spreadsheet import
The actual Excel workbooks were not recovered. Prior conversation references identify `Masterton_Orchard_Calendar_With_Spraying.xlsx` (1 September 2026), `Vegetable_Planting_Guide_With_Corn.xlsx`, and `masterton_veg_planner_v2.xlsx` (29 April 2026). The starter calendar distinguishes Recovered (17 schedule rows from the earlier vegetable plan) from Supplementary (45 provisional rows). The precise sow/plant classification for tomatoes, cucumber and onions is a design assumption based on the dates in the previous summary; verify against the actual workbook. Peachcot, Grape ‘Candice’ and Marionberries are included; watermelon, blueberries and kiwifruit are not. The complete original orchard crop list, exact fertiliser and spray dates were unavailable. No specific chemical spray product/rate is prescribed. Approximate fruit harvest windows need cultivar-specific verification.

To import the original spreadsheet:
- Open it in Excel or Google Sheets and create a new sheet with columns `crop,group,kind,months,task` (sample included as `web/calendar-template.csv`). One row per crop/action with the relevant month numbers separated by semicolons, e.g. `9;10;11`. For a month-by-month matrix, combine months with the same task into one row; create separate rows for different tasks. `group` must be Vegetables or Fruit. `kind` must be Sow, Plant, Fertilise, Pests, Harvest or Care. `task` is the full instruction. Save as UTF-8 CSV.
- In the app select Data > Export full backup, then Import CSV. First confirm the import. In the second prompt OK replaces all calendar tasks and clears completion ticks (journal retained); Cancel appends instead. For exact replacement use OK. All imported rows are labelled Imported. A JSON backup preserves source labels and personal records, unlike CSV.
- The app also allows individual jobs to be added, edited, or deleted. Edits are marked Custom. Completion ticks are unique to year and month; jobs recur annually. Use the journal for actual harvest weights and planting dates. Back up regularly.

## Source code
`web/index.html` — app interface, logic, local data and import/export.
`web/calendar-data.js` — starter recurring calendar.
`web/manifest.webmanifest` — name, icons and installation configuration.
`web/sw.js` — offline cache. Increase cache version when changing hosted assets; installed users retain their saved calendar until they import or edit it.
`android/app/src/main/java/nz/masterton/garden/MainActivity.java` — native WebView shell, scoped local asset access, system file picker and save-file support.
`android/app/src/main/assets/` — copy of web UI/data. If editing web code/data, copy changed assets here before rebuilding.

References (supplementary guidance and installation):
- https://tuigarden.co.nz/planting-calendar/?monthId=10&region=Wairarapa+
- https://tuigarden.co.nz/planting-calendar/?monthId=6&region=Wairarapa+
- https://tuigarden.co.nz/planting-calendar/?monthId=12&region=Wairarapa+
- https://tuigarden.co.nz/inspiration-hub/ideas-and-inspiration/seasonal-guide-to-fruit-tree-maintenance/
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://support.google.com/chrome/answer/9658361
- https://developer.android.com/studio/run/device
- https://developer.android.com/build/building-cmdline
- https://developer.android.com/google/play/requirements/target-sdk
- https://support.google.com/googleplay/android-developer/answer/14151465

Important: calendar timings are approximate, not actual local frost forecasts. Check plant development, soil and weather. Confirm pests before treatment. Use only products labelled for the crop/pest in NZ, obey rates, protective equipment and withholding periods, and protect pollinators. No automatic notifications, cloud sync, live weather or .xlsx import in v1.
