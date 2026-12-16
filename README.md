# Trending AI Repos Tracker

A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising** and **which languages dominate**.

Every morning a GitHub Actions workflow reads the GitHub trending page, looks up each repository's topics, flags the AI-related ones, and appends the day to a CSV. Every Monday the previous week is analyzed and saved as a report with charts. The section below refreshes daily with today's list and the week so far.

## Live view

<!-- TRACKER_START -->
### 🔥 AI repos trending today · 2026-12-16

7 of 11 trending repositories are AI-related.

| # | Repo | Language | ⭐ today | ⭐ total | Topics |
|--:|---|---|--:|--:|---|
| 1 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)<br><sub>Star BitterSecurity / Decepticon Autonomous Hacking Agent for Red Team</sub> | Python | 1,689 | 15,752 | `agent` `ai` `ai-penetration-testing` `autonomous-exploit-testing` |
| 2 | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)<br><sub>Star heygen-com / hyperframes Open-source AI video editor: edit your own footage, or creat…</sub> | TypeScript | 3,188 | 106,513 | `agent-skills` `ai` `ai-agents` `ai-video` |
| 3 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)<br><sub>Star NousResearch / hermes-agent The agent that grows with you</sub> | Python | 671 | 272,944 | `ai` `ai-agent` `ai-agents` `anthropic` |
| 6 | [obra/superpowers](https://github.com/obra/superpowers)<br><sub>Sponsor Star obra / superpowers An agentic skills framework & software development methodo…</sub> | Shell | 589 | 338,441 | `ai` `brainstorming` `coding` `obra` |
| 7 | [mksglu/context-mode](https://github.com/mksglu/context-mode)<br><sub>Sponsor Star mksglu / context-mode Free, local plugin that keeps tool output out of your c…</sub> | JavaScript | 970 | 41,092 | `antigravity` `claude` `claude-code` `claude-code-hooks` |
| 9 | [mattpocock/skills](https://github.com/mattpocock/skills)<br><sub>Sponsor Star mattpocock / skills Skills for Real Engineers. Straight from my .agents direc…</sub> | Shell | 904 | 348,157 | – |
| 11 | [openai/plugins](https://github.com/openai/plugins)<br><sub>Star openai / plugins OpenAI Plugins</sub> | JavaScript | 232 | 9,115 | – |

### 📊 This week so far · 2026-W51

#### Summary

- **13** distinct AI repos trended over 2 day(s) (last week: 32)
- AI share of all trending slots: **67%** (-5 pts vs last week)
- Dominant language: **Python** (31% of AI repos)

#### Languages

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W51-languages-dark.png"><img alt="Languages of trending AI repos" src="charts/2026-W51-languages.png"></picture>

| Language | Repos | Share | Last week |
|---|--:|--:|--:|
| Python | 4 | 31% | 12 |
| TypeScript | 2 | 15% | 8 |
| JavaScript | 2 | 15% | 5 |
| Shell | 2 | 15% | 0 |
| Go | 1 | 8% | 2 |
| Rust | 1 | 8% | 2 |
| Jupyter Notebook | 1 | 8% | 0 |

#### Topics

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W51-topics-dark.png"><img alt="Topic movers" src="charts/2026-W51-topics.png"></picture>

| Topic | Repos this week |
|---|--:|
| `claude-code` | 3 |
| `ai-agents` | 2 |
| `mcp` | 2 |
| `claude` | 2 |
| `codex` | 2 |
| `skills` | 2 |
| `ai-agent` | 2 |
| `pentesting` | 2 |
| `cybersecurity` | 2 |
| `ai-penetration-testing` | 2 |
| `chatgpt` | 2 |
| `openai` | 2 |

#### Most persistent AI repos

| Repo | Language | Days trending | Stars gained | Total stars |
|---|---|--:|--:|--:|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | 2 | 5,919 | 106,513 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | 2 | 2,494 | 41,092 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 2 | 1,347 | 272,944 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 1 | 1,689 | 15,752 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 1 | 904 | 348,157 |
| [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) | Go | 1 | 773 | 4,782 |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | TypeScript | 1 | 672 | 53,915 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 1 | 589 | 338,441 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | Rust | 1 | 553 | 40,641 |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Python | 1 | 500 | 79,830 |

➡️ Last full weekly analysis: [2026-W50](reports/weekly/2026-W50.md) · [all reports](reports/weekly)

_Tracking since 2026-10-01 · 74 day(s) of data · [raw data](data/trending.csv)_
<!-- TRACKER_END -->

## How it works

```
github.com/trending ──► GitHub API (topics, license, created) ──► AI classifier ──► data/trending.csv
                                                                                        │
                                              reports/weekly/YYYY-Www.md + charts ◄─────┘
```

1. **Collect.** Reads the daily [GitHub trending](https://github.com/trending) list (all languages) and records rank, stars, stars gained today, and language for every repository.
2. **Enrich.** Fetches each repository's topics, creation date and license from the GitHub REST API.
3. **Classify.** A repo counts as AI if it carries an AI topic (`llm`, `ai-agents`, `rag`, `mcp`, `computer-vision`, ...) or its name and description match AI keywords. All trending repos are stored, so the AI share of trending can be measured too.
4. **Analyze weekly.** For each finished ISO week (Monday–Sunday):
   - **Languages**: distinct AI repos per primary language, with last week for comparison
   - **Topics**: repos per topic, plus *movers* (biggest gains and drops vs last week) and topics that are new this week. Generic tags like `ai` or `python` are left out, so the movement shows what people are actually building.
   - **Most persistent repos**: AI repos that stayed on the trending list the most days, with stars gained
5. **Fallback.** If GitHub changes the trending page and it can no longer be parsed, the run falls back to the official Search API (new repos with AI topics gaining stars fast) and marks those rows as `search-fallback`, so a day is never empty.

## Data

`data/trending.csv`, one row per repository per day:

| Column | Meaning |
|--------|---------|
| `date`, `rank` | Day (WIB) and position on the trending list |
| `repo` | `owner/name` |
| `description`, `language`, `topics`, `license`, `created_at` | Repository metadata |
| `stars`, `forks`, `stars_today` | Totals and stars gained that day |
| `is_ai` | `1` if classified as AI-related |
| `source` | `trending` or `search-fallback` |

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/arielshakaramiro/trending-ai-repos/main/data/trending.csv")
ai = df[df.is_ai == 1]
ai.groupby("language").repo.nunique().sort_values(ascending=False).head(10)
```

## Setup

1. Push this repository to GitHub. No secrets are needed: the workflow uses the built-in `GITHUB_TOKEN` for API calls.
2. **Actions → Daily Trending Snapshot → Run workflow** for the first run.

The first full weekly report appears on the Monday after the first complete week of data. Until then, the live view above shows the week-to-date analysis.

## Run locally

```bash
pip install -r requirements.txt
export GITHUB_TOKEN=ghp_...   # optional, raises the API rate limit
python tracker.py
```

## Customize

`config.json`:

- `ai_topics` / `ai_keywords`: what counts as AI
- `generic_topics`: tags ignored in topic analysis
- `trending_pages`: `[""]` is the all-languages list. Adding e.g. `"python"` also reads that language's list, which finds more repos but skews the language analysis toward the languages you add.
- `since`: `daily`, `weekly` or `monthly`

## License

MIT. Repository data comes from GitHub; each listed project keeps its own license.
