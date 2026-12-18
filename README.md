# Korean Feynman Tutor Skill（韩语五年级大白话费曼学习与网页笔记工坊）

[![License: MIT](https://img.shields.io/badge/License-MIT-2f4358.svg)](./LICENSE)
[![Platform: Win & macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-539a87.svg)](#-windows--macos-安装与使用)
[![Skill Format: SKILL.md](https://img.shields.io/badge/Agent%20Skill-SKILL.md-5d748a.svg)](#-skill-目录结构)

> 把**任意韩语教材**变成“五年级小学生都能一眼看懂”的费曼五步学习流：禁绝晦涩语言学术语 + 全韩文 `<ruby>` 拼读拆解 + 首尔清透冷灰玻璃专辑风 HTML 教学页 + Obsidian 四件套自动归档 + 跨平台确定性校验。

---

## 🖼️ 网页效果预览（基于《延世韩国语》材料制作）

下面这张预览页使用**《延世韩国语 1》第 1 课学习材料框架**（配合五年级大白话引擎与原创例句演示，不含任何商业教材原文）生成，完整呈现冷雾灰网格底纹、磨砂 Jewel Case 盒脊、露边 CD-R 专辑封面卡、非对称 `3+2` 曲目入口、全韩文 `<ruby>` 拼读切分与封底条形码：

![韩语费曼教学网页预览（基于《延世韩国语 1》第 1 课材料框架）](./preview/preview-kr.png)

- **可交互完整网页源码**：[preview/yonsei-korean-preview.html](./preview/yonsei-korean-preview.html)（下载后用浏览器直接打开，或在 GitHub 开启 Pages 后即可在线浏览磨砂玻璃交互效果）

---

## ✨ 为什么做这个 Skill？

很多零基础同学学韩语时容易卡在两个地方：
1. **语法书黑话太多**：动不动就是“体言、用言、粘着语、阳性阴性元音和谐、鼻音同化”，刚背完四十音根本不想看。
2. **听写反应慢、新窗口断档**：每次重新开对话都要交代进度、大白话要求和网页样式，换一台 Windows 或 Mac 电脑还容易遇到字体错乱、路径失效。

这个 Skill 坚持**引擎与教材解耦** + **大白话降维表达**：
- **零黑话替换**：用“字底下的小底托”“句尾小尾巴”“看最后字里有没有 `ㅏ` 或 `ㅗ`”讲清规律，并在脚本里直接拦截学术术语；
- **换教材不改 Skill**：无论是高校教材、TOPIK 备考资料还是任意零基础/中高级韩语书，只要放进工作区建档即可接管运行。

---

## 🎯 核心能力

- **五年级零基础大白话费曼五步推进**：
  1. `步骤 1：简单解释`（每个知识点最多 1 个直观小画面，全韩文附拼读与 `<ruby>`）
  2. `步骤 2：困惑检查`（先用大白话理顺疑问 + 点出 3 个易错小坑 + 出 3 道盲区小关）
  3. `步骤 3：改进循环`（逐句批改 + 压成 3 步顺手动作 + 2 句自己拼写巩固）
  4. `步骤 4：理解难点`（针对真实漏写细节做卡点诊断，不套空话）
  5. `步骤 5：教学片段`（30 秒口播版 + 考场 5 步 SOP + 收官四件套落盘）
- **首尔清透冷灰玻璃 × 实体专辑预览单风 HTML（Seoul Frosted Glass & Editorial CD Preview）**：
  - 冷雾灰 `#eef2f5` + 28px 细方格底 + 上下 10px 细格纹磨砂饰边 + 柔和弥散光斑 + 深石板蓝 `#2f4358` 与清透浅薄荷 `#539a87` 点缀
  - `backdrop-filter` 磨砂玻璃卡片、透明 Jewel Case 盒脊、雾银磨砂 CD-R 装饰、银丝卷草 SVG、Photocard 非对称拼贴与封底条形码
  - **与日语网页严格区分**：严禁出现两侧浮动贴纸、高饱和色、粉色与对称两栏；内置原创极简 SVG 挂件，零第三方图片也能直接渲染
- **Win + macOS 双持原生兼容**：全相对 POSIX 路径、UTF-8 编码、同时覆盖 Mac（`PingFang SC` + `Apple SD Gothic Neo`）与 Win（`Microsoft YaHei` + `Malgun Gothic`）字体栈，内置纯 Python 标准库离线校验脚本。

---

## 📂 Skill 目录结构（渐进式三层加载）

```text
korean-feynman-tutor/
├── SKILL.md                                   # L1 触发入口 + L2 薄契约工作流（<100 行）
├── references/                                # L3 按阶段按需加载的细则
│   ├── feynman-workflow-and-style.md          # 费曼五步协议、黑话替换表与新教材 4 步建档 SOP
│   ├── html-design-spec-kr.md                 # 首尔冷灰玻璃专辑风 CSS、禁侧边贴纸与双端字体规范
│   └── obsidian-and-closing-sop.md            # 步骤 5 四件套落盘、相对双链与 Markdown 表格规范
├── scripts/
│   └── check_kr_delivery.py                   # 离线确定性校验脚本（禁术语/禁侧边贴纸/字体/路径）
└── assets/
    ├── sample-step5-note.md                   # 原创韩语笔记格式样例
    ├── kr-assets-manifest.json                # 中性氛围素材与极简挂件配置模板
    └── default-assets/                        # 原创零版权极简 SVG 挂件
        ├── charm-mint.svg
        └── charm-white.svg
```

> 仓库根目录另附带展示目录 `preview/`（含 `yonsei-korean-preview.html` 与 `preview-kr.png`），用于在 GitHub 首页直观预览基于《延世韩国语 1》框架生成的网页效果；轻量 Release 安装包 `korean-feynman-tutor-v1.0.0.zip` 不打包该展示目录。

---

## 🖥️ Windows & macOS 安装与使用

### 方式一：直接导入 Release ZIP（WorkBuddy / Claude Desktop & Web）
1. 前往本仓库 **Releases** 页面下载 `korean-feynman-tutor-v1.0.0.zip`（ZIP 根目录直接包含 `SKILL.md`，未多套一层文件夹）。
2. 在客户端技能面板中选择**导入技能 / 上传 ZIP**即可生效。

### 方式二：OpenAI Codex 解压安装（Win + macOS）
Codex 遵循开放 Agent Skills 标准，优先读取全局 `~/.agents/skills/` 与项目级 `.agents/skills/`（同时兼容旧版 `~/.codex/skills/`）。由于本仓库的 Release ZIP 根目录直接是 `SKILL.md`（未套外层文件夹），解压时**务必指定目标子目录**：

- **macOS / Linux**：
  ```bash
  mkdir -p ~/.agents/skills/korean-feynman-tutor
  unzip korean-feynman-tutor-v1.0.0.zip -d ~/.agents/skills/korean-feynman-tutor
  # 如需兼容旧版 Codex 路径，也可同步解压到 ~/.codex/skills/korean-feynman-tutor
  ```
- **Windows（PowerShell）**：
  ```powershell
  Expand-Archive -Path .\korean-feynman-tutor-v1.0.0.zip -DestinationPath "$env:USERPROFILE\.agents\skills\korean-feynman-tutor" -Force
  # 旧版兼容路径："$env:USERPROFILE\.codex\skills\korean-feynman-tutor"
  ```
- 解压后确认 `korean-feynman-tutor/SKILL.md` 存在，重启 Codex 或新开会话即可自动识别。

### 方式三：目录安装（Claude Code / Antigravity / Codex 项目级）
将本仓库内的 `SKILL.md`、`references/`、`scripts/`、`assets/` 放入以下任意目录（推荐项目级目录以便 Win/Mac 云盘或 Git 同步）：

| 工具平台 | macOS 路径 | Windows (PowerShell) 路径 |
| :--- | :--- | :--- |
| **Codex（全局标准路径）** | `~/.agents/skills/korean-feynman-tutor/` | `$env:USERPROFILE\.agents\skills\korean-feynman-tutor\` |
| **Codex（旧版兼容路径）** | `~/.codex/skills/korean-feynman-tutor/` | `$env:USERPROFILE\.codex\skills\korean-feynman-tutor\` |
| **Codex / Antigravity（项目级）** | `<你的学习仓库>/.agents/skills/korean-feynman-tutor/` | `<你的学习仓库>\.agents\skills\korean-feynman-tutor\` |
| **Claude Code（全局）** | `~/.claude/skills/korean-feynman-tutor/` | `$env:USERPROFILE\.claude\skills\korean-feynman-tutor\` |
| **Claude Code（项目级）** | `<你的学习仓库>/.claude/skills/korean-feynman-tutor/` | `<你的学习仓库>\.claude\skills\korean-feynman-tutor\` |
| **Antigravity（全局）** | `~/.gemini/config/skills/korean-feynman-tutor/` | `$env:USERPROFILE\.gemini\config\skills\korean-feynman-tutor\` |

---

## 🚀 换任意新教材的 3 步“换卡带”用法

1. **放入你的教材或大纲**：将你自己的韩语教材 PDF、目录或大纲放到工作区 `韩语学习/教材/`。
2. **冷启动建档**：在对话中发送：
   > `使用 korean-feynman-tutor 为新教材做冷启动建档，生成目录、重点排序与进度，并从知识块 1 步骤 1 开始`
3. **单步推进与收官**：每轮只学 1 个费曼步骤并做小练习；走到步骤 5 时，Skill 会自动生成笔记、更新主页、合并完整专题页并推进进度。

---

## 🎨 使用自备无版权素材（可选）

仓库内默认附带 2 枚原创极简薄荷/银白 SVG 挂件，零外部图片也能直接渲染完整网页。如你有自备或授权的低饱和浅灰纹理图，可放入 `韩语学习/教学/html/assets/` 并按 `assets/kr-assets-manifest.json` 的中性命名（`bg-paper-grain.jpg`、`bg-stardust.jpg`、`bg-mist-film.jpg`）替换。

---

## ✅ 本地确定性校验脚本

每次生成网页或步骤 5 笔记后，可离线运行脚本检查术语禁区、风格边界与双端字体（Python 3.8+ 纯标准库，零外部依赖）：

```bash
# macOS / Linux
python3 scripts/check_kr_delivery.py --html path/to/第01块-完整专题页.html --note path/to/01-主题.md

# Windows (PowerShell / CMD)
python scripts/check_kr_delivery.py --html path\to\第01块-完整专题页.html --note path\to\01-主题.md
```

---

## 📄 开源协议与免责声明

- 本项目代码、提示词架构与原创 SVG 资产采用 [MIT License](./LICENSE) 开源。
- **版权说明**：本仓库不包含任何第三方商业教材原文、配套音频或受版权保护的明星/角色视觉素材；使用者自行导入本地工作区的学习材料与装饰素材，请遵守各自来源的版权与授权条款。
