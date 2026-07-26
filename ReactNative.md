# คำการติดตั้งและตรวจสอบ React Native
## สร้าง React Native App
```bash
npx @react-native-community/cli@latest init TanoviqPOS --version latest --directory mobile
```
**ถ้ามีคำถามแบบด้านล่างให้พิมพ์ y แล้วกด Enter**
```bash
Need to install the following packages...
Ok to proceed?
```

## ตรวจสอบโครงสร้าง
**หมายเหตุ**
- จะต้องอยู่ใน Folder Root

```bash
find apps/mobile -maxdepth 1 -mindepth 1 -printf "%f\n"
```

## ตรวจสอบ Version React Native
**หมายเหตุ**
- จะต้องอยู่ใน Folder Root

```bash
node -p "require('./apps/mobile/package.json').dependencies['react-native']"
```

## ตรวจ Gradle Wrapper
**หมายเหตุ**
- จะต้องอยู่ใน Folder Root

```bash
cat apps/mobile/android/gradle/wrapper/gradle-wrapper.properties
```

## ตรวจ Version Android Gradle Plugin
```bash
grep -R "com.android.tools.build:gradle\|com.android.application" \
  apps/mobile/android/build.gradle \
  apps/mobile/android/settings.gradle \
  apps/mobile/android/gradle/libs.versions.toml 2>/dev/null
```

## Download Gradle
**ไปยัง Root Folder ของ Android**
```bash
cd apps/mobile/android
```

**Download Gradle**
```bash
./gradlew.bat --version
```

**Download Android Gradle Plugin และ React Native Gradle Plugin**
```bash
./gradlew.bat tasks --no-daemon
```
