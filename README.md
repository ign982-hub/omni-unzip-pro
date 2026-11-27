name: Build Android APK

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Prepare Web Files
        run: mkdir -p www && SRC=$(grep -d skip -il "<!DOCTYPE html>" * | head -n 1) && test -n "$SRC" && cp "$SRC" www/index.html && ls -lh www/index.html
      - name: Setup Capacitor Android
        run: npm init -y && npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6 && rm -f capacitor.config.* && npx cap init "OmniUnzip Pro AI" com.omniunzip.pro.ai --web-dir www && npx cap add android && npx cap sync android
      - name: Build Debug APK
        run: cd android && chmod +x gradlew && ./gradlew assembleDebug
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: OmniUnzipProAI-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk

