name: Build Debug APK

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: "temurin"
          cache: "gradle"

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3
        with:
          api-level: 34
          build-tools: "34.0.0"

      - name: Prepare project directory
        shell: bash
        run: |
          set -euo pipefail
          rm -rf src_project
          mkdir -p src_project

          ZIP_PATH=""
          if [ -f "PersonalAIAssistant-Android-v2 (1).zip" ]; then
            ZIP_PATH="PersonalAIAssistant-Android-v2 (1).zip"
          elif [ -f "PersonalAIAssistant-Android-v2.zip" ]; then
            ZIP_PATH="PersonalAIAssistant-Android-v2.zip"
          fi

          if [ -n "$ZIP_PATH" ]; then
            unzip -q "$ZIP_PATH" -d src_project
          elif [ -d "app" ] && [ -f "gradlew" ]; then
            cp -R . src_project/
          else
            echo "ERROR: ZIP archive or Android project files not found."
            exit 1
          fi

          PROJECT_DIR="$(find src_project -maxdepth 3 -name "gradlew" -printf '%h\n' | head -n 1 || true)"
          if [ -z "$PROJECT_DIR" ]; then
            echo "ERROR: gradlew not found inside extracted project."
            exit 1
          fi

          echo "PROJECT_DIR=$PROJECT_DIR" >> "$GITHUB_ENV"

      - name: Build Debug APK
        shell: bash
        run: |
          set -euo pipefail
          cd "$PROJECT_DIR"
          chmod +x ./gradlew
          ./gradlew assembleDebug --stacktrace

      - name: Upload Debug APK artifact
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: PersonalAIAssistant-debug-apk
          path: "${{ env.PROJECT_DIR }}/app/build/outputs/apk/debug/*.apk"
          if-no-files-found: ignore
          
