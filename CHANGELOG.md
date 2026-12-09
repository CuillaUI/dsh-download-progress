# 变更日志（Changelog）

记录 `dsh-download-progress` 的版本变更，日期为北京时间（Asia/Shanghai）。

## 发布 — 2026-12-09 13:50

已发布到 GitHub + npm + 市场：
- GitHub：`CuillaUI/dsh-download-progress` main = `5d648e8`（按用户指定仓库发布；期间脚本误建又删除过 `dsh-download-progress-cuillaui`，已清理）。已打 `dsh-plugin` topic，README 含 dsh-plugin.org 授权声明。
- npm：包名 `dsh-ddp@0.5.7`（npm 屏蔽词 `download`，先后尝试 `dsh-download-progress-cuillaui` / `dsh-download-progress` 均被拒，最终用内部前缀 `dsh-ddp` 发布成功，`dist-tags.latest=0.5.7`）。
- awesome-dsh-plugin：投稿 yml 已写入 fork `CuillaUI/awesome-dsh-plugin`（`data/plugins/CuillaUI__dsh-download-progress.yml`），PR #21910 开着（head 已同步到最新提交）。

## 0.5.7 — 2026-12-09 13:20

`client.js` 修复：圆环形态（`ddp-mx--ring`）此前把速度文字压成 0 宽、只藏在悬停提示，导致魔塔 ModelScope 这类不返回 Content-Length 的下载看不到实时网速。现让 `.ddp-mx--ring .ddp-mx-rate` 与长条一样展开显示速度，实测圆环宽度 62px→111px（多出的是速度文字）。两份 README 与英文版的实测案例同步更新。

## 文档 — 2026-12-09 13:15

在两份 README（运行版 + 发布版）的「效果」一节新增「实测：模型仓库下载」小节，记录魔塔 ModelScope（无 Content-Length → 圆环）与 hf-mirror（有 Content-Length → 长条）两个真实下载案例；发布版 README.en.md 同步英文案例。纯文档改动，不升版本号。

## 0.5.6 — 2026-12-09 12:58

按 dsh-plugin-publisher 自动化发布规则做发布前改造（本次不发布）：
- `package.json`：`name` 从 `@local/dsh-download-progress` 改为合规名 `dsh-download-progress-cuillaui`（原带 scope 的 `@` 会被发布脚本硬校验拒绝）；移除 `private: true`（否则无法发布 npm）；补 `publishConfig`（registry + access public）；`files` 收录 `icon-256.png`、`screenshots.json`、`README.en.md`。
- 图标：按 `icon.svg` 用 Pillow 重绘 `icon-256.png`（256×256 位图，市场 tile 拒收 SVG）。
- `screenshots.json`：新建占位空数组（无截图资源，待补）。
- `VERSION`：新建，写入 `0.5.6`。
- `README.md`：补 frontmatter 六字段（display_name / display_name_en / description_zh / description_en / author: CuillaUI / homepage: cuillaui.github.io）与 dsh-plugin.org 授权声明。
- `README.en.md`：新建英文版，与中文版互链。
- `state/registry.js`：`BUILD_TAG` 同步至 `0.5.6`。

## 历史版本

本库基于 [Sama05/dsh-download-progress](https://github.com/Sama05/dsh-download-progress)（MIT），0.5.1–0.5.5 的本地修改记录见 `README.md`「本地修改记录」一节。
