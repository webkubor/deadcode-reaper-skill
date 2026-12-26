---
name: deadcode-reaper-skill
version: 1.6.0
description: "代码与技能墓碑收割机 — 识别并清除代码库中「自称已废」的墓碑技能、AI 幽灵碎片、死代码、临时备份与无用构建缓存，并审计无消费方资源（密钥/模型/缓存/分支/任务，判据「谁在用」），含 macOS 系统授权（TCC）里已删应用留下的永久遗留。自动统计释放的 Token 与战报卡片。无用本身就是删除的充分理由，立了墓碑不叫下线，入土为安才叫下线。触发词: 墓碑、死代码、减法、垃圾回收、清理无用、tombstone、reaper、清理技能、代码下线、gc、减法优先、tombstone-reaper、磁盘清理、治理盘点、资源审计、密钥审计、无消费方、孤儿密钥、系统授权、隐私授权、TCC、已删应用残留、授权遗留。"
license: MIT
author: webkubor
category: devops
platforms: [linux, macos]
metadata:
  openclaw:
    tags: [devops, cleanup, gc, dead-code, maintenance, tombstone, ai-artifacts, cache]
    requires:
      bins: [bash, git, python3, find, du, wc, grep]
---

# 🪦 墓碑收割者 (Tombstone Reaper)

> **"立了墓碑不叫下线，入土为安才叫下线。"**  
> 很多开发者在废弃某项功能时，习惯把文件头部改成 `【已停用】`、`deprecated`，以为结案了 —— 这是**立了墓碑**。  
> 墓碑比死代码更危险：它占着检索池，霸占触发词，继续污染 Agent 上下文并消耗 Token。

---

## 核心定律（减法优先）

> 本节是「有没有用、该不该删」的**唯一真源**（owner 2026-12-04 拍板）。思维透镜 `subtraction`、
> 各项目的规则文档只放指向本节的指针，不另写一份。

**减法定律：无用本身就是删除的充分理由。删除不需要论证，保留才需要。**

| | 删错了 | 留错了 |
|---|---|---|
| 代价 | 一次 `git revert` | 每个未来的读者都要重新判断一次「这个还有用吗」 |
| 承担者 | 删的人，一次 | 之后每一个人、每一次 Agent 检索 |
| 可逆性 | 完全可逆（版本控制就是为此存在的） | 不可逆——腐烂是累积的 |

### 谁来判「有没有用」

- **客观事实由规则判**：命中下文「自动化判定铁律」的任一条，是事实而不是价值判断，agent 直接执行减法，不请示。
- **价值由 owner 判**（owner 2026-12-04 纠正）：凡是落到「有没有价值」「以后业务用不用得上」「值不值得留」的判断，
  判定权在 owner，agent 不替 owner 推断。agent 只摆四件事实：**谁在写、谁在读、留着的成本、删了会少什么**；
  不下「无价值」「不用留」「可以直接砍」这类结论。
- **owner 已有的数据、记录、表、归档、配置、能力**一律按「价值由 owner 判」处理，**即便查不到读者**——
  「没查到谁在读」是事实，「所以没用」是价值判断。

---

## 收割核心对象（Tombstones & Ghosts）

| 类型 | 典型症状 | 危害 | 处置方式 |
|---|---|---|---|
| **⚰️ 墓碑技能** | `SKILL.md` 前 25 行 frontmatter 含 `【已停用】`、`已废弃`、`该链路退役` 或 `status: deprecated` | 占着关键词，Agent 依然会被误触发 | `git mv` 进 `archive/skills/`（保留 rename 历史） |
| **🤖 AI 幽灵** | `*.rej`（Patch 失败抛弃块）、`*.scratch.*`、`scratch/temp_*`、`temp_*.py` | 污染 Agent 检索上下文，产生模型幻觉 | 彻底粉碎删除 |
| **🗑️ 幽灵垃圾** | `*.bak`、`*.bak2`、`*.update.lock`、`*~`、`.DS_Store` | 污染 `git status`，容易误提交进仓库 | 彻底粉碎删除 |
| **📄 草稿碎片** | < 100 字节且无 frontmatter 的散落 `.md` | 误导全局搜索，形成知识噪音 | 归档或删除 |
| **🌳 残留工作树** | 任务已结束、没人收的 `git worktree` | 导致本地全局搜索（grep/find）双倍冗余 | 能不能删由你外接的清理程序判断：`--check` 用 `--dry-run` 预演，`--bury` 才删；没接时只列出、不删 |
| **🧟 会话遗留资产** | 已并入的本地/远端分支、`/tmp/<项目>-*` 诊断残留、stash | 任务结束没人管：17 个 worktree 曾占死 15 条已并入分支，/tmp 脚本无判据无人清 | `--sessions` 触发；分支须已并入且不被 worktree 占用；/tmp 须超龄且无进程占用；stash 只报告或需显式开关 |
| **⚡ 构建与系统缓存** | 项目级 `__pycache__` / `.turbo` 及系统级包管理器（npm/pip/go/brew）缓存 | 白白蚕食数 GB 到数十 GB 磁盘空间 | 需加 `--cache` 或 `--system-cache` 触发清理 |
| **🕳️ 无消费方资源**（2026-11-17 并入 resource-audit） | 没有任何消费方的密钥/模型/缓存/分支/任务（判据是「谁在用」，**不是**「多大多旧」）；实例：secret_vault 孤儿密钥曾占 44% | 空烧成本、占检索池、误导盘点 | 审计出无消费方后按本表对应类别处置；密钥/模型类先验证有效性再清 |

## 清理域地图（一个入口路由，语义不混装）

清理域共三个技能，**判据与授权级别不同，刻意不合并**：

| 场景 | 走哪个 | 授权语义 |
|---|---|---|
| 日常垃圾：墓碑/幽灵/备份/草稿/工作树/会话资产/缓存/无消费方资源 | **本技能** | 铁律命中**免请示**直接减法 |
| 服务/仓库/部署/凭据/数据的退役下线 | 所属项目的退役流程 | **需授权**，六层清单（运行/源码/本机/数据/身份/发现）+ 备份 + 逐项复查，范围不清先问 |
| 定时任务的价值密度与僵尸 cron | 定时任务维护手册 | 按「谁的任务、多久跑一次」判断，不按资产清理判据 |

> ⚠️ 墓碑铁律的「免请示」**绝不适用于服务/凭据/数据退役** —— 那是 service-retirement
> 的授权领地。把免请示语义带进退役 = 用垃圾回收的刀切生产资产。

### 子域：macOS 系统授权遗留（TCC）

**删掉 app 不会删掉它的隐私授权。** macOS 的 TCC 授权与 app 文件解耦——系统故意保留
授权记录，这样重装后不用重新授权。所以 app 删了，`系统设置 → 隐私与安全性` 里的条目
会**永久留着**，直到有人主动清。这是本技能过去漏掉的一整个域。

数据库：`~/Library/Application Support/com.apple.TCC/TCC.db`（用户级，sqlite3 可读写）。

`access` 表的 `client` 有两种形态，**判据完全不同**：

| 形态 | 判据 | 可靠性 |
|---|---|---|
| 绝对路径 | `[ -e "$client" ]` 为假 → 已删 | **可靠**，直接删 |
| bundle id | 不在 app 目录里 → 已删 | 必须用下面的方法，**不能用 mdfind / lsregister** |

**bundle id 的判据坑**（2026-12-05 实测）：`mdfind` 和 `lsregister -dump` 都会大量假阴性——
系统组件（`com.apple.accessibility.AccessibilityUIServer`）和 CLI 工具
（`com.anthropic.claude-code`）根本不在它们的索引里。拿它们当判据会误删系统授权，
授权一没，系统功能直接罢工。

可靠做法是**直接扫 app 目录取 bundle id**：

```bash
for d in /Applications "$HOME/Applications" /System/Applications /System/Library/CoreServices; do
  [ -d "$d" ] || continue
  for a in "$d"/*.app; do
    [ -e "$a" ] || continue
    mdls -name kMDItemCFBundleIdentifier "$a" 2>/dev/null | sed 's/.*= //' | tr -d '"'
  done
done | sort -u
```

**流程**：① `cp` 备份 TCC.db 到 `~/.local/state/` → ② 路径型失效的先删（零风险）
→ ③ bundle id 用上面的清单比对，**逐个抽查高价值 app 是否真没装**（VSCode / QQ / Docker
这类容易装在非标准位置的）→ ④ 事务删除 → ⑤ 复查失效 client 归零。

**同类规则：npm 包超过 72 小时不能 unpublish**，只能 `npm deprecate`。停护一个项目时
别以为「删库」就等于 npm 上消失了——包会一直在，真实用户还在下载。清之前先查月下载量。

---

## 快速开始

### 1. 运行验尸报告（只读安全检查）
```bash
bash scripts/reap.sh --check      # 或 --dry-run
```

### 2. 执行常规入土安葬（清理墓碑、AI 碎片与垃圾）
```bash
bash scripts/reap.sh --bury       # 或 --apply（两者完全等价）
```

### 3. 全量深度减法（含项目构建缓存与系统纯缓存）
```bash
bash scripts/reap.sh --bury --deep # 或 --all
```

### 4. 只打晒单卡片（适合贴 PR / 社交媒体）
```bash
bash scripts/reap.sh --bury --share
```

### 5. 收割会话过程资产（分支 / /tmp 遗留 / stash）
```bash
bash scripts/reap.sh --check --sessions    # 报告已并入分支、/tmp 项目遗留、stash
bash scripts/reap.sh --bury  --sessions    # 删已并入分支 + 超龄 /tmp 遗留（stash 只报告，默认不动）
bash scripts/reap.sh --bury  --sessions --remote --stash  # 连远端已并入分支与 stash 一起清
```
判据：分支须 `git merge-base --is-ancestor HEAD` 且不被任何 worktree 占用（被占分支 `-d` 必失败，先清 worktree）；`/tmp` 条目须匹配 `<项目名>-*`、mtime 超过 `REAP_SESS_STALE_DAYS`（默认 7 天）、不在最近 1 小时内、且无活跃进程占用（`lsof +D`，保护并行会话）。

### 6. worktree 交给外接的清理程序
本技能不自带 worktree 判断。「`git status` 干净」看不到被忽略的 `.env` 和数据库，也不知道分支有没有合入，照它删会丢东西。

- 接法：把可执行文件放到 `~/.config/deadcode-reaper/worktree-cleaner`，或用 `REAPER_WORKTREE_CLEANER` 指定路径。它在仓库目录里被调用，带 `--dry-run` 只预演，不带才删，失败返回非 0；预演时每个可删的 worktree 输出一行 `将回收：<路径>`。
- 没接：只列出 worktree，请逐个确认后自己用 `git worktree remove`（不加 `--force`）。
- 已有别的定时任务在清理 worktree：加 `--no-worktrees` 跳过。

### 7. 查看累计功德账本
```bash
bash scripts/reap.sh --stats
```

> 旧版示例路径 `skills/devops/tombstone-reaper/scripts/reap.sh` 是历史命名；当前仓库路径是 `scripts/reap.sh`（仓库根即 SKILL 根）。

---

## 自动化判定铁律

只覆盖代码、脚本、技能文件、临时产物这类**可由 git 召回**的东西。命中以下任意一条，**直接执行减法，不需要请示**：
1. **自称已废**：文件里写着「已废弃 / 已停用 / 已退役 / deprecated」（SKILL.md 看前 25 行）；
2. **零引用**：全仓（排除自身、二进制、历史归档）没有任何 import / 调用 / require；
3. **不在实跑清单**：脚本不在 launchd / crontab / CI / hooks 里；
4. **服务对象已消失**：它调用的 API / 数据表 / CLI 已从系统中物理移除，端点返 410，上游已停止维护；
5. **真源已迁移**：同一事实有了新的权威出处，这份是残留的第二真源；
6. **过程性文档已完成或已停摆**：方案稿、迁移计划、交接清单，要么落地成任务要么删；
7. **临时产物**：构建过程生成的 `.bak`、`.bak2`、`.update.lock`、`~` 文件；
8. **验证后被取代**（owner 2026-11-17 判例扩展）：经实测验证其流程已被更优通道取代、
   继续保留构成双写/漂移风险的能力（例：手工编辑 agent 配置的技能被自动化注入通道取代）。
   证据入 commit message，git mv 归档可召回。

### 什么时候必须问 owner

- **落到价值判断**：见上文「谁来判有没有用」——数据、记录、表、归档、配置、能力，或任何「以后用不用得上」的推断；
- **判据不成立却想删**：还有引用、还在跑，但你觉得设计不好——那是重构不是删除；
- **删除会改变别人的工作方式**：多机系统里别的机器在用的命令（2026-09-11 教训：有两个命令
  本机零调用，但一个是 agent 唯一外发通道、一个是 4 台服务器的部署入口——**单机统计判断不了多机系统**）；
- **主人明确说过要留**：如 `free-imgbed` 必须留在 GitHub 且公开，存量图靠它。

### 反模式

- ❌ 「先留着吧，万一以后要用」——对代码而言版本控制就是那个「以后」；对数据和记录，这句话该由 owner 来说，不该由 agent 替他否定
- ❌ 判据客观时还列清单让 owner 勾——把自己的活推给人；但落到价值判断时**必须**交给 owner，不算推活
- ❌ 替 owner 下价值结论：「这张表没人读，不用留」「归档没意义」——只摆事实，结论留给 owner
- ❌ 删一半：删了实现留下文档，删了表留下查询，删了命令留下文档里的引用
- ❌ 用「没人用」当唯一判据而不看使用者是谁（多机系统）

---

## 行为约束（自我保护，避免自食其果）

- **自身目录排除**：脚本会在每次启动时锚定 `SELF_DIR`，任何落在自身目录（含 `archive/skills/`）下的命中都会被跳过，避免 reaper 在自己仓库跑时把 SKILL.md 自己归档了。
- **`archive/` 排除锚定自身**：用户项目里已有的 `archive/` 不会被一刀切排除 —— 只排除 reaper 自己的归档根。
- **撞名防御**：归档目标用「完整相对路径以 `/` 换 `__`」命名，`plugins/auth/SKILL.md` 与 `tools/auth/SKILL.md` 不会互相覆盖。
- **空草稿阈值**：< 100 字节且无 frontmatter 的 `.md` 才算碎片（≈ 30 CJK 或 100 ASCII 字符以内）。

---

## 恢复方式（如何从冥界召回）

任何通过本工具清理的内容都受 Git 严密保护：
```bash
git checkout HEAD~1 -- path/to/resurrected-file
# 或
git revert <cleanup-commit-hash>
```
不用担心误删，勇敢做减法！