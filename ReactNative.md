# คำสั่ง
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
```bash
node -p "require('./apps/mobile/package.json').dependencies['react-native']"
```
