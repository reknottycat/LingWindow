# LingWindow 验证地图（Verification map）

本文件记录本仓当前可执行的验证入口、固定正例/负例与尚未验证的边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/LingWindow`（github） |
| 默认分支 | `lingwindow/0.7.0` |
| 地图绑定 commit | `89202665b4eebd9bddf4290ef8aa834e6789e615` |
| 采集日期（UTC） | 2027-01-01 |

## 2. 核心行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 已验证事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| Windows HY-MT2 worker 协议与错误处理（离线） | python3 scripts/test_windows_hymt2_worker.py（加载 scripts/windows-hymt2-worker.py、scripts/setup-windows-hymt2.py） | Ran 16 tests — OK；FakeTranslator 下正常翻译/显式失败路径/进度 | 失败请求需返回结构化错误且 worker 继续服务；不能把 FakeTranslator 当真实模型推理 |
| 音频采集与本地转写（系统音频/麦克风/混合/指定应用） | src-tauri/**、src/**、README Features | 文档声明；未运行 | 需显式点击才预热电平；打开设置不得启动采集；俄语需俄语模型 |
| 本地 HY-MT2 翻译（Apple MLX 4-bit / Windows Python+Transformers/CUDA）与原有 LMT/OPUS-MT 选项 | docs/HYMT2-LOCAL.md、docs/WINDOWS-HYMT2-BUILD.md、docs/SPEC.md | 文档存在；未运行真实翻译 | 仅支持俄/英→中；模型许可证与能力差异 |
| 悬浮字幕/工具栏/拖拽/偏好保存与静默文本测试 | README Features、src/**、docs/PRIVACY.md | 未运行桌面应用 | 隐私边界：不采集未授权音频；偏好持久化与可见控制 |

## 3. 已执行的验证（隔离副本；精确绑定上述 commit）

| 命令（隔离副本） | 退出码 | 结果 | 说明 |
| --- | ---: | --- | --- |
| `python3 scripts/test_windows_hymt2_worker.py` | 0 | Ran 16 tests in 0.026s — OK（含 3 条 FakeTranslator 第三方日志与模型下载进度模拟） | 正例/常规检查 |

环境：macOS arm64，Python 3.13.17 / Node v26.13.1 / Apple Swift 6.4.2（按各检查需要）；所有命令在隔离副本内运行，不写远端。

## 4. 固定负例与边界预期

- 非法 worker 请求（未知 op/源/目标语言/空文本）→ 必须返回错误且不崩溃（16 tests 覆盖，实测通过）
- 翻译失败/模型下载失败 → 必须有结构化错误/进度，不吞错（实测通过）
- FakeTranslator/单测通过 → 不得当作真实 HY-MT2 质量或系统音频端到端通过（边界声明）
- 未获授权采集系统音频或上传内容 → 禁止（本地转写/翻译，隐私文档）

## 5. 未验证 / 限制（必须保留，不得当作通过）

- .github/workflows/windows-hymt2.yml（Windows runner CI；另两个 build/pages workflow 为 .disabled）
- npm install/typecheck/构建 Tauri、桌面 UI 与字幕显示
- 真实 MLX/HYMT2 模型推理、系统音频/麦克风采集、macOS/Windows 实机
- 非 Fast 档位回执未核
- CI 状态：本文件所在 PR 的 checks 以平台实时读回为准；若仓库没有相应 workflow，则不存在 CI 结果，不能声称满足「必需 CI 绿」。
- 真实外部系统/生产/模型/设备/支付或交易等环境均未因本文件而获得授权或验证。

## 6. 维护

- scripts/windows-hymt2-worker.py、scripts/test_windows_hymt2_worker.py、src-tauri/**、docs/HYMT2-LOCAL.md 或模型依赖变化时；main head 变化时。
- 维护触发：默认分支 head 变化，或本文件列出的入口/脚本/测试/策略发生变化时，重新运行并更新绑定 commit 与实测记录。
- 维护者：仓库所有者/维护者；请勿把本文件当作生产验收或合并授权。
