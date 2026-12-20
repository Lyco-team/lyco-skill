# Preflight Search Reference

One-stop command/expansion reference for the preflight workflow. Load only when running
ACQUIRE/REASON scenes; the SKILL.md body stays lean.

## 1. Near-Synonym Expansion Rules

Seed term = the goal's core verb + noun (e.g. "merge pdf"). Expand each round:

| Direction | Example |
|-----------|---------|
| 中文 ↔ English | 合并 pdf → merge pdf → combine pdf → pdf toolkit |
| 上位词 / 下位词 | ocr → table extraction → pdf table parse → document AI |
| 行业黑话 / 社区叫法 | 逆向 → reverse engineering → unpacking → crack |
| 动词/名词变体 | build a bot → automation → auto-reply CLI |
| 缩写 / 全称 | SO → Stack Overflow → stackoverflow |

对每个近义词搜索近期项目，按 owner/repo 去重。找到至少 2 个可信候选，或连续 2 轮没有新结果后结束。

## 2. gh CLI Commands

```bash
# auth check (fail fast)
gh auth status

# 将 shell 变量 cutoff 设为调研日前 6 个月的 YYYY-MM-DD
# 候选不足时把 cutoff 扩到 12 个月
term="merge pdf"
gh search repos "$term" "pushed:>=$cutoff" --archived=false --sort updated --limit 15

# 交叉检索覆盖率和历史先例
gh search repos "$term" --sort stars --limit 15
gh search code "merge_pdf " --limit 20

# 核查元数据、默认分支的最近提交与正式发行
gh repo view owner/repo --json url,licenseInfo,stargazerCount,isArchived,isFork,defaultBranchRef,latestRelease,pushedAt
gh api --method GET repos/owner/repo/commits -F per_page=10 \
  --jq '.[] | {date: .commit.committer.date, message: .commit.message, url: .html_url}'

# gh 不可用时，用 GitHub API 搜索
curl -fsS -G https://api.github.com/search/repositories \
  --data-urlencode "q=$term pushed:>=$cutoff archived:false" \
  --data-urlencode 'sort=updated' --data-urlencode 'per_page=15'
```

`pushed_at` 用于初筛。以默认分支上实质的代码、兼容性或安全更新，或正式发行作为维护证据。
核对日期和内容，跳过单独的 README、徽章、机械同步等无关更新。检查 fork 是否只有同步，
以及 `latestRelease` 是否为正式发行。GitHub 的 `updated_at` 和星数都不能证明近期维护。
记录候选的需求覆盖率、最近实质提交日期和链接、最近正式发行日期（若有）、归档状态和许可证。
如果在检查范围内未能确认实质更新，标为「维护未核实」。

## 2.5 Package Registry & `lilyco-intel` Commands（必检，防 GitHub Star 盲区）

GitHub 按星排序会漏掉「低星但近 90 天下载量已起飞」的新秀（如 `waterkit`、`handy-keys`）。涉及 Rust / JS / Python 选型时，**必须同步检索包注册表或本地 `lilyco-intel`**：

```bash
# 优先用本地 lilyco-intel（多源采集 + 双语扩展 + 6 信号高价值排序 + Hidden Gem 标注）
lilyco-intel --data-dir ~/.local/share/lilyco-intel harvest --query "$term" --sources crates,github,npm
lilyco-intel --data-dir ~/.local/share/lilyco-intel search "$term" --json

# 或直接查 crates.io API（按近 90 天下载排序）
curl -fsS -H "User-Agent: lyco-preflight/1.0" \
  "https://crates.io/api/v1/crates?q=${term// /+}&sort=recent-downloads&per_page=10"
```

## 3. Forum / Niche-Knowledge Site List

Use web_search with `site:` filters (read-only; no login scraping):

| Site | Filter | Use for |
|------|--------|---------|
| Reddit | `site:reddit.com <term> pitfalls OR experience` | real-world gotchas, tool opinions |
| Stack Overflow | `site:stackoverflow.com <term>` | edge cases, error signatures |
| 吾爱破解 | `site:52pojie.cn <term>` | 逆向/脱壳/补丁/冷门工具知识 (login-walled; search-only) |
| Hacker News | `site:news.ycombinator.com <term>` | ecosystem debate, alternatives |
| GitHub Issues | `site:github.com <owner/repo> issues <error>` | known bugs in the candidate itself |

Extract only what official docs miss: 坑 (pitfalls), boundary behavior, anti-patterns,
alternative discussions. Summarize with source links; never paste walled content.

## 4. Build-vs-Buy Fit Matrix

默认按调研日判断。近 6 个月有实质维护的项目优先，6–12 个月仍可推荐。超过 12 个月则降级，
需要可核验的当前兼容性、维护响应或稳定版本证据才能排回首选。已归档或超过 24 个月且无维护证据时，
默认列为历史参考。对生态变化快的方向可以缩短窗口，按用户明确要求调整。

| Coverage of requirement | Maintenance | Verdict |
|-------------------------|-------------|---------|
| ≥80% and hard constraints pass | usable with verified evidence | **Adopt** (default) |
| 50–80% or a fixable gap | usable or a new maintainer can take over | **Fork / extend** (name the gap and maintenance cost) |
| Archived or long inactive | no current maintenance evidence | **Historical reference** |
| No viable candidate | — | **Explore / build**, and name the constraint behind the decision |

License flags: GPL/AGPL in closed-source, "no license" (not usable), MIT/Apache-2.0/BSD
are safe defaults. A license mismatch is a legitimate hard constraint for self-build.

## 5. Final Report Shape (≤ 12 lines of substance)

```text
需求: <one line: goal + top constraints + acceptance>
候选: <owner/repo> <fit %> <维护状态 + 最近实质提交 YYYY-MM-DD> <license> <url>（最多 3 项）
冷门知识: <1-2 doc-missing facts, each with source link>
决策: adopt / fork / build — <one-line evidence>
下一步: <one concrete action>
```

## 6. OODA/OORDA 速查（旧称，已并入 SDLC）

Run the same ACQUIRE/REASON commands, but frame each phase as an OODA stage:

| OODA 阶段 | lyco 阶段 | 命令/产出 |
|-----------|-----------|-----------|
| Observe | ACQUIRE | `gh search repos "TERM"` / `gh api "search/code?q=TERM"` — collect facts, signals, unknowns |
| Orient | REASON | `gh repo view owner/repo` — map patterns, gaps, ≥2 hypotheses |
| Decide | DECIDE | build-vs-buy matrix (section 4) — pick one option with cost + acceptance |
| Act | ACT | `gh repo clone owner/repo` or minimal scaffold — verify with a feedback point |
| Re-observe | VERIFY | compare result vs prediction; decide next round |

Full SDLC prompt template: `resources/sdlc-guidance.md`.
