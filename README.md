name: Build Android APK
​on:
push:
branches:
- main
workflow_dispatch:
​jobs:
build:
runs-on: ubuntu-latest
steps:
- name: Checkout repository
uses: actions/checkout@v4
​- name: Setup Node.js
uses: actions/setup-node@v4
with:
node-version: "20"
​- name: Setup Java 17
uses: actions/setup-java@v4
with:
distribution: temurin
java-version: "17"
​- name: Prepare web directory
run: |
mkdir -p www
SRC=""
if [ -f "index.html" ]; then
SRC="index.html"
elif [ -f "omni-unzip-pro.html" ]; then
SRC="omni-unzip-pro.html"
else
SRC=$(ls *.html 2>/dev/null | head -n 1 || true)
fi
if [ -z "SRC" ]; then
SRC=(grep -d skip -il "<html" * 2>/dev/null | head -n 1 || true)
fi
echo "Found HTML file: $SRC"
test -n "$SRC"
cp "$SRC" www/index.html
ls -lh www/index.html
​- name: Setup Capacitor Android
run: |
if [ ! -f "package.json" ]; then
npm init -y
fi
npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
rm -f capacitor.config.json capacitor.config.ts capacitor.config.js
npx cap init "OmniUnzip Pro AI" com.omniunzip.pro.ai --web-dir www
npx cap add android
npx cap sync android
​- name: Build Debug APK
run: |
cd android
chmod +x gradlew
./gradlew assembleDebug
​- name: Upload APK
uses: actions/upload-artifact@v4
with:
name: OmniUnzipProAI-APK
path: android/app/build/outputs/apk/debug/app-debug.apk
