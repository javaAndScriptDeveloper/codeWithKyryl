---
layout: post
published: false
sitemap: false
shadow: true
title: "Caveman, graphify, Serena: do token savers cut Claude Code cost? A 90-run benchmark"
date: 2026-12-15
tags: [claude-code, llm, ai-agents, benchmark]
excerpt: "I tried caveman, graphify and Serena to cut my Claude Code bill. Then I measured them: 6 production-style tasks on Spring, NestJS and Django codebases, 5 setups, 3 repeats, every transcript published. Only one tool saved money, and not the one I expected."
description: "Do caveman, graphify and Serena reduce Claude Code token cost? A reproducible 90-run benchmark on Spring, NestJS and Saleor with Sonnet 5.5."
tech_icon: "fas fa-coins"
faq:
  - question: "Does Serena MCP reduce Claude Code token usage?"
    answer: "Not on short, well-scoped tasks. In this benchmark (Claude Code 2.1.346, claude-sonnet-5-5, Serena 2.1.1.dev0, 18 runs per setup) the Serena setup cost about **31% more** than plain Claude Code per full pass over six tasks, with the same success rate. Its symbol-level tools replaced Bash/grep calls, but the extra MCP instructions and tool results outweighed the savings."
  - question: "Does the caveman proxy save tokens?"
    answer: "On read-heavy work, yes. `caveman claude` from `@caveman-ai/cli` 5.1.0 compresses input such as logs and tool output before each model call. On the three investigation tasks it cut cost by roughly **half** versus baseline. On feature tasks it cost more, because the agent took more turns. Overall it was the only setup cheaper than baseline: about 11% on the median full pass."
  - question: "Does the caveman output-style skill save money?"
    answer: "No. Terse answers shrink output tokens, but output is a small share of an agent session's cost; input and cache reads dominate. The caveman skill setup cost about 30% more than baseline in this benchmark."
  - question: "Does graphify reduce Claude Code cost?"
    answer: "Roughly break-even. The graphify setup (graphifyy 0.9.130, code graph + project skill + PreToolUse hook) was about 10% more expensive than baseline on the median pass, cheaper on some tasks and more expensive on others. Variance between repeats was larger than the effect."
  - question: "How can I reproduce this benchmark?"
    answer: "Clone the companion repo, run `./setup.sh` to fetch the three codebases at pinned commits, install the tools at the listed versions, then run `python -m bench.run --repeat 1` and `python -m bench.analyze`. Every arm runs in its own empty `CLAUDE_CONFIG_DIR`. Full transcripts, diffs and grader logs of all 90 runs are committed in `results/raw/`."
---

My Claude Code bill was growing faster than my output, so I did what everyone does: installed the tools that promise to fix it. Caveman to make the model talk less. graphify to give it a code graph instead of grep. Serena to give it a real language server. After a few weeks my gut said Serena was the one that helped. Gut is not data, so I built a benchmark to prove it before writing this article. It did not prove it.

Code and all raw results: [github.com/javaAndScriptDeveloper/tokenReductionTechniques](https://github.com/javaAndScriptDeveloper/tokenReductionTechniques)

<div class="post-tldr" markdown="1">
<p class="post-tldr-title">TL;DR</p>

- 90 headless Claude Code runs: **6 tasks × 5 setups × 3 repeats**, on Spring Petclinic microservices, a NestJS boilerplate and Saleor (Django). Model `claude-sonnet-5-5`, Claude Code 2.1.346.
- All five setups solved the tasks equally well (mean score 0.99). The difference is only cost.
- **caveman proxy** (input compression) was the only saver: **−11%** on the median full pass, about **−50%** on read-heavy investigation tasks, but more expensive on feature tasks.
- **graphify +10%**, **caveman output skill +30%**, **Serena +31%**.
- Variance is large: the same baseline pass cost $1.13 one time and $1.70 another. Three repeats are enough to see the big effects, not the small ones.
</div>

## What was measured

Five setups ("arms"), each running the same prompts:

| arm | what it is | how it tries to save tokens |
|---|---|---|
| `baseline` | plain Claude Code | nothing |
| `caveman-skill` | [caveman](https://github.com/JuliusBrussee/caveman) rules loaded as the user `CLAUDE.md` | terse **output** |
| `caveman-proxy` | `caveman claude` from [`@caveman-ai/cli`](https://www.npmjs.com/package/@caveman-ai/cli) 5.1.0 | local proxy compresses **input** (logs, tool output) before each model call |
| `graphify` | [graphify](https://github.com/safishamsi/graphify) code graph + project skill + PreToolUse hook | navigate by graph instead of reading files |
| `serena` | [Serena](https://github.com/oraios/serena) MCP server on jdtls / typescript-language-server / pyright | symbol-level reads and edits instead of whole files |

Exact versions, recorded in every result file:

| component | version |
|---|---|
| Claude Code | 2.1.346 |
| model | `claude-sonnet-5-5` (`--model sonnet`) |
| caveman CLI | 5.1.0 |
| graphify (`graphifyy`) | 0.9.130 |
| Serena | 2.1.1.dev0 |
| runs executed | 2026-12-14, 15:36–21:15 (UTC+2) |

Cost is `total_cost_usd` from Claude Code's JSON output. I ran on a Claude subscription, so this is the API list-price equivalent, not what I paid. It is still the right number for comparing setups: it weighs input, output, cache writes and cache reads the way the API bills them.

## The codebases and tasks

Toy repos flatter every tool, so I picked real projects of different sizes and pinned the commits:

| id | project | commit | size |
|---|---|---|---|
| java-spring | [spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | `13ada3c` | ~70 Java files, 8 services |
| node-nest | [brocoders/nestjs-boilerplate](https://github.com/brocoders/nestjs-boilerplate) | `9620f15` | ~160 TS files |
| python-django | [saleor/saleor](https://github.com/saleor/saleor) | `7131a97` | ~4,400 Python files |

Each codebase got two tickets of the kind I get at work:

- **Feature**: paginated `GET /owners/search` with a last-name filter (Spring); list and revoke your own sessions (NestJS); a `customerNote` filter on `orders(where:)` (Saleor GraphQL). Graded by a **hidden acceptance test** copied in after the session and run with the project's own test command. Score 0 or 1.
- **Investigation**: trace the owner-details request through gateway, customers and visits services, including the circuit breaker (Spring); trace refresh-token rotation (NestJS); trace `checkoutComplete` and where payment vs order creation happens (Saleor). Graded by the fraction of required symbols named in the answer.

The agent sees only `prompt.md`. The hidden tests are stripped from its working copy, and I checked that each grader fails on the untouched code and passes on a reference solution.

## How a run works

Every run is one headless session:

```bash
claude -p "$(cat prompt.md)" \
  --output-format stream-json --verbose \
  --model sonnet \
  --permission-mode bypassPermissions \
  --max-turns 80 \
  --strict-mcp-config [--mcp-config arms/serena/mcp.json]
```

Three details make the comparison fair:

1. **Clean config per arm.** My own `~/.claude` has plugins, hooks and a `CLAUDE.md`. All of that would leak into the baseline. Each arm gets its own empty `CLAUDE_CONFIG_DIR` with only the OAuth credentials symlinked in, plus that arm's setup and nothing else.
2. **Clean tree per run.** Each arm works in its own copy of the repo, reset with `git reset --hard && git clean -fd` before and after each run.
3. **Setup cost is not run cost.** Building the graphify graph and warming the Serena index happen once in a prepare step, the way you would do it on a real project, and are not counted.

The run order is shuffled per repeat with a fixed seed, so a busy hour on the API does not line up with one arm.

## Results

Total cost of one full pass (all 6 tasks), per repeat:

| arm | r1 | r2 | r3 | median | vs baseline |
|---|---|---|---|---|---|
| caveman-proxy | $1.07 | $1.00 | $1.10 | **$1.07** | **−11%** |
| baseline | $1.70 | $1.13 | $1.20 | $1.20 | 0% |
| graphify | $1.71 | $1.22 | $1.33 | $1.33 | +10% |
| caveman-skill | $1.65 | $1.56 | $1.40 | $1.56 | +30% |
| serena | $1.82 | $1.56 | $1.57 | $1.57 | +31% |

Mean score was 0.99 for every arm. Nobody bought quality with the extra tokens. All misses were in the Spring investigation task.

Split by task type, summed over all three repeats:

| arm | feature tasks | investigation tasks |
|---|---|---|
| baseline | $1.82 | $2.21 |
| graphify | $1.93 | $2.34 |
| caveman-proxy | $2.08 | **$1.10** |
| caveman-skill | $2.08 | $2.53 |
| serena | $2.22 | $2.73 |

Per-task medians with tokens and turns are in [`results/summary.md`](https://github.com/javaAndScriptDeveloper/tokenReductionTechniques/blob/master/results/summary.md).

## Why did Serena cost more?

Serena was used. In the transcripts the Serena arm made 110 `mcp__serena__serena_repl` calls and only 18 Bash calls, against 104 Bash calls for baseline. The agent did exactly what Serena wants: asked for symbols instead of reading files.

It did not pay off for three reasons visible in the data:

- **Fixed overhead per session.** MCP tool definitions and Serena's `initial_instructions` go into context in every session. On a task that baseline finishes in 5 turns, that overhead is a large share of the bill.
- **More turns.** Serena runs took a median of 7–14 turns where baseline took 5–11. Each turn re-reads the cached context, and cache reads add up.
- **Grep is already cheap.** On a 70-file Spring project, `grep -rn` plus reading two files gets the answer. A language server shines when text search lies: overloaded names, deep inheritance, huge files. These tasks did not need that.

So my gut was not wrong about Serena feeling better in long interactive sessions on a big Java monolith. This benchmark does not cover that. What it does show is that Serena is not a general cost saver, and on short scoped tickets it is a cost.

## Why did the caveman output skill not help?

It made the answers shorter, just not the bill. In an agent session the expensive part is **input**: the system prompt, tool results and cache reads repeated on every turn. Output tokens are a few percent of the total. The caveman rules also add their own text to every request, and on the NestJS feature task the skill arm wrote more code and took more turns, which cost +128% there.

## Why did the caveman proxy win only on investigations?

The proxy compresses what goes **into** the model: long tool output, logs, repeated file content. Investigations are mostly that: read, read, read, then one answer. That is where it cut cost by about half on all three codebases.

On feature tasks it lost: the median run took 11–14 turns against 5–7 for baseline. My reading of the transcripts is that compressed output sometimes left the agent without the detail it needed (a test failure, a compiler message), so it ran the command again. Treat that explanation as a hypothesis, not a measured fact; the diffs and transcripts are in the repo if you want to check it.

## How to reproduce it

You need Claude Code (logged in), JDK 21, Node 22+, `uv` and Docker. Clone the repo, then:

```bash
./setup.sh                                   # clone the 3 codebases at the pinned commits
(cd workspace/java-spring/base && ./mvnw -q -pl spring-petclinic-customers-service -am test)
(cd workspace/node-nest/base && npm ci)
(cd workspace/python-django/base && UV_PROJECT_ENVIRONMENT=../venv uvx --from 'uv>=0.13.5' uv sync --python 3.12 --frozen)
docker run -d --name trt-saleor-pg -e POSTGRES_USER=saleor -e POSTGRES_PASSWORD=saleor -p 55432:5432 postgres:17-alpine

npm i -g @caveman-ai/cli@5.1.0 && caveman setup --install   # binaries only
uv tool install graphifyy==0.9.130
uv tool install git+https://github.com/oraios/serena

uv run --no-project python -m bench.run --repeat 0 --prepare-only --parallel 6
uv run --no-project python -m bench.run --repeat 1    # then --repeat 2, --repeat 3
uv run --no-project python -m bench.analyze           # results/summary.md
```

Pin the model with `BENCH_MODEL=claude-sonnet-5-5` to get the same model I used; the default alias `sonnet` will move to newer models over time. Use the same Claude Code version (`npm i -g @anthropic-ai/claude-code@2.1.346`) if you want to compare numbers directly, since system prompts and tools change between releases.

Run `caveman setup --install`, not plain `caveman setup`. The full setup rewrites `~/.claude/settings.json` and other agent configs, which would contaminate the other arms.

The runner is resumable. If you hit a usage limit mid-run it stops, discards the broken run and picks up where it left off next time.

## Limits of this benchmark

- **n = 3 per task and arm.** The baseline pass ranged from $1.13 to $1.70. Effects under ~15% are within noise; I would not trust the graphify result either way.
- **Short tasks.** 5–14 turns each. Long interactive sessions, where context grows for an hour, may behave differently, and that is exactly where tools like Serena claim their wins.
- **One model.** Everything ran on Sonnet 5.5. Opus or Haiku price tokens differently and may use tools differently.
- **Investigation scoring is a checklist.** It checks that the right symbols are named, not that the explanation is correct. I read the answers; you can too, they are in `results/raw/`.
- **Tools move fast.** Every version above will be outdated in a month. That is why the harness exists: rerun it.

## Wrap-up

If you want a cheaper Claude Code bill today, the lever that moved was **input**, not output and not smarter navigation: compress what the agent reads, and keep tasks scoped so sessions stay short. Everything else I installed made my runs a little more expensive while feeling more sophisticated.

Which tool do you trust to save tokens, and have you measured it on your own repo?
