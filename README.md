# Precise Vocab

<img src="assets/precise-vocab-icon.png" alt="" width="96" align="right">

A Claude Code plugin that turns vague requests ("make it smooth", "feels off", "make it pop", "faster", "cleaner") into a precise domain term, a concrete spec, and **one pass/fail acceptance check**. Claude confirms with you before it builds.

[![Plugin version](https://img.shields.io/badge/plugin-1.0.0-blue)](.claude-plugin/plugin.json)
[![License](https://img.shields.io/github/license/kishikai/precisevocab)](LICENSE)

## How it works

```mermaid
flowchart LR
    vague[Vague request] --> domain[Pick one domain file]
    domain --> entry{Entry ambiguous?}
    entry -- yes --> ask[Ask one numbered question]
    ask --> spec
    entry -- no --> spec[Precise term + spec + binary check]
    spec --> confirm[You confirm]
    confirm --> build[Claude builds to the check]
```

- `SKILL.md` stays short (under 120 lines). It holds the method, an index of 20 domains, and 32 numbered disambiguation questions.
- Claude reads **one** reference file per request (two at most), so context stays small.
- 940 entries in this format: `"vague phrase" → **precise term** — spec | check: … | src: URL`.
- Numbers marked `e.g.` are example values you choose, not standards. Requirements such as WCAG success criteria and RFCs are kept apart from attributed guidance such as Nielsen, Bringhurst or McCabe.

| Domains | |
|---|---|
| UI motion, layout & spacing, typography, color & visual, UX & interaction | Copywriting, writing craft |
| Code quality, performance, reliability & ops, testing | Data & SQL, APIs, security |
| Audio & music, video/photo/image | Product & marketing, data visualization |
| AI & LLM | Game feel |

## Install

Add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add kishikai/precisevocab
```

```text
/plugin install precise-vocab@precise-vocab
```

To load a local checkout while developing, run Claude Code from the parent directory:

```text
claude --plugin-dir ./precisevocab
```

For cloud sessions on claude.ai/code, add these lines to the environment setup script:

```bash
claude plugin marketplace add kishikai/precisevocab
claude plugin install precise-vocab@precise-vocab --scope user
```

The plugin is text only. It has no hooks, scripts or agents.

## Use it

```text
/precise-vocab:precise-vocab the modal animation should feel smoother
```

Claude can also pick it up by itself when a request is vague. See [docs/examples.md](docs/examples.md) for full exchanges: an ambiguous phrase where Claude asks first, a code cleanup with a measurable check, an audio mix, and a phrase with no matching entry.

## Configure it

- Add or edit entries in `skills/precise-vocab/references/<domain>.md`. Keep the `→ … | check: … | src: …` shape.
- Add a domain: create a reference file and add a line to the index in `SKILL.md`.
- Add a disambiguation question to `SKILL.md` and point entries at it with `ambiguous: Qn`.

## Repository layout

```text
.claude-plugin/                     Plugin and marketplace manifests
skills/precise-vocab/SKILL.md       Method, domain index, disambiguation questions
skills/precise-vocab/references/    20 domain files, one loaded per request
docs/examples.md                    Worked examples
assets/                             Plugin icon
```

See [CONTRIBUTORS.md](CONTRIBUTORS.md) to contribute. Precise Vocab is released under the [MIT License](LICENSE). Created and maintained by [kishikai](https://github.com/kishikai).
