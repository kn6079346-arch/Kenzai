name: Build KenzAI APK

on:
  workflow_dispatch:
  push:
    branches: [main, master]

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - name: Unzip project
        run: |
          set -e
          unzip -oq KenzAI_v3.zip -d _src
          PUB=$(find _src -name pubspec.yaml | head -1)
          ROOT=$(dirname "$PUB")
          echo "PROJECT_ROOT=$ROOT" >> $GITHUB_ENV
      - name: Build
        working-directory: ${{ env.PROJECT_ROOT }}
        run: |
          flutter pub get
          flutter build apk --release --target-platform android-arm64
      - uses: actions/upload-artifact@v4
        with:
          name: KenzAI-release-apk
          path: ${{ env.PROJECT_ROOT }}/build/app/outputs/flutter-apk/*.apk
