# 常用来源（定位线索，不是实时事实）

## 飞书

按当前用户已核验的飞书上期周报和本机配置定位资料。只读团队来源，未经授权不写入。CLI 身份核验见相邻 feishu-work-report/references/cli-user-access.md。

## 主机与仓库

按任务在本机核对 SSH 别名与仓库。分别查 HARP/CV 的任务轨迹、逆合成的候选池与同预算对照、科学认知域 Agent 的评测构成与配对结果、ChemEngine 发布记录及手稿和 DOE 验收。只读采集，不改变服务或任务，不输出凭证。

## 快速发现

- Codex 对话：`~/.codex/sessions/YYYY/MM/DD/*.jsonl`，读 session_meta.cwd 及相关 user/assistant final；注意分叉含历史消息，按事件时间归属。
- Cursor 对话：`~/.cursor/projects/<project>/agent-transcripts/**/*.jsonl`，适当读取母会话，不把全部子代理排错日志搬进周报。
- 仓库：先查 remote、分支与时间范围内提交；再验证相关远端 SHA/PR/文件。读取实验 summary、质量审计及交付 manifest，不能仅凭文件名 accepted 推断整体项目完成。
- ChemEngine 发布：`docker_service/RELEASE_NOTES.md`、`release_bundle/RELEASE_PUBLISH_STAMP.json`、S3 发布日志；不读取 `.env`、凭证或打印秘密。
- 人员安排：本例原讨论标题《工作安排建议》，同事 DOE/HARP 10—11 月计划。按本次相关性核查原讨论，不复用旧安排冒充实时进度。

BIC-shared-types 为团队来源，默认不单列个人成果；2026-10-12 用户要求删除该团队成果章节。需要报告本人 BIC 工作时，先核实具体负责动作，不能把同事提交加入。

公开展示链接使用前检查可用性；GitHub 私有引用及服务器路径默认只进证据 Markdown。
