# Trending AI Repos Tracker

A daily record of which AI repositories are trending on GitHub, with a weekly analysis of **which topics are rising** and **which languages dominate**.

Every morning a GitHub Actions workflow reads the GitHub trending page, looks up each repository's topics, flags the AI-related ones, and appends the day to a CSV. Every Monday the previous week is analyzed and saved as a report with charts. The section below refreshes daily with today's list and the week so far.

## Live view

<!-- TRACKER_START -->
### 🔥 AI repos trending today · 2026-12-18

7 of 11 trending repositories are AI-related.

| # | Repo | Language | ⭐ today | ⭐ total | Topics |
|--:|---|---|--:|--:|---|
| 1 | [openai/plugins](https://github.com/openai/plugins)<br><sub>Star openai / plugins OpenAI Plugins</sub> | JavaScript | 1,248 | 11,645 | – |
| 2 | [mattpocock/skills](https://github.com/mattpocock/skills)<br><sub>Sponsor Star mattpocock / skills Skills for Real Engineers. Straight from my .agents direc…</sub> | Shell | 1,347 | 351,263 | – |
| 3 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)<br><sub>Star shanraisshan / claude-code-best-practice from vibe coding to agentic engineering - pr…</sub> | HTML | 1,265 | 72,882 | `agentic-ai` `agentic-coding` `agentic-engineering` `agentic-workflow` |
| 4 | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)<br><sub>Star google-gemini / gemini-skills Skills for the Gemini API, SDK and model/agent interact…</sub> | Python | 265 | 6,220 | `gemini` `gemini-api` `skills` |
| 9 | [Zaneris/passenger](https://github.com/Zaneris/passenger)<br><sub>Star Zaneris / passenger A free, open-source IDE for C# and .NET on Windows, macOS and Lin…</sub> | C# | 386 | 2,238 | `avalonia` `csharp` `debugger` `dotnet` |
| 10 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)<br><sub>Star BitterSecurity / Decepticon Autonomous Hacking Agent for Red Team</sub> | Python | 1,419 | 19,484 | `agent` `ai` `ai-penetration-testing` `autonomous-exploit-testing` |
| 11 | [obra/superpowers](https://github.com/obra/superpowers)<br><sub>Sponsor Star obra / superpowers An agentic skills framework & software development methodo…</sub> | Shell | 571 | 340,001 | `ai` `brainstorming` `coding` `obra` |

### 📊 This week so far · 2026-W51

#### Summary

- **18** distinct AI repos trended over 4 day(s) (last week: 32)
- AI share of all trending slots: **66%** (-6 pts vs last week)
- Dominant language: **Python** (39% of AI repos)
- Rising topics: `skills` (+1)

#### Languages

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W51-languages-dark.png"><img alt="Languages of trending AI repos" src="charts/2026-W51-languages.png"></picture>

| Language | Repos | Share | Last week |
|---|--:|--:|--:|
| Python | 7 | 39% | 12 |
| TypeScript | 2 | 11% | 8 |
| JavaScript | 2 | 11% | 5 |
| Shell | 2 | 11% | 0 |
| Go | 1 | 6% | 2 |
| Rust | 1 | 6% | 2 |
| Jupyter Notebook | 1 | 6% | 0 |
| HTML | 1 | 6% | 0 |
| C# | 1 | 6% | 0 |

#### Topics

<picture><source media="(prefers-color-scheme: dark)" srcset="charts/2026-W51-topics-dark.png"><img alt="Topic movers" src="charts/2026-W51-topics.png"></picture>

| Topic | Repos this week |
|---|--:|
| `claude-code` | 4 |
| `mcp` | 3 |
| `ai-agents` | 3 |
| `skills` | 3 |
| `claude` | 3 |
| `codex` | 2 |
| `ai-agent` | 2 |
| `cybersecurity` | 2 |
| `pentesting` | 2 |
| `ai-penetration-testing` | 2 |
| `openai` | 2 |
| `chatgpt` | 2 |

#### Most persistent AI repos

| Repo | Language | Days trending | Stars gained | Total stars |
|---|---|--:|--:|--:|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript | 3 | 8,037 | 109,165 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Python | 3 | 5,722 | 19,484 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell | 3 | 3,564 | 351,263 |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript | 3 | 2,100 | 11,645 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript | 2 | 2,494 | 41,092 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | HTML | 2 | 2,018 | 72,882 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Python | 2 | 1,347 | 272,944 |
| [obra/superpowers](https://github.com/obra/superpowers) | Shell | 2 | 1,160 | 340,001 |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | C# | 2 | 909 | 2,238 |
| [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk) | Go | 1 | 773 | 4,782 |

➡️ Last full weekly analysis: [2026-W50](reports/weekly/2026-W50.md) · [all reports](reports/weekly)

_Tracking since 2026-10-01 · 76 day(s) of data · [raw data](data/trending.csv)_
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
