# 播放回退、媒体库反馈与单集循环验证

验证源码为 `972d7ffac04b04508570c64959f0aba3020d1155`，Git tree 为 `44464e7b07441e972dae98dd0cfbe82241fc3db2`，位于 `zhhshss/TV` 的 `verify/agent-test-7b9961822421`。本地整合提交 `2577a68a2cbdc803cf813bdbf47473472a8bf00f` 的文件树与快照完全一致。主工作树保持干净。

后续提交仅补充本报告、索引与文档链接；应用和验证工作流保持与快照相同。

## 修复范围

- Exo 超时和音轨恢复共享一次自动 MPV 尝试；初始化失败后保留已消耗状态。手动选择引擎优先，播放器重建保留位置、暂停、倍速与循环模式。
- 媒体库保留首次播放原因，区分请求超时、请求失败、无匹配剧集与候选耗尽。自动重试保留失败链，显式播放和取消清理状态；可用原始列表仍能打开。
- 单集循环在片尾和自然结束时重播本集。重播重置片尾与社区跳过的消费状态，保留已获取区间，停止下一集预加载；空播放器重播忽略来源返回的旧进度。原生循环缓冲结束后补跳片头，手动跳集和时移行为保留。
- AGENTS.md 按用户要求取消 subagent 人为数量上限。

## 构建与检查

所有运行都核对了同一提交与分支。

| 检查 | 运行 | 结果 |
| --- | --- | --- |
| ARM64 Debug 单测 | [50643319729](https://github.com/zhhshss/TV/actions/runs/50643319729) | 成功；应用 1,598、catvod 263、quickjs 29，共 1,890 项，零失败、零跳过 |
| TV ARM64 Debug | [50643523221](https://github.com/zhhshss/TV/actions/runs/50643523221) | 成功；下载 APK 的包名、ABI 与签名通过 |
| 手机 ARM64 Debug | [50643523349](https://github.com/zhhshss/TV/actions/runs/50643523349) | 成功；下载 APK 的包名、ABI 与签名通过 |
| TV lint | [50643523322](https://github.com/zhhshss/TV/actions/runs/50643523322) | 全量失败；完整 XML 与基线对照没有新增错误或警告 |
| API 34 Android 场景 | [50643522174](https://github.com/zhhshss/TV/actions/runs/50643522174) | 成功；核心 112 项、目录／源弹窗补充 11 项，共 123 项，零失败、零跳过；含媒体库回调 8 项与真实 Exo 重建循环状态 1 项 |

[Android 摘要](android-summary.json)核对同一 SHA，两个分组分别为 33 项 core 和 79 项 library，补充 11 项目录／源弹窗测试也通过。单测还通过 OEM Gson 与 Python Spider API 检查。下载 XML 确认 `LibrarySelectionFailureTest` 实际执行 17 项，`SoftwareEngineFallbackTest` 9 项，`VodPlaybackControllerTest` 35 项，`CommunitySkipRuntimeTest` 4 项。

执行的 Gradle 任务包括：

```text
:catvod:testDebugUnitTest :quickjs:testDebugUnitTest :app:testLeanbackArm64_v8aDebugUnitTest
:app:assembleLeanbackArm64_v8aDebug
:app:assembleMobileArm64_v8aDebug
:app:lintLeanbackArm64_v8aDebug
```

均通过现有 GHA SDK／隔离调试配置运行，JDK 21、Python 3.10、Android SDK 37.0、Media3 固定提交 `342f6590e02ac390e0bd6b4488b8a1bff55747c1`。两份 APK 使用 `com.fongmi.android.tv.agent`，不含正式签名配置；产物哈希和大小在 [results.json](results.json)。

Lint 基线为 `a9de1c049a6dd54644f94a212df753625c1029d0`，应用源码与上游 `884e6fe6ed4379476cfa782164b53b71ec5d1b11` 相同，仅更新 AGENTS.md。[基线运行 50637907633](https://github.com/zhhshss/TV/actions/runs/50637907633) 有 109 个错误、414 个警告、6 个提示；当前为 109 个错误、413 个警告、6 个提示。[完整对照](lint-comparison.json)按类型、内容、文件与次数比较，新增错误和警告均为 0。沿用仓库既有 lint 配置。

## 本地复核与边界

主 agent 亲自复跑 124 项聚焦 JUnit、三语 aapt2 资源编译及 18 项真实 PlayerManager 源码控制流测试。后者使用受控引擎工厂与调度器，覆盖手动切换、初始化失败、音轨／超时预算、暂停、位置、倍速、循环、平台转交及时移重建；原始 Manager 的 15 项检查有 12 项失败，加入循环保护前的三个新场景也均失败。

本机只有约 1.9 GiB 内存，完整 Gradle 验证使用 GHA。ADB 没有连接到 ARM 设备，未验证真实 MPV 初始化／原生循环、硬件音画输出与长期直播。#152 首次约 29 分钟中断的根因仍需要设备日志；本轮修复播放失败之后的换源与反馈。API 34 x86_64 模拟器验证 UI 与 Exo 控制流，不能替代 ARM 原生播放。
