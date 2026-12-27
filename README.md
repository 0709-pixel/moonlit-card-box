# 月光牌匣 · 暗夜鎏金玫瑰每日塔罗抽签

**[打开月光牌匣，抽取今日一签 →](https://0709-pixel.github.io/moonlit-card-box/)**

用浏览器即可直接体验完整 22 张大阿卡纳扇形抽牌与情感微光指引，无需注册或登录。所有牌面插画、交互与文案已自包含内联，开箱即用。

1. 进入页面先收下一句今日元气启程语，轻点开启 22 张巴洛克鎏金玫瑰扇面牌阵（44 组正逆位全量牌库）。
2. 指尖左右滑动实时突出选牌，点击 3D 真双面翻牌，查看全彩玫瑰鎏金牌面、今日气候与行动小贴士，并支持一键保存 750×1334 鎏金日签海报。
3. 点底部「深解」，在「感情」与「事业」之间切换。感情有 4 种关系状态、16 个问题。事业有在职突破、求职跳槽、副业探索 3 种状态，每种 4 个问题。选好困惑，就能读到情绪共鸣、牌面映照、可复制的参考句和宜做与避坑建议。
4. 两个主题共用每日深解次数。当天首次深解沿用今日主签，试抽不影响结果。如有后续次数，每次另抽指引牌。浏览器会记住上次的主题和各自的选择，手账按主题标记深解记录。
5. 抽牌页可展开「牌背样式与自定义圆徽」面板切换牌背或上传本地 Logo（自动压缩并保存在本机浏览器）。导出的海报内置在线访问地址与可扫描二维码，并支持移动端原生分享。

**Love and career readings.** After drawing your daily love card, open **深解** and choose **感情** (Love, 16 questions) or **事业** (Career, 12 questions about your current job, a job search, or a side project). Each reading includes a reflection, a card interpretation, a phrase you can copy, and practical tips. Both topics share the daily limit. The first reading uses your daily card. Any additional readings draw a separate guide card.

**默认保护隐私。** 抽牌记录、近 30 天手账与自定义牌背 Logo 均只保存在你的本机浏览器（`localStorage`），不会上传至任何服务器。在「手账」页确认清空记录会保留牌背和 Logo，重置则会删除全部本机设置。所有牌意与解牌内容仅供娱乐与情绪陪伴参考。

## 在 Codex / Antigravity 安装月光牌匣 Skill

支持开放 Agent Skills 标准，一份 Skill 同时兼容 **Codex** 和 **Antigravity**。任选一种方式，安装后在新会话中输入「抽一张今天的塔罗牌」或「打开月光牌匣」，助手会先给出在线入口。抽牌、翻牌与手账记录均在浏览器中完成。

**在 Codex 对话中发送**

```text
$skill-installer install https://github.com/0709-pixel/moonlit-card-box/tree/main/skills/moonlit-card-box
```

**在终端使用 npx（支持 Codex 与 Antigravity）**

```bash
# 安装到 Codex
npx skills add 0709-pixel/moonlit-card-box --skill moonlit-card-box -a codex

# 安装到 Antigravity
npx skills add 0709-pixel/moonlit-card-box --skill moonlit-card-box -a antigravity

# 同时安装到两者
npx skills add 0709-pixel/moonlit-card-box --skill moonlit-card-box -a codex -a antigravity
```

**手动复制（Codex 与 Antigravity 通用）**

下载并解压[仓库 ZIP](https://github.com/0709-pixel/moonlit-card-box/archive/refs/heads/main.zip)，将 `skills/moonlit-card-box` 整个目录复制到跨工具全局目录 `~/.agents/skills/moonlit-card-box`（Antigravity 也支持全局 `~/.gemini/config/skills/moonlit-card-box` 或项目内 `.agents/skills/moonlit-card-box`）。也可在解压后的仓库根目录运行以下命令。

```bash
mkdir -p ~/.agents/skills/moonlit-card-box
cp skills/moonlit-card-box/SKILL.md ~/.agents/skills/moonlit-card-box/SKILL.md
```

## 可选离线使用

下载上面的 ZIP，保留 `docs/` 目录即可离线运行。`docs/index.html` 已内联全部样式、脚本与高清彩绘玫瑰牌面资源，可直接用浏览器打开，或在仓库根目录启动本机静态服务：

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory docs
```

Windows 可将 `python3` 换成 `py -3`。用近期版本的 Chrome 打开 `http://127.0.0.1:8765/`，断网也能完整抽牌与生成海报。在线站点与本机站点的浏览器手账数据各自独立。

## 目录与部署

| 路径 | 用途 |
| --- | --- |
| [docs/index.html](docs/index.html) | 应用主入口，自包含全部界面、脚本、44 组正逆位牌库与彩绘玫瑰插画 |
| [docs/.nojekyll](docs/.nojekyll) | 静态发布标记，跳过 Jekyll 处理 |
| [skills/moonlit-card-box/SKILL.md](skills/moonlit-card-box/SKILL.md) | 面向 Codex 与 Antigravity 玩家的中英双语开箱 Skill |
| [.github/workflows/pages.yml](.github/workflows/pages.yml) | 推送到 `main` 或从 Actions 手动触发时，自动发布 `docs/` 到 GitHub Pages |
