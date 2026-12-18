# 韩语教学网页设计规范（首尔清透冷灰玻璃 × 实体专辑预览单风 · Win + Mac 双端兼容）

本细则仅在执行 **第 3 步：生成首尔冷灰玻璃风 HTML 网页** 时加载。

---

## 一、核心视觉基调与严禁清单

- **风格名称**：首尔清透冷灰玻璃 × 实体专辑预览单风（Seoul Frosted Glass & Editorial CD Preview，无任何第三方 IP 角色或团体要素）。
- **必须包含的视觉特征**：
  1. **冷雾灰微格底**：`--bg-mist: #eef2f5` + 28px 细方格背景 + 上下固定 10px `.check-trim` 细格纹磨砂饰边 + 柔和弥散 `.ambient-orb` 光斑（`#c6d5e4` / `#c9dcd7` / `#d9e0e8`）；如工作区有自备无版权微肌理纸张图（`./assets/bg-paper-grain.jpg`），可作为浅层 `.bg-paper-veil`（`opacity: 0.14`）铺底。
  2. **限定冷调色板**：主文字 `--ink: #27323b`、次文字 `--muted: #6c7b88`、深石板蓝 `--deep-slate: #2f4358`、蓝灰 `--slate-blue: #5d748a`、鼠尾草绿 `--mist-sage: #5d807a`、清透浅薄荷 `--mint-accent: #539a87`。
  3. **磨砂玻璃与专辑物理隐喻**：`.glass`（`backdrop-filter: blur(22px) saturate(140%)`）、`.jewel-glass` + `.jewel-spine` 透明 Jewel Case 盒脊、`.cd-disc` 雾银磨砂 CD-R 装饰、银丝卷草 SVG（`.filigree-tr`）、Photocard 非对称拼贴、封底条形码 `<svg>`（`.album-footer`）。
  4. **克制挂件点缀**：仅在封面或重点卡片旁克制点缀 1–2 枚极简几何小挂件（`.keychain-charm`，默认使用 `assets/default-assets/` 原创 SVG 或内联 SVG）。
  5. **韩文 `<ruby>` 读音标注**：所有重点韩文词句必须加 `<ruby>한글<rt>拼读 · 释义</rt></ruby>`。
- **绝对禁止清单（触犯任一条即判不合格）**：
  - **严禁两侧浮动贴纸**：绝对禁止出现 `.side-mascots`、`.mascot-slot` 或左右两侧 `position: fixed` 的多槽位贴纸人物，必须与日语网站彻底区分。
  - **严禁高饱和色与粉色**：禁止高饱和亮蓝/荧光绿/任何粉色（`#ff69b4`、`#ffc0cb`、`#f472b6`、`hotpink` 等）。
  - **严禁等宽对称两栏**：采用非对称比例网格（如 `1.36fr 0.84fr`、`1.34fr 0.96fr`、`1.08fr 0.98fr 0.94fr`）。
  - **严禁手绘粗描边卡通风**：禁止 `3px` 实线卡通描边与硬色块阴影（如 `6px 7px 0`）。

---

## 二、Win + Mac 韩中双端兼容 CSS 模板片段

```css
:root {
  --bg-mist: #eef2f5;
  --ink: #27323b;
  --muted: #6c7b88;
  --deep-slate: #2f4358;
  --slate-blue: #5d748a;
  --mist-sage: #5d807a;
  --mint-accent: #539a87;
  --hairline: rgba(93, 116, 138, 0.16);
  --hl-sage: rgba(164, 194, 188, 0.28);
  --hl-blue: rgba(168, 190, 212, 0.28);
  --glass-border: rgba(255, 255, 255, 0.88);
  --glass-shadow:
    0 18px 42px rgba(36, 52, 68, 0.065),
    0 2px 8px rgba(36, 52, 68, 0.03),
    inset 0 1px 0 rgba(255, 255, 255, 0.96),
    inset 0 -1px 0 rgba(116, 138, 158, 0.14);
}

body {
  margin: 0;
  color: var(--ink);
  background-color: var(--bg-mist);
  background-image:
    linear-gradient(to right, rgba(88, 108, 126, 0.045) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(88, 108, 126, 0.045) 1px, transparent 1px);
  background-size: 28px 28px;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
  line-height: 1.78;
  overflow-x: hidden;
}

.en { font-family: Georgia, "Times New Roman", serif; letter-spacing: 0.06em; }
.kr {
  font-family: "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", "Microsoft YaHei", sans-serif;
  font-weight: 600;
  letter-spacing: -0.01em;
}

ruby rt {
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  font-size: 0.56em;
  font-weight: 500;
  color: var(--muted);
}
```

---

## 三、单步 HTML vs 完整专题页结构清单

| 文件类型 | 文件命名 | 必含模块 |
| :--- | :--- | :--- |
| **单步独立 HTML** | `第0X块-步骤Y-步骤名.html` | 顶部 `.check-trim.top` + 3 枚 `.ambient-orb` + `.editorial-bar` 杂志索引栏 + 磨砂玻璃卡片（至少含 1 个 `.jewel-glass` 或 `.cd-disc` 元素）+ `.tip-trigger`/`.tip-popover` 悬停提示 + 底部 `.check-trim.bottom` |
| **步骤 5 完整专题页** | `第0X块-完整专题页.html` | ① `html { scroll-behavior: smooth; scroll-snap-type: y proximity; }`；<br>② 顶部 sticky 胶囊磨砂导航 `.top-nav`；<br>③ 首屏 `.home-hero`（含 `.album-cover-card` CD 露出专辑卡 + 单枚 `.keychain-charm` + 非对称 `3+2` 入口卡 `.launcher-top`/`.launcher-bottom`）；<br>④ `#step1`~`#step5` 五个 `.snap-section.reveal`（`steps(6, end)` 顿帧滑入）；<br>⑤ 底部 `.album-footer`（含 `<svg` 条形码与回到顶部按钮） |

---

## 四、输出转义规则

- HTML 正文中的所有 `<`、`>`、`&` 符号必须转义为 `&lt;`、`&gt;`、`&amp;`。
- 所有引用路径必须为 `./assets/...` 相对路径或内联原创 SVG，文件名禁止包含 Windows 非法字符（`<>:"/\|?*`）。
