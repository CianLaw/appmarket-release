# AppMarket Release Feed

AppMarket Android 客户端（`com.cianlaw.appmarket`）的 OTA 更新清单。

- `release.json`：应用内检查更新使用，字段包括 `versionCode`、`versionName`、`apk_url`、`sha256`、`size`、`notes`。
- APK 放在 `aka.doubaocdn.com`，下载后由 Android 系统安装器确认安装；侧载应用不能静默覆盖。
- 每次发版后更新 `release.json`，并确保 APK 使用同一签名证书。

客户端入口：设置 → 应用更新 → 检查 AppMarket 更新。
