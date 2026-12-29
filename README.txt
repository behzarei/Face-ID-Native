FACE ID NATIVE  (real Android app - no web page, no Chrome)
Uses OpenCV with the same two models as FaceID.py:
  face_detection_yunet_2023mar.onnx   (detector)
  face_recognition_sface_2021dec.onnx (recognizer)
Same settings, same guided "save new face" steps, same matching rules.

BUILD (same way as before, new repository):
1. On GitHub create a NEW repository (example name: Face-ID-Native).
2. Upload everything from this folder (keep the folders).
   The hidden .github folder usually does not upload, so add it by hand:
   Actions tab > "set up a workflow yourself" > name it build.yml > paste the YAML below > Commit.
3. Wait for the green check, open the run, download Artifact "FaceIDNative-apk", unzip -> app-debug.apk
4. Install it. It installs next to the old web app (different app id).

build.yml:
name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: 8.7 }
      - run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: FaceIDNative-apk
          path: app/build/outputs/apk/debug/app-debug.apk

FIRST RUN:
- The app downloads the two model files once (like the Python version), about 10 MB.
- No internet on the board? Copy the two .onnx files from the Python "models" folder:
    adb push face_detection_yunet_2023mar.onnx    /sdcard/Android/data/com.faceid.nativeapp/files/models/
    adb push face_recognition_sface_2021dec.onnx  /sdcard/Android/data/com.faceid.nativeapp/files/models/
  (or tell me and I will bundle them inside the APK)
- If the picture is sideways or upside down, press "Rotate picture".
- "Show scores" shows the similarity numbers and frames per second (like key D in Python).
