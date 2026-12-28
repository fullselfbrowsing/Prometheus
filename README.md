<div align="center">

<img src="assets/prometheus-icon.svg" alt="Prometheus icon" width="112" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prometheus-wordmark.svg" />
  <img src="assets/prometheus-wordmark-light.svg" alt="Prometheus" width="300" />
</picture>

**The agent native desktop browser. Rest in pieces. 266 of them.**

*Zero vision. Zero guessing. Zero releases.*

![Status](https://img.shields.io/badge/status-dead_as_fuck-B00020?style=for-the-badge)
![Releases](https://img.shields.io/badge/releases-0-555555?style=for-the-badge)
[![Powered by FSB](https://img.shields.io/badge/Prometheus-Powered_by_FSB-090909?style=for-the-badge)](https://github.com/fullselfbrowsing/FSB)
![Chromium](https://img.shields.io/badge/Chromium-151-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-F5C518?style=for-the-badge)](LICENSE)

[Why I Built This](#why-i-built-this) · [Why I Stopped](#why-i-stopped) · [The Autopsy](#the-autopsy) · [What Is Left](#what-is-left) · [How It Worked](#how-it-worked) · [Build It Anyway](#you-want-to-build-it-anyway) · [License](#license)

</div>

> [!CAUTION]
> **This project is dead and I am the one who killed it.** No updates, no fixes, no support, no "any news?" issues. Go use **[FSB](https://github.com/fullselfbrowsing/FSB)** instead. That one works, and I actually give a shit about it.
>
> **Do not use this as your real browser, you maniac.** It is stuck on a Chromium build from June 2026 and will never see another security patch. Log into your bank with this and you deserve whatever happens.

---

## Why I Built This

While I have been developing FSB, there were a lot of issues with Chrome's policies and inability to access non web pages and JavaScript execution. At a point I was like, fuck it. I'm gonna do it myself, I'm gonna solve everything and create a fucking browser.

And that's what this is.

## Why I Stopped

So I created a fucking browser. Then I looked up, and every idiot with a laptop and an API key was creating a fucking browser.

There are more AI first browsers now than people who asked for one. Most of them got vibe coded over a weekend and are just Chrome in a fake moustache with a chat box glued on. I can say that because I was busy gluing one on too.

Meanwhile the models got so good that they drive the browser you already have just fine. I was building a whole car because I did not like the cup holder.

So, fuck it, again. I would rather keep working on [FSB](https://github.com/fullselfbrowsing/FSB), keep improving what I have got, and do what I can.

The first Prometheus stole fire and got his liver eaten by an eagle every day for eternity. I compiled Chromium. Honestly, the eagle sounds nice.

And that's what this was.

---

## The Autopsy

v1 was declared done at 1:05 PM on June 17, 2026. At 1:21 PM I started over on Chromium. It lived for sixteen minutes.

| What | How it went |
|------|-------------|
| v1 on Falkon | Done, for sixteen minutes. The body is on the [`falkon-master`](https://github.com/fullselfbrowsing/Prometheus/tree/falkon-master) branch. |
| v2 on Chromium, phases 11 to 21 | Annoyingly, it works, at least according to its own tests. |
| Phase 22, extensions | The code is in. The full test run has not passed since I "fixed" it. |
| Phase 23, security hardening | Never started. Read the bank thing again. |
| Phase 24, release | lol |

And the damage:

| Number | What it is |
|-------:|------------|
| 108,007 | Lines added to Chromium, as if it needed more |
| 600,000+ | Words of planning. That is longer than War and Peace, and War and Peace shipped. |
| 2,993 | Lines in one bash script that checks one phase. The MCP bridge has less source code than that. |
| 22 | MCP tools, out of 90, whose only job is to tell your agent no |
| 2 | Stars. To both of you: I am so sorry. |
| 0 | Releases |

---

## What Is Left

| Path | What lives here |
|------|-----------------|
| `.planning/phases/*/patches/` | All 266 patches, phases 13 to 22, in order. This is the browser. |
| [`tools/prometheus-mcp/`](tools/prometheus-mcp) | The MCP bridge. Node 20, no dependencies, 85 passing tests, nobody to talk to. |
| [`.planning/`](.planning) | The 600,000 words. Requirements, plans, reviews and research. Bring snacks. |
| [`.planning/chromium/`](.planning/chromium) | Build notes and check scripts. |
| [`assets/`](assets) | The logos. They were good logos. |
| [`falkon-master`](https://github.com/fullselfbrowsing/Prometheus/tree/falkon-master) branch | The full v1 source, on Falkon and QtWebEngine. |

---

## How It Worked

It was actually pretty clever, which makes this worse.

Chrome will not let an extension touch Chrome's own pages. So I put the agent layer inside the browser itself, where there was nobody left to say no. The dream was agents running the whole browser. What they got was tabs, web pages and Prometheus's own panels.

It read pages as structure (DOM, ARIA, forms) instead of screenshots, then checked what changed after every action.

```mermaid
graph LR
    subgraph Clients["MCP clients"]
        CC["Claude Code, Cursor, VS Code, Codex"]
    end
    subgraph Bridge["Prometheus stdio bridge"]
        MJS["prometheus-mcp.mjs"]
    end
    subgraph Native["Prometheus browser process"]
        GATE["authenticated 127.0.0.1 gateway"]
        SESS["profile session + tab ownership"]
        ROUTER["closed native command service"]
        WEB["Web page adapter"]
        INT["Browser surface adapter"]
    end

    CC --> MJS
    MJS --> GATE
    GATE --> SESS
    SESS --> ROUTER
    ROUTER --> WEB
    ROUTER --> INT
```

* **Sessions came from the browser.** Clients never picked their own identity, profile or permissions. The gateway listened on loopback only, and every call needed a token that lived in a file only you could read.
* **Agents owned their tabs.** Several agents could share one browser. Touch a tab that belonged to another one and you got a typed error, not a mess.
* **Secrets stayed native.** Provider keys and vault values never crossed MCP. An agent could ask to use a card, and you had to say yes each time.
* **Every action got checked.** Act, wait, verify, then report what changed. Audit records kept metadata only, never page content.

The bridge knew 90 tool names: 54 native, 12 aliases, 22 that politely refuse and 2 that were removed.

| Group | Native tools |
|-------|--------------|
| Tabs and navigation | `list_tabs`, `open_tab`, `navigate`, `reload`, `go_back`, `go_forward`, `close_tab` |
| Reading | `read_page`, `get_text`, `get_attribute`, `get_dom_snapshot`, `get_page_snapshot` |
| Page actions | `execute_js`, `click`, `type_text`, `press_key`, `scroll`, `hover`, `select_option`, `clear` |
| Tasks and logs | `run_task`, `stop_task`, `get_task_status`, `list_tasks`, `get_session_detail`, `list_sessions`, `action_history`, `get_logs`, `runtime_diagnostics` |
| Providers | `get_provider_config`, `list_providers`, `discover_models`, `set_provider_config` |
| Memory and site guides | `save_memory`, `list_memory`, `search_memory`, `get_memory_stats`, `save_site_guide`, `list_site_guides`, `get_site_guide` |
| Vault | `create_vault_entry`, `list_vault_entries`, `list_credentials`, `fill_credential`, `list_payment_methods`, `use_payment_method`, `vault_autofill` |
| Supervision | `create_supervision_pairing`, `start_supervision_session`, `get_supervision_snapshot`, `get_supervision_diff`, `end_supervision_session` |
| Browser and health | `open_internal_surface`, `diagnostics` |

---

## You Want to Build It Anyway?

Seriously? Fine. You need an Apple silicon Mac, full Xcode, 100 GB of free disk, [depot_tools](https://chromium.googlesource.com/chromium/tools/depot_tools.git) and no plans this weekend.

```sh
# 1. Get Chromium, then go back to June 2026, when I still had hope
fetch --no-history chromium
cd src
git fetch --depth 1 origin 0e8499df5172f55d0d29e2b92ef7e6a704529578
git checkout -b prometheus 0e8499df5172f55d0d29e2b92ef7e6a704529578
gclient sync -D --force --reset

# 2. Put the 266 pieces back together
git am /path/to/Prometheus/.planning/phases/*/patches/*.patch

# 3. Build it, then go touch grass
gn gen out/Default --args='is_debug=false is_component_build=true symbol_level=0'
autoninja -C out/Default chrome
open out/Default/Prometheus.app
```

To hook up an MCP client, start the browser and point the client at:

```sh
node /path/to/Prometheus/tools/prometheus-mcp/bin/prometheus-mcp.mjs
```

What I know and what I do not:

* I checked that all 266 patches go on cleanly and rebuild the exact source I had. I have **not** checked that it still compiles from scratch, because I have a life now.
* If old tools fight new Xcode, start with Chromium's own guide to [building old revisions](https://chromium.googlesource.com/chromium/src/+/main/docs/building_old_revisions.md) and my notes in [`CHROMIUM-CHECKOUT.md`](.planning/chromium/CHROMIUM-CHECKOUT.md).
* The check scripts expect Chromium at `.context/chromium/src` inside this repository. One of them now fails because it looks for a sentence from the old README. Yes, I wrote a test for my README. This is the kind of thing that got us here.

If it breaks, that is between you and Chromium.

---

## License

[MIT](LICENSE). Take it, fork it, become AI browser number four hundred and one. The boring part is real, though:

* MIT covers the original Prometheus code. The patches change Chromium, and Chromium stays under its own BSD 3 Clause license.
* The `falkon-master` branch is GPLv3 or later, because Falkon is.
* Poppins and Space Mono are under the SIL Open Font License 1.1. Font Awesome Free icons are CC BY 4.0. The details are in [`NOTICES.md`](NOTICES.md) and [`LICENSES/`](LICENSES).
* The Prometheus and FSB names and logos are not included. Get your own logo.

<div align="center">

**Prometheus** · Powered by [FSB](https://github.com/fullselfbrowsing/FSB) · Killed by common sense

</div>
