# AGENTS.md — DeepTutor 项目规则

> 本文件是 TRAE 项目级规则，随仓库走、跨账号同步。
> 生效期：2026-12-01 起。
> 完整经验教训汇总见《开发规则与经验教训_来自ShuaTiXiTong.md》。

---

## 一、唯一真相来源

- 项目根目录《开发主线追踪.md》是**唯一**的全局待办 / 状态 / 分支追踪来源。
- 每个新会话 / 每次开发前，**必须先读《开发主线追踪.md》**并汇报：当前活动分支、下一步做什么、待办池内容。

## 二、Git 铁律

### 分支与 commit

| 规则 | 说明 |
|------|------|
| **禁止擅自切分支** | 未经用户本会话明确指示，禁止 `git checkout` / `git switch` / `git stash` / `git reset`。用户说"回到那个分支"必须先确认具体分支名 |
| **commit 只点名文件** | **禁止 `git add -A` / `git add .`**。多窗口并行时防止把另一窗口的半成品误提交 |
| **分支 LIFO 栈** | 完成一个分支弹栈回到父线下一任务；被打断时记录"打断点"，处理完必须归位 |
| **插队 = 新主线** | 只有用户说"立为新主线"才能插队，其他"想到的需求"一律入待办池 |

### 远程同步

| 规则 | 说明 |
|------|------|
| **origin** | `https://github.com/chenbochenggong/DeepTutor.git`（我们的 fork） |
| **upstream** | `https://github.com/HKUDS/DeepTutor.git`（原项目，每季度合并一次） |
| **同步走 Git，不用 SMB copy** | copy 文件容易丢 `.git` 目录 |
| **push 前先 pull** | 防止非快进拒绝 |
| **本地 clone 优先** | `git clone "\\源机器\共享路径\仓库"` 比 GitHub 快 N 倍，不会漏 `.git` |

### 分支命名

`feat/<方向>/<功能>`，如：
- `feat/omniedu-local-model/provider-subclass`
- `feat/wrong-sync-import/plugin-mvp`
- `feat/zh-cn-ui/locale-complete`

---

## 三、调试方法论

### 根因优先（血泪教训）

| 规则 | 说明 |
|------|------|
| **先结构根因，再表象修复** | 数据流 / 架构分层 / 单一数据源 / 守门机制 — 先查这些 |
| **谨慎用补丁** | 同时满足三个条件才允许：① 非结构性 ② 简单补丁能解决 ③ 无副作用不引入新风险 |
| **临时补丁必须登记** | 写进台账"待收编补丁清单"，结构方案落地时统一回收 |
| **结构性问题禁止补丁代偿** | 必须立项 / 批次收敛 |

### 回归 bug 处理

| 规则 | 说明 |
|------|------|
| **契约驱动改代码** | 跨模块共享数据必须有契约清单（生产者 / 消费者 / 清时机） |
| **回归历史必须登记** | 修完后登记"日期 / 现象 / 根因 / 修复版本" |
| **FAIL > 0 禁止宣称已修复** | 必须回到代码继续调试，直到 0 FAIL |

---

## 四、安全规则

### 凭据安全

| 规则 | 说明 |
|------|------|
| **APIKEY / Token 不入 git** | `.gitignore` 排除，跨设备手动 robocopy |
| **沙箱自动拦截凭据复制** | AI 无法绕过，必须用户手动执行 |
| **env 文件不硬编码** | 用 `.env` 或环境变量，`.env` 必须在 `.gitignore` 里 |

### 数据安全

| 规则 | 说明 |
|------|------|
| **调试存储前先备份** | 关键数据（用户设置 / 插件状态 / 本地知识库）先备份再改 |
| **不清用户数据目录** | 任何清理操作只清临时文件，不动 `data/user/` |

---

## 五、跨项目协作（🔴 必须严格遵守）

DeepTutor 与 ShuaTiXiTong 是**两个独立 Git 仓库**。当前 Trae 窗口工作目录是 DeepTutor，但经常需要跨项目读写。

### 路径规则

```
读 DeepTutor     →  默认相对路径（工作目录 G:\Projects\DeepTutor）
读 ShuaTiXiTong  →  绝对路径 G:\Projects\ShuaTiXiTong\xxx\yyy.js
写 DeepTutor     →  默认相对路径，commit 到 fork
写 ShuaTiXiTong  →  先 git pull → 改 → commit → push
```

### 协作规则

| 场景 | 规则 |
|------|------|
| //taishiji 那台 Trae 正在搞 STT | **不要碰**同一批文件 |
| //taishiji push 了新 commit | 本机 pull 同步 |
| 互通改动 | **单独分支**：DeepTutor feat/wrong-sync-import + ShuaTiXiTong feat/xxx-sync |
| 端口错开 | 本机 ShuaTiXiTong → 3001；//taishiji → 3000 |
| OmniEdu 调用 | 统一走 `http://192.168.0.103:8686/v1` |

### 互通架构（已定稿，零耦合）

```
ShuaTiXiTong → D:\Shared\WrongSync\incoming\ → DeepTutor Plugin 自动导入
DeepTutor   → D:\Shared\WrongSync\outgoing\ → ShuaTiXiTong 诊断回流
```

详细方案：见 ShuaTiXiTong 根目录《开发文档_DeepTutor互通方案.md》。

---

## 六、AI 自律

- 每轮任务收尾，把进度 / 活动分支 / 下一动作 / commit 号**写回**《开发主线追踪.md》
- 跨项目改动提前提醒用户并确认
- 积分超限即时暂停询问
- **不说假话**：不宣称"已修复"除非有测试证据；不宣称"完成"除非看得到文件落盘
- **沙箱拦了不绕**：sandbox 拦凭据复制 / `.git` 写操作 → 告诉用户手动跑
- **改 DT 源代码前必须先告知**（详见第十节 DeepTutor 定制开发铁律）

---

## 七、Windows + PowerShell 5 注意事项

| 坑 | 解决 |
|------|------|
| PowerShell 5 不支持 `&&` / `\|\|` | 用 `;` 或 `if ($LASTEXITCODE -eq 0)` |
| bat 文件中文编码乱码 | 用 UTF-8 无 BOM，或直接用 PowerShell |
| G 盘（NAS 映射盘）sandbox 拦写入 | 用户手动执行 |
| robocopy `/COPYALL` 报 1314 | 改用 `/COPY:DAT`（不复制 NTFS ACL） |
| 从 SMB 路径 git clone | ✅ 原生支持，速度极快 |

---

## 八、DeepTutor 开发架构速查

### 核心包（全部 editable install）

| 模块 | 路径 | 用途 |
|------|------|------|
| deeptutor | `deeptutor/` | 核心运行时 + 所有子包 |
| deeptutor_cli | `deeptutor_cli/` | CLI 入口 |
| deeptutor_web | `web/` | Next.js 前端 |

### Provider 抽象层（本地模型接入点）

- 路径：`deeptutor/services/provider_registry.py`
- 接口：`deeptutor/core/turn_request.py`
- 我们的 OmniEdu 走 `custom` provider（OpenAI Chat Completions 协议）

### Plugin 框架

- 路径：`deeptutor/plugins/`
- 文档：`docs-for-dev/PLUGINS.md`
- 生命周期：manifest → catalog → install → enable → sandbox worker

### 启动命令（venv 已激活时）

```powershell
deeptutor serve         # 后端 API
deeptutor start         # 后端 + 前端
deeptutor run chat      # CLI 对话测试
deeptutor doctor        # 环境健康检查
deeptutor plugin list   # 已安装插件
```

### 常用环境路径

| 项 | 值 |
|------|------|
| DeepTutor 源码 | G:\Projects\DeepTutor |
| ShuaTiXiTong 源码 | G:\Projects\ShuaTiXiTong |
| Python venv | C:\Users\Administrator\deeptutor-venv |
| OmniEdu | http://192.168.0.103:8686/v1 |
| 互通中转 | D:\Shared\WrongSync |

---

## 九、关键文件清单

| 文件 | 用途 | 何时读 |
|------|------|--------|
| 《开发主线追踪.md》 | DT 全局台账 | **每次新会话开工先读** |
| 《AGENTS.md》（本文件） | DT 规则 | Trae 自动加载 |
| 《开发规则与经验教训_来自ShuaTiXiTong.md》 | 完整经验汇总 | 遇到坑时翻 |
| HANDOFF_2026-12-01_初始化完成.md | 跨窗口交接 | 新窗口初始化时读 |
| ShuaTiXiTong《开发主线追踪.md》 | STT 台账 | 跨项目改 STT 前读 |
| ShuaTiXiTong《AGENTS.md》 | STT 规则 | 跨项目改 STT 前读（特别铁律 8 数据防丢） |
| ShuaTiXiTong《GC_DATA_CONTRACT.md》 | GC 契约 | STT GC 相关改动前读 |
| ShuaTiXiTong《开发文档_DeepTutor互通方案.md》 | 互通架构 | feat/wrong-sync-import 分支开发时读 |
| docs-for-dev/PLUGINS.md | DT 插件框架 | 写插件前读 |
| docs-for-dev/MODULES.md | DT 模块架构 | 改官方模块前读 |

---

## 十、DeepTutor 定制开发铁律（🔴 严格遵守）

> 2026-12-02 新增。适用于所有对 DeepTutor 源代码（`deeptutor/` 目录）的修改。

### 10.1 改代码前的"告知-确认"流程

**任何情况下，只要涉及修改 DeepTutor 源代码（`deeptutor/` 目录下的 `.py` / `.ts` / `.yaml` / `.json` 等），必须先停下来，向用户明确汇报以下信息，讨论确认后才能动手：**

| 汇报项 | 要求 |
|--------|------|
| **改哪些文件** | 列完整路径 + 预计改多少行 |
| **为什么要改**（必要性） | 解决什么问题 / 实现什么功能 / 改了之后有什么好处 |
| **工作量** | 预估时间（5 分钟 / 30 分钟 / 2 小时） |
| **风险评估** | 改坏的概率、影响范围、降级方案 |
| **回滚方案** | 如果改出问题，怎么撤销（30 秒 / 1 分钟 / 无法回滚？） |
| **是否有不用改源码的替代方案** | 优先用配置入口（`data/user/` 目录），能不改源码就不改 |

**绝对禁止**：未经上述流程就动手改代码。

### 10.2 修改时的约束

| 约束 | 说明 |
|------|------|
| **尽量小改动** | 能加一行解决的就不要加十行；能追加在末尾的就不要改中间 |
| **追加式优先** | 新增 provider 加在 PROVIDERS tuple 末尾；新增 prompt 追加在 YAML 末尾；不改已有条目 |
| **try/except 保护** | 任何读取外部配置 / 调用可能失败的 API，必须用 try/except 包起来，失败时走原有逻辑 |
| **不删不改原有逻辑** | 只加不改；原有函数签名、返回值、行为不变 |
| **改动记录** | 每改完一批，写一份《变更清单》（文件路径、行号、改了什么、为什么），commit 信息里注明 |

### 10.3 应对 upstream 更新

DeepTutor upstream（HKUDS/DeepTutor）每季度合并一次。我们的定制代码可能被 upstream 覆盖。防御策略：

| 层级 | 机制 | 说明 |
|------|------|------|
| **L1：Git 分支隔离** | 所有定制在 `feat/<方向>/<功能>` 分支，定期 rebase 到 upstream/main | AGENTS.md Git 铁律已规定 |
| **L2：优先用配置入口** | 所有可配置的东西放 `data/user/` 目录（model_catalog.json、settings 等），upstream 永远不会碰 | 天然安全 |
| **L3：尽量把扩展做成外部插件** | DeepTutor 有 Plugin 框架（`deeptutor/plugins/`），能做插件就不要改源码 | 改插件目录比改核心目录冲突概率低 |
| **L4：rebase 时手动解决冲突** | 如果 upstream 也改了我们动过的文件（概率极低，因为我们追加式），手动合并时保留我们的改动 | |

**关键认知**：`data/user/` 目录 = **天然安全区**，upstream 永远不会覆盖。`deeptutor/` 目录 = **需防御区**，每次 upstream 更新后要检查我们的改动是否还在。

### 10.4 已改源码清单（2026-12-02 OmniEdu Provider 升级）

| 文件 | 改动 | 在哪个目录 | 安全等级 |
|------|------|-----------|---------|
| `model_catalog.json` | binding 改 `"omniedu"` | `data/user/settings/` | 🟢 永远安全 |
| `provider_registry.py` | 末尾新增 ProviderSpec | `deeptutor/services/` | 🟡 需防御 |
| `prompts/zh.yaml` | 末尾新增 6 套 OmniEdu prompt | `deeptutor/learning/prompts/` | 🟡 需防御 |
| `prompts.py` | 加 provider 检测 + prompt 路由（try/except 保护） | `deeptutor/learning/` | 🟡 需防御 |

---

*本 AGENTS.md 基于 ShuaTiXiTong 项目 20+ 个会话的血泪教训提炼，针对 DeepTutor Python + Next.js 技术栈适配。核心规则（Git 铁律、调试方法论、安全规则、跨项目协作、AI 自律）保持一致。第十节（DeepTutor 定制开发铁律）基于 2026-12-02 OmniEdu Provider 升级的教训新增。*
