name: b
on: [push, workflow_dispatch]
jobs:
  a:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: '8.5'
      - run: |
          SDK=$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager
          yes | $SDK --licenses >/dev/null 2>&1 || true
          $SDK "platforms;android-34" "build-tools;34.0.0" >/dev/null 2>&1 || true
          [ -f photoapp.zip ] && unzip -q photoapp.zip || true
      - run: cd photoapp && gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: '**/*.apk'
