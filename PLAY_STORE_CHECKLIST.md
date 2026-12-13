# Publishing CGL Path on Google Play

## 1. Before you build
- Change `applicationId` in app/build.gradle to your own unique ID (for example com.yourname.cglpath). It cannot change after upload.
- Replace the 24 sample questions with a real question bank. Google can reject apps with very little content.

## 2. Create your upload key (once)
    keytool -genkey -v -keystore cglpath-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
Copy keystore.properties.example to keystore.properties and fill it in. Back up the .jks file and passwords. Never share or commit them.

## 3. Build the bundle
Android Studio: Build > Generate Signed App Bundle / APK > Android App Bundle > release.
Or run: ./gradlew bundleRelease
Upload app/build/outputs/bundle/release/app-release.aab. Play requires an .aab, not an .apk.

## 4. Play Console
- One-time developer registration fee (US$25 at the time of writing).
- Create app > fill the store listing: short description, full description, 512x512 icon (store-icon-512.png), 1024x500 feature graphic, at least 2 phone screenshots.
- Privacy policy URL is required. Host a page that says what the app stores (progress on the device only) and that fonts load from Google Fonts.
- Data safety form: the app sends no personal data to your servers. Declare the Google Fonts request honestly.
- Content rating questionnaire, target audience, and ads declaration (no ads).
- New personal accounts may have to run a closed test with a minimum number of testers for 14 days before production. Check Play Console for the current rule.
- Each new upload needs a higher versionCode.
