# Skill 分发与发布

## 目录约定

`skills/` 是 Skills 的源目录，包含一个跨平台总入口和每个平台一个独立入口。CLI 平台的 Skill 使用仓库中的 `sau` 命令；TikTok 没有 CLI，使用本仓库现有的 Chrome 上传器。

| 平台 | Skill 目录 | CLI 入口 |
| --- | --- | --- |
| 跨平台总入口 | `social-publisher` | 按用户指定的平台转到下方入口 |
| 抖音 | `douyin-upload` | `sau douyin` |
| Bilibili | `bilibili-upload` | `sau bilibili` |
| 小红书 | `xiaohongshu-upload` | `sau xiaohongshu` |
| 快手 | `kuaishou-upload` | `sau kuaishou` |
| 视频号 | `tencent-upload` | `sau tencent` |
| 百家号 | `baijiahao-upload` | `sau baijiahao` |
| 大鱼号 | `dayu-upload` | `sau dayu` |
| 支付宝生活号 | `alipay-upload` | `sau alipay` |
| 微博 | `weibo-upload` | `sau weibo` |
| 虎扑 | `hupu-upload` | `sau hupu` |
| TikTok | `tiktok-upload` | 无；仓库 Chrome uploader |
| 雪球 | `xueqiu-upload` | `sau xueqiu` |
| YouTube | `youtube-upload` | `sau youtube` |
| 知乎 | `zhihu-upload` | `sau zhihu` |
| 微信公众号 | `wechat-upload` | `sau wechat` |
| Facebook 个人主页 | `facebook-upload` | `sau facebook` |
| Facebook Page | `meta-upload` | `sau facebook-page` |
| Instagram | `instagram-upload` | `sau instagram` |

## 分发渠道

以下渠道需要在您自己的账号下完成发布与核对。发布前请确认仓库已设为公开，并按需配置 `agent-skills` topic。

| 渠道 | 上架方式 | 状态 |
| --- | --- | --- |
| GitHub 源仓库 | 以公开仓库的 `skills/` 为源；按目录安装 | 待发布 |
| GitHub Skills CLI | `gh skill publish skills --tag <version>` | 待发布；安装命令：`gh skill install onismzzm-hub/social-publisher` |
| skills.sh | 从 GitHub 源自动索引：`npx skills add onismzzm-hub/social-publisher --skill <skill-name>` | 待索引 |
| SkillsMP | 从公开 GitHub 仓库索引 `SKILL.md` | 待索引 |
| SkillHub.club | 推送 GitHub 仓库中的 `SKILL.md`，由站点自动索引 | 待核对 |
| SkillHub.space | 网页上传，或用 `shsc publish` 发布 | 待提交 |
| SkillHub.cn | 网页、CLI 或 Agent 发布；frontmatter 需含 `slug`、`displayName`、`version`、`summary`、`license` | 待提交 |
| 讯飞星辰 SkillHub（`skill.xfyun.cn`） | `@astron-team/skillhub publish <path> --namespace <namespace>` | 待配置账号与 API Token |
| SkillHub（`useskillhub.com`） | 申请 Publisher 权限后按 `skillhub.json` 提交审核 | 待评估 |
| ClawHub | 对每个 Skill 目录运行 `clawhub skill publish <path>` | 待发布 |
| SkillHub Registry（skillhub.fyi） | 面向自有 Registry，非公共发现目录 | 本次不作为公共渠道 |

平台名称相似但账号体系和发布流程不同。本文分别记录 `skillhub.space`、`skillhub.cn`、`skill.xfyun.cn`、`useskillhub.com` 与 `skillhub.fyi`，不要把一个站点的登录或 CLI 用到另一个站点。

当前发布目标共 19 个：跨平台总入口和 18 个平台 Skill。每个 Skill 的许可证写在对应 frontmatter；ClawHub 发布会按 MIT-0 授权。

发布前请在各市场检索同名条目，避免覆盖其他发布者的 Skill。本包跨平台总入口使用 `social-publisher`；其余 Skill 使用 `social-publisher-<skill-directory>`。

## 安装示例

从 `skills.sh` CLI 安装总入口或一个平台 Skill：

```bash
npx skills add onismzzm-hub/social-publisher --skill social-publisher
npx skills add onismzzm-hub/social-publisher --skill douyin-upload
```

将 `douyin-upload` 换成上表中的目录名。此命令用于安装 GitHub 源；不会安装 Python 项目本身，也不会创建 `sau` 命令。CLI 运行环境仍按 [安装说明](./install.md) 配置。`sau skill install` 并不存在，不要在文档或 Skill 中引用。

## 新增平台发布清单

新增平台时，在同一个 PR 完成以下更新：

- 新增或更新 `skills/<platform>-upload/SKILL.md`；若无 CLI，写清楚实际入口和依赖，不编造命令
- 在 Skill frontmatter 中写明 `license`、唯一 `slug`、`displayName`、`version` 和 `summary`；上架 ClawHub 前确认有权按 MIT-0 发布
- 更新 README 功能表和所有平台 Skill 链接；平台或 Skill 数量变化时同步更新 README 徽章
- 更新本页平台映射与渠道状态
- 更新 `docs/CLI.md`，写清可用命令及不支持的能力
- 检查独立安装所需的说明和文件都在对应 Skill 目录内；不要依赖该目录之外的相对路径
- 检查发布包没有账号文件、Cookie、截图、密钥或本机路径
- 对每个适用的公开 Skills 市场完成提交，或记录明确的账号、格式、许可等阻塞原因；核对许可、审核和版本要求，未提交或待审核不得标成已上架

GitHub PR 模板也包含相同的提醒清单。更改 CLI 参数、登录流程或平台限制时，同步修改对应 Skill，避免 Skill 与实现逐渐失配。
