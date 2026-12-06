SILKKIUIKKU-AJASTIN  -  Android app project
=============================================

This folder is a complete Android Studio project. The app (the same timer
you tested) is inside: app/src/main/assets/index.html

There are two easy ways to get the APK file.


OPTION A - Android Studio (on a computer)
-----------------------------------------
1. Install Android Studio (free): https://developer.android.com/studio
2. File > Open ... choose this folder (the one with settings.gradle).
3. Wait until Gradle finishes syncing (first time takes a few minutes).
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Click "locate" in the pop-up. The file is app-debug.apk
   (app/build/outputs/apk/debug/app-debug.apk).


OPTION B - GitHub, no installation (free)
-----------------------------------------
1. Make a free account at github.com and create a new repository.
2. Upload ALL files and folders of this project (including the hidden
   .github folder) to the repository.
3. Open the "Actions" tab > "Build APK" > wait about 3-5 minutes.
4. Open the finished run and download "silkkiuikku-ajastin-apk" (a zip
   with app-debug.apk inside).


INSTALL ON THE TABLET / PHONE
-----------------------------
1. Copy app-debug.apk to the device (USB cable, Google Drive, email...).
2. Open it on the device. Android asks to allow "Install unknown apps"
   for the app you used to open the file. Allow it, then press Install.
3. Open "Silkkiuikku-ajastin" from the app list.


CHANGE THE APP
--------------
Edit app/src/main/assets/index.html and build again.
Pictures are inside that file. Activities can be changed in the app itself
(the gear button).
