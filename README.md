# 个人电子密码本 1.0 · Android 打包源码（Capacitor）

单机版密码管理器，基于账密管家 1.08 改。App 本体是 `www/index.html`，不联网，数据只存在手机本地。

- 包名：`com.feiyue.mimaben`，应用名：个人电子密码本，版本 1.0（versionCode 1）
- 作者：飞越开发制作
- 首次使用：打开后设置主密码（≥8 位、两种以上字符类型），没有默认密码；可同时开启指纹解锁、填密码提示词
- 功能：账号 / 私密信息 / 记事本、密码生成器、TOTP、剪贴板 30 秒清、登录锁定、闲置锁、备份 JSON / CSV / 加密 + 网盘分享导入、智能识别导入、安全检查、深色主题
- 打包：`npm run build:apk`（debug 包；release 签名等用户定）

## 安装（debug 包）

直接安装打好的 debug APK 即可。手机会提示“允许安装未知来源应用”，按提示允许这一次安装就行。

## 目录

- `www/index.html` —— App 本体（单文件）
- `capacitor.config.ts` —— App 配置（包名 com.feiyue.mimaben，应用名“个人电子密码本”）
- `android/` —— Capacitor Android 工程
- `smart-import.test.js` —— 智能识别解析器单元测试（`node smart-import.test.js`）
