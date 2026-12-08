# Game VFX & Action Studio V7.0｜安装与使用

## V7.0 核心升级一览
在 100% 完整保留 **V6.1.3 Pro 纯 VFX 特效引擎**（模板 A–D、六轮实图压测补丁、13 类技能、13 色卡、26 特效元素、16 项 QA）的基础上，正式扩展为三大工作模式双引擎工作台：
1. **模式 1｜纯 VFX 特效设定（V6.1.3 Pro）**：单技能生命周期拆解、模板 A–D 与大画幅视觉母版。
2. **模式 2｜动作技能组与商业全案（Action Moveset）**：新增 **模板 E（白底四行横带动作组）**、**模板 F（5 帧节拍连招 + 通栏大招）**、**模板 G1/G2/G3（三段/四段商业全案板）**，内置地平线对齐锁、特效退让权重锁、招式名去重锁与超长板防糊字拆页策略。
3. **模式 3｜I2V 5 秒动态释放脚本**：一键输出「防穿帮高精细首帧提示词」+「5 套 5 秒分秒运镜脚本」（重器翻滚砸地流 / 特写拉远展阵流 / 重刃劈斩爆汁流 / 法系回旋发射流 / 灵巧踏浪特写喷射流），内置武器与持握手刚性防畸变锁。

## 选择使用方式

### 1. 本地可视化工作台（推荐）
双击 `assets/generator.html`，使用 Chrome、Edge、Safari 等现代浏览器打开。无需安装依赖、服务器、账号或 API。
- 顶部可直接切换三大工作模式，并内置三套一键案例：**载入故障代码案例（VFX）**、**载入裂铠动作案例（动作技能组）**、**载入锦鲤邮差案例（I2V 脚本）**。
- 配置完成后点击「生成完整设计指令」，复制或导出 Markdown 后发给所用智能体执行。
- 兼容读取旧版 `vfx61pro` 浏览器本地存档，也支持 JSON 导出/导入跨设备迁移。

### 2. 支持 Agent Skills 目录规范的智能体
保留 `game-vfx-prompt-studio` 文件夹名和完整目录，导入至宿主的 Skills 目录或通过 ZIP 导入功能加载。启用后输入「使用 game-vfx-prompt-studio，设计一个……」即可。规范参考：https://agentskills.io/specification

### 3. 不支持 Skill 安装的智能体
使用随包提供的 `references/Universal.md`（单文件完整包含 V7.0 双引擎规则、实测补丁、动作/I2V 模板与全部预设 JSON）作为系统指令或上传至对话；也可直接粘贴 `assets/generator.html` 生成的自包含指令。

## 文件清单
- `SKILL.md`：标准入口、三大模式路由、触发规则与不可退化约束。
- `README.md`：V7.0 安装、使用与维护说明。
- `references/engine.md`：V7.0 双引擎完整规范（V6.1.3 纯 VFX + 模板 E/F/G 动作技能组 + I2V 5 秒动态脚本 + 16 项质量门）。
- `references/presets.json`：全量预设库（原 V6.1.3 全部预设 + V7.0 动作版式、体型发力流派、打击感节拍词库、5 套 I2V 运镜脚本、3 套内置案例）。
- `references/Universal.md`：单文件通用版，供不支持目录 Skill 的智能体使用。
- `assets/generator.html`：V7.0 离线可视化交互工作台，无外部依赖。
- `references/TEST.md`：基础功能交付测试、六轮 VFX 实图压测、以及三批动作全案与 6 段 I2V 视频调研回归记录。

## 升级维护
核心源文件为 `references/presets.json` 与 `references/engine.md`；`assets/generator.html` 与 `references/Universal.md` 内嵌了同步副本，修改源文件后需同步更新以防版本漂移。
