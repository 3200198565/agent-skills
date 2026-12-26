# Agent Skills / AI 智能体技能合集

A small collection of plain-text skills for AI agents: rules and
checklists an agent loads before doing a class of work, so it makes
fewer unforced errors — inventing facts, claiming work is done without
proof, installing unaudited code, or burning a user's time on signup
flows.

一套给 AI 智能体用的纯文本技能：智能体在做某类活之前先加载对应的
规矩和检查单，少犯低级错误——瞎编事实、没验证就说做完了、装没
审计过的代码、让用户在注册流程里陪跑。

Every skill here is a single `SKILL.md` file: no scripts, nothing to
install, and no API keys of its own. A skill may instruct your agent to
fetch a public API (for example `x_post_reader`), but the skill itself
runs no code. Read it, audit it in a minute, then use it.

每个技能就是一个 `SKILL.md` 文件：无脚本、不用安装、自身不要密钥。
个别技能会指导智能体请求公开接口（比如 `x_post_reader`），但技能
本身不运行任何代码。读一遍、一分钟审计完，就能用。

## Skills / 技能清单

| Skill | What it does / 用途 | When to use / 适用场景 |
|---|---|---|
| [x_post_reader](skills/x_post_reader/SKILL.md) | Read a known X/Twitter post, thread, and replies with no login or key / 免登录读已知 X 帖子、作者串和回复 | User shares an X link; checking a claim against a specific post / 用户发来 X 链接；核对某条帖子的说法 |
| [memory_hygiene](skills/memory_hygiene/SKILL.md) | Audit and slim long-term memory without losing history / 给长期记忆做体检瘦身，不丢历史 | Core memory bloated, rules conflict, stale status / 核心记忆太长、规则打架、状态过期 |
| [cross_checked_claims](skills/cross_checked_claims/SKILL.md) | Facts need checkable sources; consequential claims need two / 事实要有可查出处，重要结论要双源交叉验证 | News, prices, versions, money, decisions / 新闻、价格、版本、钱、做决定 |
| [security_review](skills/security_review/SKILL.md) | Threat-model and secure-coding review in one pass / 一次过完威胁建模和安全编码审查 | Before launch; before installing third-party code / 上线前；装第三方代码前 |
| [verification_before_completion](skills/verification_before_completion/SKILL.md) | Fresh evidence before claiming done / 说做完之前先拿新鲜证据 | Any "done / fixed / sent" report / 任何"做完了/修好了/发出了"的汇报 |
| [humanizer](skills/humanizer/SKILL.md) | Strip AI-sounding phrasing from Chinese/English copy, add no facts / 去掉中英文文案的 AI 味，不添加原文没有的事实 | Product copy, posts, listings, scripts / 商品文案、帖子、脚本 |
| [claim_free_credits](skills/claim_free_credits/SKILL.md) | Claim free API credits and free tiers in a batch, honestly / 批量领取免费额度和免费档，门槛如实标注 | Free-tier hunting, credit inventory / 薅免费额度、额度盘点 |
| [work_modes](skills/work_modes/SKILL.md) | Pick the lightest sufficient working mode per task / 按任务选最轻够用的工作模式 | Every task: routing effort to match stakes / 每个任务：投入与重要性匹配 |

## How to use / 使用方法

**Option A — skills directory.** Copy the skill folders you want into
your agent's skills directory (the exact path depends on your agent
framework). Each `SKILL.md` starts with YAML frontmatter (`name`,
`description`) so skill loaders can index it.

**方式 A——放进技能目录。** 把想要的技能文件夹复制到你的智能体的
skills 目录（具体路径看你用的框架）。每个 `SKILL.md` 头部有 YAML
frontmatter（`name`、`description`），方便技能加载器识别。

**Option B — paste it.** No skills system? Paste the whole `SKILL.md`
into the conversation or your system prompt and tell the agent to
follow it for this task.

**方式 B——直接贴。** 没有技能系统就把整个 `SKILL.md` 贴进对话或
系统提示词，让智能体这次按它做。

Skills compose: `cross_checked_claims` + `verification_before_completion`
is the "don't lie to me" pair; `security_review` before installing
anything a post recommends; `work_modes` to decide how much process a
task deserves in the first place.

技能可以组合：`cross_checked_claims` + `verification_before_completion`
是"不许瞎编"二人组；装任何帖子推荐的东西之前先过 `security_review`；
`work_modes` 决定一个任务到底值得多少流程。

## Safety / 安全声明

- Plain text only. No scripts, no install hooks, no binaries.
  纯文本。无脚本、无安装钩子、无二进制文件。
- No code runs from these files: no telemetry, and no API keys are
  requested or stored by the skills themselves. Where a skill tells
  your agent to call a public API or open a signup page, that happens
  through your agent's normal tools and approvals.
  这些文件本身不运行代码：无遥测，技能自身不索取或保存密钥。技能
  指导智能体请求公开接口或打开注册页时，走的是智能体原有的工具和
  审批流程。
- Nothing here grants permission: reading a skill does not authorize
  spending, publishing, deleting, or changing accounts and servers.
  Your agent's approval gates still apply.
  这里没有任何授权：读了技能不等于允许花钱、发布、删除或改动账号
  服务器，你智能体原有的审批闸门照常有效。
- Some skills were adapted from public work; each such `SKILL.md`
  keeps its attribution and licence note at the top.
  部分技能改编自公开作品，每个相关 `SKILL.md` 头部保留了来源归因
  和许可证说明。

## Licence / 许可证

MIT. See [LICENSE](LICENSE). Adapted skills keep their upstream
attribution inside their own files; upstream licences (MIT /
Apache-2.0) apply to those originals.

MIT 许可证，见 [LICENSE](LICENSE)。改编技能在各自文件内保留上游
归因；上游原作适用其自身许可证（MIT / Apache-2.0）。
