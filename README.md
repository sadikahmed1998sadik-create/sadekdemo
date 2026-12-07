name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Unzip project
        run: |
          shopt -s nullglob
          files=(*.zip)
          if [ ${#files[@]} -ne 1 ]; then echo "Keep exactly one ZIP file in the repository"; exit 1; fi
          unzip -o "${files[0]}" -d proj
      - name: Build
        run: gradle -p proj assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: app-apk
          path: proj/app/build/outputs/apk/debug/app-debug.apk
          
