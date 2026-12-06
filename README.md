# StikLaunch

**极简版（v0.2.0）**：根视图只剩两样——「启动 TestFlight」大按钮和「配对手机」。
其余功能（JIT、脚本、进程、位置模拟、日志等）不再出现在界面里。

界面保留一个 ServerRoot 输入框，值存在 UserDefaults，因为按钮必须知道中转地址。


给 [StikDebug](https://github.com/StikDebug/StikDebug) 加一个**带参数启动**（launch arguments / argv）入口。

上游的 `launchAppWithoutDebug` 只接受 bundle id，底下 `libidevice_ffi.a` 里的
`process_control_launch_app` 其实有 `arguments` / `arguments_count` 两个参数位，只是没人接出来。

## 用法

装好 IPA（SideStore 自签）后，两种方式传参：

**界面**：Apps 列表 → 工具栏 `terminal` 图标 → 填 Bundle ID 和参数（每行一个）

**URL scheme**：

```
stikdebug://launch-app?bundle-id=com.apple.TestFlight&arg=-ServerRoot&arg=https%3A%2F%2Fexample.com
```

`arg` 可重复；或用 `args=` 传空格分隔的一整串。

## 编译

推送到 `main` 或手动 `workflow_dispatch`，Actions 产出 `StikLaunch-unsigned-ipa`。

```bash
gh workflow run build.yml
gh run watch
gh run download -n StikLaunch-unsigned-ipa
```

产物未签名，需要用 SideStore / AltStore 自签后安装。

## 许可

上游 StikDebug 为 AGPL-3.0。本仓库只含补丁与编译脚本，构建时拉取上游源码，
产物同样受 AGPL-3.0 约束。
