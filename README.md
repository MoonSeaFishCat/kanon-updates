# kanon-updates

星野花音（Hoshino Kanon）的自动更新分发仓喵。

- 本仓**只放更新包与更新清单**，源码在私有仓 `MoonSeaFishCat/kanon`
- `latest.json` 是 Tauri updater 的更新清单，发布新版本时更新它
- 更新包（`.nsis.zip` + `.sig`）放在 `packages/` 下，URL 用 raw 直链

## 发布流程（在源码仓操作）

```powershell
# 1.  bump 版本号后构建（需要签名私钥环境变量）
$env:TAURI_SIGNING_PRIVATE_KEY = "$env:USERPROFILE\.tauri\kanon.key"
$env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = ""
pnpm tauri build

# 2. 产物在 src-tauri/target/release/bundle/nsis/：
#    Hoshino Kanon_x.x.x_x64-setup.nsis.zip 和它的 .sig
# 3. 上传到本仓 packages/，并更新 latest.json 的 version/url/signature/pub_date
```
