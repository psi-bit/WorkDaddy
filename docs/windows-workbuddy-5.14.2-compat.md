# Windows 版 WorkBuddy 5.14.2 兼容说明

适用对象：Windows 10/11 + WorkBuddy 国内版 5.14.2（build `5.14.2+git-37286fcc2f0`）+ WorkDaddy 1.15.2 源码。

## 5.14.2 改了什么

官方 `app.asar` 的 `main/index.js`（`applyCliCommandLineSwitches`）新增了 `stripBlockedDebugLaunchArgs()`：
非"开发工具模式"下会从启动参数里剥离 `--remote-debugging-port`、`--remote-debugging-address`、
`remote-allow-origins`、`inspect` 等调试开关。官方只在这两个条件同时成立时才允许 CDP：

1. `isOfficeDevToolsEnabled()` 为真 —— 其实现为
   `NODE_ENV === 'development' || (!isPackagedRuntime() && isPerfProfilingEnabled())`；
2. 提供调试端口：命令行参数未被剥离，或设置 `WORKBUDDY_REMOTE_DEBUGGING_PORT=<port>`。

所以旧版 WorkDaddy 直接传 `--remote-debugging-port=9222` 会失败：参数被剥离，9222 从未监听，
启动器最终报"等待 WorkBuddy 调试端口超时（错误码 3）"。

## 1.15.2 在当前源码里的处理方式（Windows）

- `scripts/workbuddy-target.js` 的 `resolveOfficialWindowsBinary()` / `normalizePersistedTarget()`：
  把官方安装目录里的 `WorkBuddy.exe` 解析到实际版本目录
  `versions\<ver>\WorkBuddy-app.exe`，绕开只做交接的 stub（stub 交接时会把打包态环境变量重新写回，
  导致走"非打包态 + 性能开关"这条支路失效）。
- `scripts/workbuddy-launch-env.js` 的 `workBuddyAuthMode()`：仅当 Windows、官方 profile、
  版本 `>= 5.14.1` 且 CDP 端口有效时，为该子进程注入 `NODE_ENV=development`，打开官方开发工具闸门，
  命令行里的 `--remote-debugging-port` 不再被剥离。
- 同一函数用 `CODEBUDDY_AUTH_FILE_PATH` 把官方凭据文件指向
  `<dataRoot>\auth\workbuddy-desktop-dev.info`。原因：官方在 `NODE_ENV=development` 下会把登录凭据写成
  `workbuddy-desktop-dev.info`；若 WorkDaddy 仍去读写 `workbuddy-desktop.info`，就会出现
  "切换提示成功但实际账号没变"。
- `scripts/lib.js` 的 `setWorkBuddyAuthMode()` / `clientAuthFiles()` / `isInactiveAuthAccount()`：
  daemon 启动时根据实际客户端二进制与端口判定当前是 dev 还是 prod 凭据模式，后续备份、读取、切换、
  导出都跟着官方实际读写的文件走；`daemon.js` 在启动时调用 `setWorkBuddyAuthMode(...)`。
- 以上环境变量只作用于启动的 WorkBuddy 子进程，不污染 WorkDaddy 自身也不污染系统环境。

## 验证记录（2026-12-30，Windows 11，WorkBuddy 5.14.2）

直接加载 1.15.2 的模块执行（Node 22）：

```
resolved binary = E:\WorkBuddy\versions\5.14.2\WorkBuddy-app.exe  version = 5.14.2
NODE_ENV = development
CODEBUDDY_AUTH_FILE_PATH = C:\Users\<user>\.workbuddy\auth\workbuddy-desktop-dev.info
authMode = true
5.13.2 NODE_ENV = undefined   # 旧版本不受影响
```

同机实测到的官方行为，与上述实现一一对应：

- 不在开发模式下启动 5.14.2：进程命令行即使带 `--remote-debugging-port=9222`，9222 也不监听；
  主日志无 `CDP remote debugging enabled`。
- 在同机加入 `NODE_ENV=development` 后：9222 正常监听，主日志出现
  `[WorkBuddy] CDP remote debugging enabled on port 9222`，WorkDaddy 注入成功。
- 开发模式下官方把凭据写入 `workbuddy-desktop-dev.info`（并生成 `.migrated` 标记）；
  只写 `workbuddy-desktop.info` 会出现界面提示切换成功但账号未变的症状。

## 已知边界

- macOS 5.14.1/5.14.2 仍受官方 `prod-remote-debug2.js` 的本地 bootstrap 签名校验影响，
  与 Windows 的这条路径不同，见上游 issue #47 / #48；本文档不覆盖 macOS。
- 若官方后续版本改动 `isOfficeDevToolsEnabled()` 或凭据文件命名规则，请以 `main/index.js`
  的实际实现为准更新 `workBuddyAuthMode()` 与 `workBuddyAuthName()`。
