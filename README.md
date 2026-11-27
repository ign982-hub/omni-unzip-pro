{
"name": "Build Android APK",
"on": {
"push": {
"branches": ["main"]
},
"workflow_dispatch": {}
},
"jobs": {
"build": {
"runs-on": "ubuntu-latest",
"steps": [
{
"name": "Checkout",
"uses": "actions/checkout@v4"
},
{
"name": "Setup Node",
"uses": "actions/setup-node@v4",
"with": {
"node-version": "20"
}
},
{
"name": "Setup Java",
"uses": "actions/setup-java@v4",
"with": {
"distribution": "temurin",
"java-version": "17"
}
},
{
"name": "Prepare Web",
"run": "python3 -c "import os,sys; os.makedirs('www',exist_ok=True); fs=[f for f in os.listdir('.') if os.path.isfile(f) and f not in ('README.md',) and not f.startswith('.')]; t=next((f for f in fs if f.lower().endswith(('.html','.htm'))), None) or next((f for f in fs if '<html' in open(f,errors='ignore').read().lower()), None); print('Found HTML:',t); sys.exit(1) if not t else None; c=open(t,encoding='utf-8',errors='ignore').read(); l=c.lower(); i=l.find('<'+chr(33)+'doctype'); i=i if i>=0 else l.find('<html'); j=l.rfind('</html>'); open('www/index.html','w',encoding='utf-8').write(c[i:j+7] if i>=0 and j>i else c)""
},
{
"name": "Setup Capacitor",
"run": "npm init -y && npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6 && rm -f capacitor.config.* && npx cap init 'OmniUnzip Pro AI' com.omniunzip.pro.ai --web-dir www && npx cap add android && npx cap sync android"
},
{
"name": "Build APK",
"run": "cd android && chmod +x gradlew && ./gradlew assembleDebug"
},
{
"name": "Upload APK",
"uses": "actions/upload-artifact@v4",
"with": {
"name": "OmniUnzipProAI-APK",
"path": "android/app/build/outputs/apk/debug/app-debug.apk"
}
}
]
}
}
}
