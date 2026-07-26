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

# วิธีเปลี่ยนจาก npm มา pnpm ถ้าไม่ใช่ pnpm ก็ไม่ต้องทำ
## ลบ Dependencies ของ npm ทั้งหมด
```bash
rm -rf apps/mobile/node_modules
rm -f apps/mobile/package-lock.json
```

## สร้าง pnpm-workspace.yaml
```bash
cat > pnpm-workspace.yaml <<'EOF'
packages:
  - "apps/*"
  - "packages/*"
EOF
```

## สร้าง package.json ที่ Root
```bash
cat > package.json <<'EOF'
{
  "name": "tanoviq-pos-cafe",
  "version": "0.1.0",
  "private": true,
  "packageManager": "pnpm@10.34.5",
  "scripts": {
    "mobile:start": "pnpm --dir apps/mobile start",
    "mobile:android": "pnpm --dir apps/mobile android",
    "mobile:test": "pnpm --dir apps/mobile test",
    "mobile:lint": "pnpm --dir apps/mobile lint"
  }
}
EOF
```

## ติดตั้ง Dependencies ด้วย pnpm ที่ Root
```bash
pnpm i
```

## ตรวจสอบ React Native หลังเปลี่ยนเป็น pnpm
```bash
pnpm --dir apps/mobile exec react-native --version
```

## ตรวจสอบความถูกต้องของ React Native Dependency
```bash
node -p "require('./apps/mobile/package.json').dependencies['react-native']"
```

## ทดสอบ TypeScript และ EsLint ของ Project
```bash
pnpm mobile:lint
```
