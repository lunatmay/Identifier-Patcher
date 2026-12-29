## Identifier-Patcher v1.0.0

基于 [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator) 与 [StevenWin818/Identifier-Patcher](https://github.com/StevenWin818/Identifier-Patcher) 独立维护的硬件密钥认证标识符重写模块。

### 与上游 TEESimulator 的主要区别
* **纯硬件认证参数重写**：移除了第三方 Keybox 依赖及软件证书模拟/PKI 签发逻辑，仅在 Binder 层拦截 `IKeystoreSecurityLevel.generateKey` 并重写 `ATTESTATION_ID_*` 参数，由设备物理 TEE 直接签发证书。
* **独立配置目录**：配置路径更改为 `/data/adb/identifier_patcher/`（包含 `target.txt` 与 `attestation_ids.txt`）。
* **支持全局匹配 (`*`)**：在 `target.txt` 中写入 `*` 可覆盖 GMS 隔离进程（DroidGuard）等特殊调用方，解决跨区硬件刷机（如国行硬件刷 EEA/国际版并假回锁）触发的 Keystore `-66 (CANNOT_ATTEST_IDS)` 问题。

### 本次更新
* 将 `module.prop` 中的 `updateJson` 与 `module/update.json` 指向 `lunatmay/Identifier-Patcher`，避免 Root 管理器误拉取上游 `TEESimulator` 更新覆盖本模块。
* 将构建产物的版本与包名统一更新为 `Identifier-Patcher-v1.0.0-*`，并更新 `customize.sh` 安装提示与 `changelog.md`。
* 修正 `README.md` 中的配置路径（`/data/adb/identifier_patcher/`）及无效链接。
