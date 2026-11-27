<div align="center">

# Quiet Craft

一套从真实产品打磨中沉淀出来的 **AI Agent 审美与 UI 工艺 Skills**<br/>
聚焦克制减法、视觉锚点、微交互稳定性与 GitHub 文档视觉工程

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-1cc883?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Format-Agent%20Skills%20(SKILL.md)-2a302e?style=flat-square" alt="Agent Skills" />
</p>

</div>

---

大多数设计规范只停留在“静态画面好看”或“抽象原则”。**Quiet Craft** 收录的是在真实桌面与开源产品迭代中踩坑总结出的可执行工艺法则——既抵御 AI 生成界面常见的**装饰堆砌**（满屏卡片、光晕、胶囊徽章、废话提示），也警惕过度极简带来的**失焦与寡淡**。

## 收录 Skills

| Skill | 适用场景 | 核心方法论 |
| :--- | :--- | :--- |
| **[ui-craft](skills/ui-craft/SKILL.md)** | 桌面端工具、浮窗、Web Popover、弹窗、多主题系统 | 「眯眼测试」与单一实心主色锚点 · 彩色内容区主题浅底悬停（12%–17%） · 双层导航形态互斥 · 悬停间隙防闪烁粘滞 · 低频偏好轻入口 |
| **[readme-visual-craft](skills/readme-visual-craft/SKILL.md)** | 开源项目 README 排版、Hero 展示大图、多主题画廊 | GitHub `850px` 正文栏缩放字号倒推公式 · 2:1 克制首屏构图 · 同结构多皮肤深浅交替「打牌叠放」 · 图文绑定网格与原生 Markdown 维护性 |

## 核心理念速览

1. **每屏留一处过得了「眯眼测试」的实心主色锚点**：不让 5 处亮色打架，也不缩到 2px 细线让多主题失去辨识度；同屏次级动作主动退让。
2. **悬停态要顾及前景色彩**：在 Emoji / 图标 / 彩图区用 12%–17% 主题浅底代替实心亮色或死灰，既保主题血脉又不撞色。
3. **双层导航形态互斥**：一级用实心面，二级就退成纯文字加粗；一级用下划线，二级用浅底小块，避免两排胶囊打架。
4. **静态截图看不出的交互稳态**：跟随 hover 联动的底栏/预览区在指针经过间隙时保持粘滞不闪白；删除“点叉关闭 / Tab 切换”类多余提示。
5. **展示图按真实落地视口倒推字号**：在 `1600px` 宽的 GitHub 展示图里，最小文字需 ≥ `17–18pt`，否则缩到浏览器里会比代码块还小。

## 如何使用

本仓库采用通用的 `SKILL.md` 格式，兼容 Antigravity、Claude Code、Codex、Cursor 等支持 Agent Skills 的编程助手：

### 方式一：安装到本地 Agent Skills 目录

```bash
git clone https://github.com/LingyeNBird/quiet-craft.git

# 例如安装到 Antigravity / Gemini 全局 skills 目录：
mkdir -p ~/.gemini/config/skills
cp -r quiet-craft/skills/* ~/.gemini/config/skills/
```

### 方式二：直接在对话中引用

```text
请先阅读 https://raw.githubusercontent.com/LingyeNBird/quiet-craft/main/skills/ui-craft/SKILL.md，再按其中的工艺规范帮我审查并优化当前界面。
```

## 开源协议

本项目基于 **[MIT License](LICENSE)** 开源，持续随实战项目迭代补充。
