<!-- The banner is drawn by art/ in github.com/ZacharySF/ZacharySF. -->
<p align="center">
  <picture><source media="(max-width: 600px)" srcset="docs/assets/banner-phone.svg"><img src="docs/assets/banner.svg" width="100%" alt="rika-learn: name anything, get a map of where to start. On the right, four stages shine like stars along a curved route, from start here to stage 4. Below, five dithered steps rise from coral to sky, one for each depth: Normal, a couple of hours; High, a few hours; Super, a couple of weeks; Ultra, a semester; Ultraviolet, years."></picture>
</p>

<p align="center">
  Say what you want to learn and how deep you want to go.<br>
  rika-learn lays out the route, stage by stage,<br>
  with things to read and watch along the way.
</p>

<p align="center">
  <a href="#run-it"><b>Run it</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#how-deep">How deep</a> ·
  <a href="#where-the-links-come-from">Where the links come from</a> ·
  <a href="#fork-and-licence">Fork and licence</a> ·
  <a href="#reference">Reference</a>
</p>

## What it is

Search for "how to learn music theory" and you get forty tabs. Half of them assume you already know the other half.

rika-learn gives you an order instead. It works out what comes first, what that unlocks, and what to watch or read for each part. **It's a fork of [LearnHarness](https://github.com/amosblomqvist/learnharness) by Amos Blomqvist**, made for [rika!](https://github.com/ZacharySF/kitty). Everything LearnHarness does is still here: teaching sessions, practice and the knowledge graph. What's new is **Learn anything**:

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screens/readme-ask.webp" width="100%" alt="What do you want to learn? The box says music theory, with five depths under it: Normal, High, Super, Ultra and Ultraviolet, and a Build my roadmap button."><br><b>Say what, and how deep.</b> Anything from a couple of hours to a few years.</td>
    <td width="50%" valign="top"><img src="docs/screens/readme-level.webp" width="100%" alt="A quick question before the roadmap: how much have you used music theory before? Never; a little, with help; regularly on my own; not sure."><br><b>Say where you are.</b> Up to three quick questions, so it starts at your level. You can skip them.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screens/readme-timeline.webp" width="100%" alt="The roadmap as a timeline: First steps in music theory with a nine-minute video to start on and a reading under it, 0 of 3 topics done."><br><b>Follow the stages.</b> They stream in as they're written, best video first. Mark topics off as you go.</td>
    <td width="50%" valign="top"><img src="docs/screens/readme-map.webp" width="100%" alt="The same roadmap as a night sky: three clusters of stars in red, teal and gold joined by a glowing route, with start here at the first."><br><b>Or see it as a sky.</b> Every star is a topic, and the lines say what to learn first.</td>
  </tr>
</table>

<p align="center"><sub>These come from the built-in offline demo, so the video, the reading and the topic names are stand-ins.</sub></p>

## Run it

```bash
git clone https://github.com/ZacharySF/rika-learn.git
cd rika-learn
npm install
npm run dev          # http://localhost:3000, Learn is at /learn
```

It uses your own AI provider keys, and a fast, cheap model unless you pick another in **Settings › Learn**. You set a daily spending limit the first time. Under it, things just run; anything that would go over asks first.

<br>

## How it works

**You say where you are.** Three short questions at most, each with a *Not sure*. The answers decide where the roadmap begins.

**The route fills in.** Stages appear one by one, each with its topics and what has to come before them. The two longest depths are split into tracks. The first fills straight away and the others fill when you open them.

**Each stage comes with something to work through.** You see its best video, if there is one, and one or two readings or exercises. **More** has the rest, in order.

**You mark topics off.** Done, Learning or Skip. Inside rika!, you can also send a stage to Flashcards or put it on your calendar.

<br>

## How deep

| Depth | Takes about | Topics |
| --- | --- | --- |
| Normal | a couple of hours | 8 to 15 |
| High | a few hours | 15 to 30 |
| Super | a couple of weeks | 40 to 80 |
| Ultra | a semester | 120 to 200 |
| Ultraviolet | semesters to years | 300 to 1,000 |

<br>

## Where the links come from

Every link is a real answer from a real source. If the model names something that can't be found, it's dropped. No address is ever made up.

You choose the sources in **Settings › Learn**: Wikipedia, MIT Learn and OpenCourseWare, freeCodeCamp, Open Library, official docs, arXiv, Semantic Scholar, Hacker News and GitHub's awesome lists. YouTube works with your own Data API key (one search per stage, with a quota meter, and nothing scraped), and Brave Search if you add a key. Without the YouTube key the only videos are MIT's, so some stages have readings alone. If a site asks robots to stay out, rika-learn doesn't read it.

<br>

## Fork and licence

- Upstream: LearnHarness by Amos Blomqvist, AGPL-3.0-only. The fork starts at upstream **v0.3.8** (commit `3dc8847`), and the full upstream history is kept in this repository.
- This fork is also **AGPL-3.0-only** ([LICENSE](LICENSE)). What changed, and when, is listed in [NOTICE](NOTICE) as AGPL §5 requires.
- Upstream's own README, with its screenshots and the description of the teaching method, is in the history at [`3dc8847:README.md`](https://github.com/ZacharySF/rika-learn/blob/3dc8847/README.md).

<br>

## Reference

It runs on its own, and it's also published as the `rika-learn` module, which rika!'s module loader installs as the **Learn** view in Study.

<details>
<summary><b>Develop</b></summary>

```bash
npm test                 # deterministic: no model calls, no network
npm run typecheck
npm run lint
scripts/package-module   # builds rika-learn-<version>.tar.gz + .sha256 for rika
```

The LearnHarness development guide still applies: [docs/development.md](docs/development.md), [docs/architecture.md](docs/architecture.md).

</details>

<details>
<summary><b>Read more</b></summary>

| About | Where |
| --- | --- |
| How Learn works, the bridge to rika! and the module format | [docs/learn.md](docs/learn.md) |
| Why it's designed this way | [docs/01-learn-design.md](docs/01-learn-design.md) |
| The research behind it | [research/07-learn-feature.md](research/07-learn-feature.md) |

</details>
