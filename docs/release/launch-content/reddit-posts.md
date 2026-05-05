# Reddit posts

Three independent, audience-tailored posts. **Do not cross-post identical text** — Reddit's spam detection flags it. Pick one per subreddit, or post staggered across days.

**General Reddit etiquette:**
- One post per project per subreddit, ever. Same URL twice across the same sub gets nuked.
- Don't ask for upvotes anywhere (here, Discord, Twitter, Slack). Reddit's algorithm punishes solicited voting harder than HN does.
- Stay near the post for 1-2 hours after submission to answer questions. If you can't, don't post yet.
- Use the subreddit's "Show" / "Project" / "I made this" flair where available.
- "I built this" tag is honest and required by some subreddit rules.

---

## 1) `r/ClaudeAI` — agent workflow angle

**Destination**: <https://www.reddit.com/r/ClaudeAI/submit>

**Best timing**: weekday morning UTC; avoid weekends and US holidays.

**Flair (if available)**: "Built with Claude" / "Resources & Tutorials" / "I made this"

### Title (≤ 300 chars)

```
I built an MCP server that gives Claude Code the full 2Captcha API — 43 tools, async, all 31 captcha types
```

### Body

```
Hey r/ClaudeAI 👋

I've been using Claude Code for browser automation tasks and kept hitting captcha walls — reCAPTCHA, hCaptcha, Cloudflare Turnstile. The official 2captcha/mcp-captcha-solver repo exists but it's a Selenium-coupled demo with one captcha type (reCAPTCHA v2) and a synchronous client that blocks the MCP request slot for 60-120 seconds while solving.

So I built `twocaptcha-mcp` — a focused MCP wrapper around the full 2Captcha API surface. It does one thing: expose every captcha-solving primitive 2Captcha supports as an MCP tool, asynchronously, with no browser dependency.

**What's in it**

- 31 captcha-solver tools — reCAPTCHA v2 / v3 / Enterprise, hCaptcha, Cloudflare Turnstile (incl. CF Challenge), FunCaptcha, GeeTest v3 / v4, image / text / audio / grid / canvas / coordinates / rotate, plus DataDome, CaptchaFox, Lemin, MTCaptcha, FriendlyCaptcha, CutCaptcha, Amazon WAF, Tencent, Yandex Smart, and 6 more.
- Account management — balance, report_good, report_bad, get_result, send_raw (escape hatch for any SDK method).
- Pingback CRUD — register / list / delete callback URLs on your 2Captcha account.
- Optional webhook receiver — for long-running solves (reCAPTCHA v3 up to 600 s) it flips into pingback mode so 2Captcha POSTs the result and your MCP slot stays free for other tool calls.
- One composite `solve_and_wait_pingback` — fire a captcha + wait on the local SQLite store without blocking.

Built on the official `2captcha-python` `AsyncTwoCaptcha` SDK, so when 2Captcha adds a new captcha type the MCP layer picks it up the moment the SDK does.

**Engineering**

- pydantic v2 strict schemas (every captcha family has its own request type with `extra="forbid"`)
- mypy --strict clean across 51 source files
- 157 unit tests, 93.37 % branch coverage
- CI matrix Python 3.11–3.13 × {Ubuntu, Windows}
- MIT licensed, on PyPI

**Install**

```
pip install twocaptcha-mcp
claude mcp add 2captcha -e 2Captcha_API_KEY=your_key -- python -m twocaptcha_mcp
```

Then ask Claude something like *"Use twocaptcha_balance to check my account."* and you're off.

GitHub: https://github.com/aruxojuyu665/2Captcha-MCP
PyPI: https://pypi.org/project/twocaptcha-mcp/

I'm particularly interested in feedback on the schema design for the 31 solver families — every captcha type has slightly different required arguments and proxy semantics, and pydantic's the only thing keeping it clean. Also curious if anyone wants captcha types beyond what 2Captcha covers (Anti-Captcha / CapMonster / etc.) — the architecture would let me add another provider as a sibling SolverClient pretty cleanly.
```

---

## 2) `r/Python` — engineering angle

**Destination**: <https://www.reddit.com/r/Python/submit>

**Best timing**: weekday morning UTC. r/Python's culture is engineering-first, weekend posts here also work.

**Flair**: "Showcase" (mandatory in r/Python — posts without it get auto-removed)

### Title (≤ 300 chars)

```
Showcase: twocaptcha-mcp — async Python MCP server (mypy --strict, 93% branch coverage, pydantic v2 schemas)
```

### Body

> r/Python requires a "What My Project Does", "Target Audience", and "Comparison" section (Rule 7). Don't skip these — bot will remove the post.

```
**What My Project Does**

`twocaptcha-mcp` is a Model Context Protocol server that exposes the full 2Captcha HTTP API as 43 stdio MCP tools — 31 captcha solvers (reCAPTCHA v2/v3/Enterprise, hCaptcha, Cloudflare Turnstile, FunCaptcha, GeeTest, plus 25 more), 5 management tools, 3 pingback CRUD tools, 3 webhook event-store tools, and 1 composite non-blocking solve-and-wait. It's a thin async layer over the official `2captcha-python` `AsyncTwoCaptcha` SDK with strict pydantic v2 schemas at the MCP boundary.

**Target Audience**

Production. The package is on PyPI, mypy --strict clean across 51 source files, 93.37 % branch coverage, CI matrix Python 3.11–3.13 × {Ubuntu, Windows}, OIDC publish via PyPI Trusted Publishers, listed in the official MCP Registry. Built for anyone running an MCP-aware AI agent (Claude Code, Continue, Cursor) that needs captcha-solving as a primitive without coupling to a specific browser-automation stack.

**Comparison**

The closest existing project is the official `2captcha/mcp-captcha-solver` demo. The two have different scopes:

- That repo is a Selenium-coupled walkthrough: one MCP server that opens a Chrome session, navigates a page, finds the sitekey, solves reCAPTCHA v2 synchronously, injects the token back into the DOM. It's a good "see how an agent could use captcha solving end-to-end" demo. Single captcha type, sync client (blocks event loop for ~60-120 s per solve), no PyPI distribution, no test suite.
- This project is a browser-agnostic primitive: 31 captcha types, async client, optional pingback webhook for non-blocking long solves, composite tool for the common "fire and wait" pattern. Bring-your-own browser automation MCP (Playwright-MCP, Puppeteer-MCP, etc.) — they pair naturally.

**Engineering bits the r/Python audience might find interesting**

- Every captcha family has its own pydantic v2 schema with `extra="forbid"`. Adding a new captcha type is exactly: write a `<Family>Request` schema with a `to_sdk_call_kwargs()` method, write a 5-line `@captcha_tool` handler, bump the snapshot test count. ~50 lines per family, no plumbing.
- The `SolverClient` is a single dependency-inversion boundary between the MCP layer and the SDK. SDK exceptions get mapped to four internal `CaptchaError` subclasses with a typed enum of error codes. The webhook receiver is a separate Starlette app with constant-time secret validation and a SQLite WAL-mode event store, idempotent on `captcha_id` PRIMARY KEY.
- Per-method async sliding-window rate limiter that auto-backs-off when the API returns ERROR_NO_SLOT_AVAILABLE.
- Live tests are gated behind `pytest -m live --run-live` so CI doesn't burn captcha credits, but the snapshot test pins all 35 public SDK methods so an upstream rename gets caught immediately.

**Links**

GitHub: https://github.com/aruxojuyu665/2Captcha-MCP
PyPI: https://pypi.org/project/twocaptcha-mcp/

MIT, no telemetry, contributions welcome — `CONTRIBUTING.md` describes the 5-step recipe for adding a captcha family. Particularly interested in feedback on schema ergonomics for proxy-required captcha types (DataDome / CaptchaFox / VKCaptcha) where the proxy + user_agent are mandatory at the SDK layer.
```

---

## 3) `r/LocalLLaMA` — local-agent angle

**Destination**: <https://www.reddit.com/r/LocalLLaMA/submit>

**Best timing**: weekday afternoon UTC (mixed audience, peaks during US/EU overlap). Weekends acceptable here.

**Flair**: "Resources" / "Tutorial | Guide" / "New Model" — pick the most fitting (no perfect match for "I built a tool"; "Resources" is closest).

### Title (≤ 300 chars)

```
twocaptcha-mcp — full 2Captcha API as a local MCP server, works with any MCP client (43 tools, async, MIT)
```

### Body

```
For anyone running local-agent setups that bump into captcha walls: I published an MCP server that exposes the entire 2Captcha API as MCP tools.

**Why this matters for local-agent workflows**

Most agent frameworks now speak MCP — Claude Code, Continue, Cursor, plus Cline, Aider via plugins. If your local LLM agent needs to bypass a captcha during a scrape, login flow, or onboarding test, you can wire `twocaptcha-mcp` as a stdio MCP server and the agent gets `twocaptcha_solve_recaptcha`, `twocaptcha_solve_turnstile`, `twocaptcha_solve_hcaptcha`, etc. as native tool calls.

**Scope**

- 31 captcha types: reCAPTCHA v2/v3/Enterprise, hCaptcha, Cloudflare Turnstile (incl. CF Challenge), FunCaptcha, GeeTest v3/v4, image/text/audio/grid/canvas/coordinates/rotate, DataDome, CaptchaFox, Lemin, MTCaptcha, FriendlyCaptcha, CutCaptcha, Amazon WAF, Tencent, ATB, Prosopo, Temu, Altcha, CyberSiARA, Yandex Smart, KeyCaptcha, Capy, VKCaptcha
- Account management, pingback CRUD, optional webhook receiver for long async solves, composite non-blocking solve-and-wait
- BYO browser — no Selenium/Playwright dependency. Pair with a Playwright-MCP or Puppeteer-MCP for the "find the sitekey on the page" half.

**Why not the official 2captcha repo**

There's an official `2captcha/mcp-captcha-solver` demo. Different scope: it's a one-captcha (reCAPTCHA v2) Selenium-coupled tutorial with a sync client that blocks the MCP request slot for 60-120 s per solve. Useful as a tutorial. Less useful if you want production-grade async, multiple captcha types, or non-blocking pingback mode.

**Stack**

Python 3.11+ async, pydantic v2, httpx, official `2captcha-python` SDK underneath. mypy --strict, 93 % branch coverage, MIT, on PyPI, listed in the official MCP Registry.

**Install**

```
pip install twocaptcha-mcp
```

Add to `claude_desktop_config.json` / Continue / Cursor / your local MCP-client config:

```json
{
  "mcpServers": {
    "2captcha": {
      "command": "python",
      "args": ["-m", "twocaptcha_mcp"],
      "env": { "2Captcha_API_KEY": "your_key_here" }
    }
  }
}
```

GitHub: https://github.com/aruxojuyu665/2Captcha-MCP
PyPI:   https://pypi.org/project/twocaptcha-mcp/

Real-world question for the sub: are local agents (vs cloud Claude / GPT) actually getting blocked by captcha enough that this is useful? My intuition is yes for any scrape-then-verify workflow, but I'd love data points on what kinds of sites people are actually running into walls on.
```

---

## What NOT to do

- **Do not post all three on the same day.** Reddit's anti-spam heuristic catches "same author, same product, multiple subreddits, same hour". Stagger by 24-48 hours.
- **Do not paste the same body verbatim.** Each post above has a different angle, hook, and ending question. Keep them different even if you edit further.
- **Do not link the awesome-mcp PR or HN post in these.** Cross-promo signals "marketing campaign" and gets reported.
- **Do not respond to early downvotes by editing the title.** Reddit's algorithm uses early-vote velocity to rank — editing breaks engagement and re-flags the post for moderation.
- **Do not delete a post that underperforms.** It just looks bad. Leave it; people still find these via Google search later.
