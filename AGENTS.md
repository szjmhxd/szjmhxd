# AGENTS.md — GitHub 个人主页仓库维护指南

本仓库 `szjmhxd/szjmhxd` 是 GitHub Profile 仓库：根目录 `README.md` 会渲染为
<https://github.com/szjmhxd> 的个人主页。所有视觉素材都是仓库内自绘 SVG，
由 `tools/` 下的 Python 脚本生成；统计卡片与贡献热力图由 GitHub Actions 每日自动更新。

## 设计约定（改任何东西前先看）

- **主题**：像素 × 科幻 × 二次元。浅色（白底蓝图）× 深色（深空霓虹）双主题。
- **双主题成对存在**：每个素材都有 `<name>.svg`（浅）和 `<name>-dark.svg`（深），
  `README.md` 用 `<picture>` 按 `prefers-color-scheme: dark` 切换，**不要只改其中一套**。
- **素材全部仓库内自绘**：不依赖第三方图床、不引入 github-readme-stats 之类的卡片服务
  （原因：卡片淡入动画在 `<img>` 下可能一直透明；语言按字节统计会被博客仓库的 HTML 冲垮）。
  仅有的外链是 3 个 shields.io 徽章（邮箱 / 博客 / GitHub）。
- **不手改 `assets/` 产物**：改生成脚本 → 重新运行 → 脚本与产物一起提交。
- GitHub 会剥离 Markdown 的 `style` 属性，所以样式全部画进 SVG；
  精选项目的「说明」列保持真文本（可选中、可被搜索引擎索引）。
- **分类色条**（名签左侧与项目表下方说明）：
  - `MAGENTA` 品红 = AstrBot 插件
  - `CYAN` 青 = 自用工具
  - `YELLOW` 黄 = AHK 脚本
- **CDN 缓存版本参数**：`README.md` 中 `assets/proj/*.svg` 和 `contrib*.svg` 带 `?v=N`，
  素材内容有可见变化时把对应 `?v=` 递增（当前名签为 `?v=2`，热力图为 `?v=5`）。
- **字体**：英文/数字点阵用内置 5x7 字模 `FONT5x7`，不依赖系统字体；
  banner 的中文文案用 `C:/Windows/Fonts/msyhbd.ttc`（微软雅黑粗体，写死在 `gen_banner.py` 的 `FONT_PATH`），
  所以 `gen_banner.py` 目前只在 Windows 上能直接跑，其余脚本无字体依赖。

## 目录结构

```
README.md                     主页内容（顶部 HTML 注释是简版部署/重建说明）
preview.html                  本地风格预览页（切换深浅色，读相对路径 assets/）
tools/
  gen_banner.py               生成 banner、4 条 divider、skills；调色板/点阵字模也在这里
  gen_projects.py             生成精选项目名签 assets/proj/<slug>{,-dark}.svg
  gen_stats.py                生成统计卡片 assets/stats{,-dark}.svg
  gen_contrib.py              生成贡献热力图 assets/contrib{,-dark}.svg
  gen_social.py               生成仓库 Social Preview 封面 assets/social/<repo>.png
assets/
  banner{,-dark}.svg          顶部横幅
  skills{,-dark}.svg          技术栈卡片
  divider-{now,stack,stats,project}{,-dark}.svg   四个区块的分隔条
  stats{,-dark}.svg           统计卡片（Actions 自动更新）
  contrib{,-dark}.svg         贡献热力图（Actions 自动更新）
  proj/<slug>{,-dark}.svg     项目名签
  social/<repo>.png           社交封面（PNG 入库，需手动上传到对应仓库）
.github/workflows/update-stats.yml   每日自动更新统计/热力图
```

## 页面结构与 README 对应关系

| 区块 | README 中位置 | 来源 | 说明 |
| :--- | :--- | :--- | :--- |
| Banner | 顶部 | `gen_banner.py` → `assets/banner{,-dark}.svg` | 含中文，需 Windows 字体 |
| 徽章 | Banner 下 3 个 shields.io 徽章 | 手写 HTML | 邮箱 `mailto:zlzzz122@163.com`、博客、GitHub 主页 |
| NOW | `<picture>` divider-now 之后 | **手写**列表 + `<sub>最后更新 YYYY.MM</sub>` | 只写确实在维护的项目/方向 |
| STACK | divider-stack 之后 | `gen_banner.py` 的 `skills_svg([...])` | 当前 6 项：Python / Java / PHP / AstrBot / AHK / SQLite |
| DATA | divider-stats 之后 | `gen_stats.py` + `gen_contrib.py` | 每天由 Actions 重算，不要手改 |
| PROJECTS | divider-project 之后 | 表格：名签 SVG（`gen_projects.py`）+ 手写中文说明 | 当前 6 行；表格下方有一行色条说明 |

## 常见改动 SOP

### 1. 更新 NOW 区块

只改 `README.md` 里 NOW 的 4 条列表和 `<sub>最后更新 YYYY.MM</sub>`（无对应 SVG）。
仓库名用反引号 `` `repo` ``，博客用 Markdown 链接。条目写「在做什么 + 最近的小进展」。

### 2. 新增 / 替换精选项目

1. 在 `tools/gen_projects.py` 的 `PROJECTS` 加一行：`(slug, 仓库名, 色键)`。
   - `slug`：短横线小写（如 `webhook-hub`）
   - `仓库名`：真实仓库名；超过 18 字符脚本会自动在最近的 `_` 处折两行，若仍超宽会 `assert` 报错
   - `色键`：`MAGENTA` / `CYAN` / `YELLOW`
2. 运行 `python tools/gen_projects.py`，生成 `assets/proj/<slug>.svg` 与 `<slug>-dark.svg`
   （同时会在仓库根目录写 `_plate_<slug>.png` 本地预览图，已被 `.gitignore` 忽略，不要提交）。
3. 在 `README.md` 的 PROJECTS 表格加一行，第一列格式：

   ```html
   <a href="https://github.com/szjmhxd/<repo>"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/proj/<slug>-dark.svg?v=2"><img src="assets/proj/<slug>.svg?v=2" width="300" alt="<repo>"></picture></a>
   ```

   第二列写一句中文说明（功能 + 亮点）。新素材的 `?v=` 可从 `1` 或 `2` 开始。
4. 如果是新分类，同步改表格下方的「色条：…」说明文案。
5. 替换已有项目的名签内容时，对应 `?v=` 数字 +1 以绕过缓存。

### 3. 更新技术栈 / Banner / 分隔线

- 技术栈：改 `tools/gen_banner.py` 末尾 `skills_svg([...])` 的列表（卡片宽度按数量均分，6 项左右为宜）。
- Banner 文案/构图：改 `tools/gen_banner.py` 的 `build_banner()` / `banner_svg()`。
- 重新生成时必须**分两次**执行浅色和深色（`THEME` 在模块导入时读取）：

  ```powershell
  python tools/gen_banner.py
  $env:THEME = "dark"; python tools/gen_banner.py
  ```

  （bash：`THEME=dark python tools/gen_banner.py`）
- 每次运行会覆盖当前主题的 `banner`、`divider-now`、`divider-stack`、`divider-stats`、
  `divider-project`、`skills` 共 6 个文件，并写 `assets/_preview_<theme>.png`（已忽略）。
- `gen_banner.py` 顶部 docstring 写的 `divider.svg` 是旧名，实际输出以上述 4 条分隔线为准。

### 4. 更新仓库 Social Preview 封面

- `tools/gen_social.py` 的 `REPOS` 每项：`name`（仓库名，决定输出 PNG 文件名）、
  `tagline`（英文短句）、`lang`、`kind`。
- 运行 `python tools/gen_social.py`（不要带 `THEME` 环境变量，封面固定浅色配色），
  输出 `assets/social/<repo>.png`（1280×640）。
- GitHub 没有上传 API，需人工到对应仓库 **Settings → Social preview** 上传。
- PNG 需要入库。

### 5. 刷新统计卡片 / 贡献热力图

- 平时不用管，Actions 每天自动跑。
- 手动刷新：
  - `python tools/gen_stats.py`：只调用公开端点 `api.github.com/users/{USER}` 与其公开仓库列表
    （`per_page=100`，公开仓库超过 100 个要补分页）。口径：非 fork、有主语言的仓库按**主语言出现次数**统计前 3。
    有 `GITHUB_TOKEN` / `GH_TOKEN` 时会附带 `Authorization` 以减少匿名限流，但公开端点决定了**只统计公开仓库**；
    不要改成 `/user/repos`（会把私有仓库算进仓库数、Star 和语言分布）。
  - `python tools/gen_contrib.py`：需要 token，按 `CONTRIB_TOKEN` / `GITHUB_TOKEN` / `GH_TOKEN` / 已登录 `gh auth token` 顺序取。
    数据来自 GraphQL `contributionsCollection`，输出含活跃天数、最长连续、单日峰值。
    口径：**本人 token** 的日历包含私有仓库的每日提交计数（产物只有汇总格子，不含仓库名/内容）；
    Actions 默认 `GITHUB_TOKEN` 只能看到公开贡献。工作流为热力图步骤注入
    `secrets.CONTRIB_TOKEN || secrets.GITHUB_TOKEN`：要包含私有提交，需在仓库
    Settings → Secrets and variables → Actions 新建 secret `CONTRIB_TOKEN`（fine-grained PAT：All repositories +
    Metadata/Contents read；或 classic PAT 带 `repo` scope）；未配置时自动回退默认 token，仅统计公开贡献。

## 自动化：`.github/workflows/update-stats.yml`

- **托管**：GitHub Actions 云端 `ubuntu-latest`，Python 3.12，`pip install pillow`，不需要本机/NAS。
- **触发**：
  - `schedule: cron "0 3 * * *"`（UTC 03:00 = 北京时间 11:00；免费 runner 调度常有延迟，
    实际多在 UTC 09:30–10:15 运行）
  - `workflow_dispatch`（Actions 页面 Run workflow，或 `gh workflow run update-stats -R szjmhxd/szjmhxd`）
- **流程**：`gen_stats.py` → `gen_contrib.py` → `git add assets/stats.svg assets/stats-dark.svg
  assets/contrib.svg assets/contrib-dark.svg` → 暂存区有变化才以 `github-actions[bot]` 身份提交
  `chore: 更新统计卡片与贡献热力图` 并 push。
- **权限**：`permissions.contents: write`，用工作流默认注入的 `secrets.GITHUB_TOKEN` 提交；
  热力图步骤额外优先使用 `secrets.CONTRIB_TOKEN`（本人 PAT，用于统计私有仓库贡献，见上文）。
- **注意**：
  - 不要把 `git add` 范围扩到手写文件（README、名签等），这个工作流只负责 4 个 SVG。
  - 统计卡片（仓库数、Star、语言分布）与精选项目表只展示公开仓库；私有仓库只参与热力图的每日贡献计数。
  - 公开仓库标准 runner 免费；Free 账号私有仓库每月 $12 计算额度（约 2000 分钟 Linux），当前用量每月约 10 分钟。
  - `gen_stats.py` 已附带 `Authorization: Bearer {GITHUB_TOKEN}`（工作流已注入该环境变量），避免匿名 REST
    （每 IP 60 次/小时，runner 为共享 IP）触发 403；2026-12-24 曾因此失败一次。
  - 公开仓库连续 60 天无活动会被 GitHub 自动禁用定时工作流；每天 bot 提交算活动，风险低。

## 校验与提交

仓库没有自动化测试，改动后按以下步骤自检：

1. 运行对应生成脚本，确认终端无报错、产物已更新；
2. 本地浏览器打开 `preview.html` 切深浅色看效果（注意 preview 页不校验 `?v=`）；
3. `git status` / `git diff` 核对：只包含预期改动，没有 `_preview_*.png`、`_plate_*.png` 等临时文件；
4. 检查 `README.md` 新增的 `<picture>` 浅/深两套路径都存在、拼写一致；
5. 确认新增链接的仓库是 public、内容不含 Token / Cookie / 隐私信息。

提交规范：Conventional Commits + 中文简述，沿用历史风格（`feat:` / `fix:` / `polish:` / `chore:` / `docs:`）。
推送：`git push origin main`；直连失败时走代理或用 `gh` 完成。

## 环境

- Python 3 + Pillow（生成脚本依赖）；git；`gh` CLI（可选，用于取 token、手动触发 Actions）。
- `gen_banner.py` 需要 Windows 字体 `C:\Windows\Fonts\msyhbd.ttc`；在 Linux / Actions 上跑它需改 `FONT_PATH` 或提供同名字体。
- `.gitignore` 已忽略：`.workbuddy/`、`assets/_preview_*.png`、`_*.png`、`_*.html`、`_*.svg`、`*.tmp`、`__pycache__/`、`tools/win.py`、`.tmp/`。