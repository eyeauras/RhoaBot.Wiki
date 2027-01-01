# Changelog authoring and provenance

Russian is the source language. English translations mirror `ru/changelogs/<build>.md` at `changelogs/<build>.md` and carry `ai-translated`.

RhoaMate and RhoaBot share one changelog feed and one build counter. Every note is split into product sections so RhoaMate users also see what is new in RhoaBot:

```markdown
## RhoaMate

* **[Reflexes]** ...

## RhoaBot

* **[Follow]** ...
```

- RhoaMate comes first, then RhoaBot. A section appears only when that product has changes in the build.
- RhoaMate covers the free helper (Reflexes, OSD and nameplates, radar, statistics) and shared parts users notice (interface, profiles, sign-in, updates, reports, stability, game patch support). This holds whichever channel published the build. Do not repeat a shared change in the RhoaBot section.
- RhoaBot covers automation: Follow, Formation, Pickup, Pickit, Stash, Quest, Resurrection, Evade, Farm, scripts, Blueprints, Studio and its AI assistant, MCP, DevTools, Replay and licensing of these.
- Use `* **[Component]** text` entries. Write current product names only; never mention the former product name in notes, tags or descriptions.
- No meta-commentary: do not write which channel published a build, that a build is the first of its kind, that nothing changed, or where else changes are described.
- Name only RhoaMate and RhoaBot. Do not name other products: other bots or game tools, AI assistants and their vendors, third-party drivers or input hardware brands. Describe the capability instead ("AI assistant", "input driver"). Game platforms (Steam, Kakao Games, Epic Games Store) are fine.

### Areas and marks

Since 0.2.685 a longer note groups its entries by what the reader uses, below the product heading, and marks each one:

```markdown
✨ new · 🔧 improved · 🐞 fixed

## RhoaBot

### Mapping

* ✨ ...
* 🐞 ...
```

- Areas in this order: Mapping, Mechanics, Follow, Farm (or "Follow and Farm" for what they share), Reflexes, Other, Known issues. Leave empty ones out. Russian: Маппинг, Механики, Follow, Farm, Рефлексы, Остальное, Известные проблемы.
- Within an area: new, then improved, then fixed. The marks replace `**[Component]**`. Older notes stay as they are.
- "Known issues" has only what players of this build can meet, without marks.
- Changes of the licence rules are left out while licences are not sold.

## RhoaSwarm

RhoaSwarm has its own build counter (0.1.N) and its own notes: `ru/changelogs/rhoaswarm/<N>.md` and `changelogs/rhoaswarm/<N>.md`, for example `1.md` with the title `0.1.1`. The rules above and below apply with these differences:

- Name RhoaSwarm only and use no product sections: the entries follow the heading or the introduction directly.
- The language links are `[RU](/ru/changelogs/rhoaswarm/N)/[EN](/en/changelogs/rhoaswarm/N)`. Images live in `assets/changelogs/rhoaswarm/<N>/`.
- `description` is `RhoaSwarm <version> release notes` (RU: `Изменения RhoaSwarm <version>`); tags are `RhoaSwarm, changelog, alpha`.
- Never put a RhoaSwarm note into the shared folder: the site and installed RhoaMate and RhoaBot applications would show it as their own.

`changelogs/rhoaswarm.md` and its Russian counterpart name the folder in the site menu. They stay `published: false` until the first published RhoaSwarm build. With the first note set both to `published: true`, add RhoaSwarm to `changelogs.md` and `ru/changelogs.md`, and select the folder in the product's patch notes settings on the site.

## Headings and frontmatter

Use the EyeAuras release heading and version-only frontmatter title, identical in RU and EN. Frontmatter `description` is `RhoaMate and RhoaBot <version> release notes` (RU: `Изменения RhoaMate и RhoaBot <version>`); tags are `RhoaMate, RhoaBot, changelog, alpha`. A feature introduction is optional. Include it only when there is a substantial user-facing capability worth explaining; do not repeat the fixes list or add filler such as "maintenance release" or "no new features". When an introduction is present, follow it with a horizontal rule and the product sections. Otherwise place the product sections directly after the release heading. Apply the same structure in RU and EN.

A build without user-facing changes gets no page. Keep its provenance row and mark it "no user-facing changes, not published".

Notes 0.2.93–0.2.151 were authored on 2026-09-08 and rewritten into product sections on 2026-12-12; the pages for 0.2.102, 0.2.107 and 0.2.121 were removed because those builds only changed the build pipeline. Frontmatter dates record the successful release publication time in UTC. The release feed was checked at https://files.eyeauras.net/poebane/alpha/RELEASES-LIST.

The first entry is 0.2.93, the first traceable successful publication after the requested 0.2.72 starting point. Packages 0.2.72–0.2.75 exist in the feed, but no reliable source revision was established for them, so they are omitted by agreement. There were no Git tags in the inspected source repository. The 0.2.93 entry is an included-capabilities baseline rather than a claim that all listed features first appeared in that release. Later entries use changes since the preceding published release. Unpublished build numbers are omitted.

Builds after 0.2.151 were added on 2026-12-12 from the public feeds https://files.eyeauras.net/poebane/alpha/ (0.2.155–0.2.472), https://files.eyeauras.net/rhoabot/alpha/ and https://files.eyeauras.net/rhoamate/alpha/. The source repository is now [iXab3r/RhoaMate](https://github.com/iXab3r/RhoaMate) (formerly eyeauras/PoEBane.Rust; the SHAs above exist in it). The published time is the package Last-Modified time from the feed. There are still no tags and TeamCity/Vivarium build records were not accessible, so each source revision is the closest main commit before publication, cross-checked with the Authenticode signing time embedded in the package executable where present: the revision is the newest first-parent `main` commit merged before signing (and at least 15 minutes before publication for 0.2.155, the shortest traced build-to-publish time). The 0.2.440 package was signed while `main` was unchanged since 0.2.439, so its revision is a branch commit on top of the 0.2.439 revision; this match is inferred, not recorded. Each note lists user-facing changes since the previous published build in any of the three feeds.

| Version | Published UTC | Source revision | TeamCity publication or evidence |
| --- | --- | --- | --- |
| 0.2.93 | 20260905T005932+0000 | [7bc5ca643a3d9695fd55b1f4c8e50edc6a267188](https://github.com/eyeauras/PoEBane.Rust/commit/7bc5ca643a3d9695fd55b1f4c8e50edc6a267188) | [Build 31322](https://build.eyeauras.net/viewLog.html?buildId=31322) |
| 0.2.102 | 20260905T050505+0000 | [fce0eb084f5141c816daa3def628c8c3ce896119](https://github.com/eyeauras/PoEBane.Rust/commit/fce0eb084f5141c816daa3def628c8c3ce896119) | [Build 31352](https://build.eyeauras.net/viewLog.html?buildId=31352); no user-facing changes, not published |
| 0.2.107 | 20260905T102759+0000 | [f1d1d647104967403aa2ad224d0114dcf8afc9cc](https://github.com/eyeauras/PoEBane.Rust/commit/f1d1d647104967403aa2ad224d0114dcf8afc9cc) | [Build 31367](https://build.eyeauras.net/viewLog.html?buildId=31367); no user-facing changes, not published |
| 0.2.116 | 20260905T123719+0000 | [29bd6a91ab4442437e60b5d0fc8dd277b1d57586](https://github.com/eyeauras/PoEBane.Rust/commit/29bd6a91ab4442437e60b5d0fc8dd277b1d57586) | [Build 31386](https://build.eyeauras.net/viewLog.html?buildId=31386) |
| 0.2.118 | 20260905T133537+0000 | [1997d8819e9b8410ed11caefe52e006aa666cb10](https://github.com/eyeauras/PoEBane.Rust/commit/1997d8819e9b8410ed11caefe52e006aa666cb10) | [Build 31397](https://build.eyeauras.net/viewLog.html?buildId=31397) |
| 0.2.121 | 20260905T135047+0000 | [dddff3627a0158dcf6a901c2be2c16aa3f115fff](https://github.com/eyeauras/PoEBane.Rust/commit/dddff3627a0158dcf6a901c2be2c16aa3f115fff) | [Build 31400](https://build.eyeauras.net/viewLog.html?buildId=31400); no user-facing changes, not published |
| 0.2.130 | 20260905T191412+0000 | [e747d5a05e94d3330e37fd0e1a9366569ccab859](https://github.com/eyeauras/PoEBane.Rust/commit/e747d5a05e94d3330e37fd0e1a9366569ccab859) | [Build 31422](https://build.eyeauras.net/viewLog.html?buildId=31422) |
| 0.2.131 | 20260905T224947+0000 | [9aa62ced58410023e8ffde6e62faeb2c8a3f98df](https://github.com/eyeauras/PoEBane.Rust/commit/9aa62ced58410023e8ffde6e62faeb2c8a3f98df) | [Build 31425](https://build.eyeauras.net/viewLog.html?buildId=31425) |
| 0.2.132 | 20260906T001957+0000 | [c94db3361765bdfdc552ed94246cfe7ef9837e4c](https://github.com/eyeauras/PoEBane.Rust/commit/c94db3361765bdfdc552ed94246cfe7ef9837e4c) | [Build 31430](https://build.eyeauras.net/viewLog.html?buildId=31430) |
| 0.2.133 | 20260906T013838+0000 | [ae3670ba9e1e6b98e20f487789cb97f3a55a3310](https://github.com/eyeauras/PoEBane.Rust/commit/ae3670ba9e1e6b98e20f487789cb97f3a55a3310) | [Build 31437](https://build.eyeauras.net/viewLog.html?buildId=31437) |
| 0.2.135 | 20260906T133332+0000 | [17532d5d113615f6af52e22a92d4a30c8b348b42](https://github.com/eyeauras/PoEBane.Rust/commit/17532d5d113615f6af52e22a92d4a30c8b348b42) | [Build 31467](https://build.eyeauras.net/viewLog.html?buildId=31467) |
| 0.2.136 | 20260906T150534+0000 | [38db841f1ff96bfbd13c42088218a1f5a83ea049](https://github.com/eyeauras/PoEBane.Rust/commit/38db841f1ff96bfbd13c42088218a1f5a83ea049) | [Build 31472](https://build.eyeauras.net/viewLog.html?buildId=31472) |
| 0.2.137 | 20260906T182911+0000 | [3a4325404ad6ee34b3645ad78d7ffa4c62404666](https://github.com/eyeauras/PoEBane.Rust/commit/3a4325404ad6ee34b3645ad78d7ffa4c62404666) | [Build 31475](https://build.eyeauras.net/viewLog.html?buildId=31475) |
| 0.2.138 | 20260907T015351+0000 | [765d4a810fed7709f6fe454d1caa6c14fed5240b](https://github.com/eyeauras/PoEBane.Rust/commit/765d4a810fed7709f6fe454d1caa6c14fed5240b) | [Build 31482](https://build.eyeauras.net/viewLog.html?buildId=31482) |
| 0.2.140 | 20260907T121915+0000 | [0de3d6a53a1e30ba5d3edd3968f924338fd92b0b](https://github.com/eyeauras/PoEBane.Rust/commit/0de3d6a53a1e30ba5d3edd3968f924338fd92b0b) | [Build 31487](https://build.eyeauras.net/viewLog.html?buildId=31487) |
| 0.2.141 | 20260907T145708+0000 | [cc867e3b32e4b523a0379c3f257ebe8f940afa93](https://github.com/eyeauras/PoEBane.Rust/commit/cc867e3b32e4b523a0379c3f257ebe8f940afa93) | [Build 31490](https://build.eyeauras.net/viewLog.html?buildId=31490) |
| 0.2.142 | 20260907T180744+0000 | [2a85a72725cbeaf62f6db2d584fa112fef2bf88c](https://github.com/eyeauras/PoEBane.Rust/commit/2a85a72725cbeaf62f6db2d584fa112fef2bf88c) | [Build 31493](https://build.eyeauras.net/viewLog.html?buildId=31493) |
| 0.2.143 | 20260908T002848+0000 | [76718b0cbaf23739305658b812c9f53821077d87](https://github.com/eyeauras/PoEBane.Rust/commit/76718b0cbaf23739305658b812c9f53821077d87) | [Build 31498](https://build.eyeauras.net/viewLog.html?buildId=31498) |
| 0.2.145 | 20260908T133541+0000 | [77037dacd8c9447de54e42aeca1e4c9435dbf890](https://github.com/eyeauras/PoEBane.Rust/commit/77037dacd8c9447de54e42aeca1e4c9435dbf890) | [Build 31503](https://build.eyeauras.net/viewLog.html?buildId=31503) |
| 0.2.146 | 20260908T145755+0000 | [d5648273965eeca23b79e28c981b424392926568](https://github.com/eyeauras/PoEBane.Rust/commit/d5648273965eeca23b79e28c981b424392926568) | [Build 31506](https://build.eyeauras.net/viewLog.html?buildId=31506) |
| 0.2.147 | 20260908T231224+0000 | [8e39f8fa3d9543e17d1d79da21c1debb53b9de58](https://github.com/eyeauras/PoEBane.Rust/commit/8e39f8fa3d9543e17d1d79da21c1debb53b9de58) | [Build 31509](https://build.eyeauras.net/viewLog.html?buildId=31509) |
| 0.2.149 | 20260909T104004+0000 | [e9b42d7e6d46c26bb666fd9a659933e9a748f82f](https://github.com/eyeauras/PoEBane.Rust/commit/e9b42d7e6d46c26bb666fd9a659933e9a748f82f) | [Build 31517](https://build.eyeauras.net/viewLog.html?buildId=31517) |
| 0.2.151 | 20260910T215729+0000 | [7e34447b08399fc04b5530b053fd04b4be1af83a](https://github.com/eyeauras/PoEBane.Rust/commit/7e34447b08399fc04b5530b053fd04b4be1af83a) | [Build 31523](https://build.eyeauras.net/viewLog.html?buildId=31523) |
| 0.2.155 | 20260912T115614+0000 | [aadb2f68afa03b7117c9c7b3b3ba2c290c5085e2](https://github.com/iXab3r/RhoaMate/commit/aadb2f68afa03b7117c9c7b3b3ba2c290c5085e2) | Closest main commit before publication (no signing time in package) |
| 0.2.439 | 20261209T015935+0000 | [5a847e513892fc1794d9ec727b5ab6771dcf4a2c](https://github.com/iXab3r/RhoaMate/commit/5a847e513892fc1794d9ec727b5ab6771dcf4a2c) | Closest main commit before publication; signed 01:44:53 UTC |
| 0.2.440 | 20261209T043459+0000 | [38d5976f5b4e103764fb2d2f16f328ae4106a9e2](https://github.com/iXab3r/RhoaMate/commit/38d5976f5b4e103764fb2d2f16f328ae4106a9e2) | Inferred branch build on 0.2.439; signed 04:29:58 UTC, no main commit in between |
| 0.2.447 | 20261209T142802+0000 | [afcaa09dd27d990856fd62d2ef506fcb2ab084b1](https://github.com/iXab3r/RhoaMate/commit/afcaa09dd27d990856fd62d2ef506fcb2ab084b1) | Closest main commit before publication; signed 14:19:01 UTC |
| 0.2.451 | 20261209T175031+0000 | [3c9abaa47b8b9faf3f2ccd0a32c5ff32958cb18d](https://github.com/iXab3r/RhoaMate/commit/3c9abaa47b8b9faf3f2ccd0a32c5ff32958cb18d) | Closest main commit before publication; signed 17:42:48 UTC |
| 0.2.468 | 20261211T014040+0000 | [6700737319ca99691f4ed918a7927111e2e48c24](https://github.com/iXab3r/RhoaMate/commit/6700737319ca99691f4ed918a7927111e2e48c24) | Closest main commit before publication; signed 01:04:49 UTC |
| 0.2.472 | 20261211T111340+0000 | [2edf16d94769e58e38202d69905e7c797da06c0b](https://github.com/iXab3r/RhoaMate/commit/2edf16d94769e58e38202d69905e7c797da06c0b) | Closest main commit before publication; signed 11:08:33 UTC |
| 0.2.520 | 20261211T203444+0000 | [8dc5c1c8e54a03be8bd5e82ff2899dcafeb8fc65](https://github.com/iXab3r/RhoaMate/commit/8dc5c1c8e54a03be8bd5e82ff2899dcafeb8fc65) | RhoaBot feed; closest main commit before publication; signed 20:13:41 UTC |
| 0.2.521 | 20261211T203656+0000 | [2efc0dc0d546f3466b9cb97c00822470a7109167](https://github.com/iXab3r/RhoaMate/commit/2efc0dc0d546f3466b9cb97c00822470a7109167) | RhoaMate feed; closest main commit before publication; signed 20:25:35 UTC |
| 0.2.522 | 20261211T210905+0000 | [333d814a975752449a2027267238ab258821affc](https://github.com/iXab3r/RhoaMate/commit/333d814a975752449a2027267238ab258821affc) | RhoaMate feed; closest main commit before publication; signed 21:04:18 UTC; no user-facing changes, not published |
| 0.2.525 | 20261211T214002+0000 | [a826dc0789ce0ce3ca85512f0b8128c721cf8aba](https://github.com/iXab3r/RhoaMate/commit/a826dc0789ce0ce3ca85512f0b8128c721cf8aba) | RhoaBot feed; closest main commit before publication; signed 21:34:08 UTC |
| 0.2.618 | 20261221T221144+0000 | [37a50fa33bdc9bb0bca3f3e8e08bf344967985e4](https://github.com/iXab3r/RhoaMate/commit/37a50fa33bdc9bb0bca3f3e8e08bf344967985e4) | [RhoaMate — Vivarium 2937](https://viv.eyeauras.net/build/2937) |
| 0.2.619 | 20261221T221323+0000 | [37a50fa33bdc9bb0bca3f3e8e08bf344967985e4](https://github.com/iXab3r/RhoaMate/commit/37a50fa33bdc9bb0bca3f3e8e08bf344967985e4) | [RhoaBot — Vivarium 2940](https://viv.eyeauras.net/build/2940) |
| 0.2.620 | 20261222T154836+0000 | [7185b5f4949b3d609929a74aee9c3bc96f684dc0](https://github.com/iXab3r/RhoaMate/commit/7185b5f4949b3d609929a74aee9c3bc96f684dc0) | [RhoaMate — Vivarium 3039](https://viv.eyeauras.net/build/3039) |
| 0.2.621 | 20261222T160517+0000 | [7185b5f4949b3d609929a74aee9c3bc96f684dc0](https://github.com/iXab3r/RhoaMate/commit/7185b5f4949b3d609929a74aee9c3bc96f684dc0) | [RhoaBot — Vivarium 3036](https://viv.eyeauras.net/build/3036) |
| 0.2.628 | 20261222T214503+0000 | [6a57b32d96bfdee6d488eb2fc993ce50f240db41](https://github.com/iXab3r/RhoaMate/commit/6a57b32d96bfdee6d488eb2fc993ce50f240db41) | [RhoaMate — Vivarium 3124](https://viv.eyeauras.net/build/3124) |
| 0.2.629 | 20261222T215058+0000 | [6a57b32d96bfdee6d488eb2fc993ce50f240db41](https://github.com/iXab3r/RhoaMate/commit/6a57b32d96bfdee6d488eb2fc993ce50f240db41) | [RhoaBot — Vivarium 3126](https://viv.eyeauras.net/build/3126) |
| 0.2.630 | 20261223T135608+0000 | [a4c07c45e91949ae12f450742c1407ddf65ba03f](https://github.com/iXab3r/RhoaMate/commit/a4c07c45e91949ae12f450742c1407ddf65ba03f) | [RhoaMate — Vivarium 3198](https://viv.eyeauras.net/build/3198) |
| 0.2.631 | 20261223T125208+0000 | [a4c07c45e91949ae12f450742c1407ddf65ba03f](https://github.com/iXab3r/RhoaMate/commit/a4c07c45e91949ae12f450742c1407ddf65ba03f) | [RhoaBot — Vivarium 3195](https://viv.eyeauras.net/build/3195) |
| 0.2.642 | 20261224T103804+0000 | [e0894fe779fac4dd53c37d2c9aa25613f51d00a3](https://github.com/iXab3r/RhoaMate/commit/e0894fe779fac4dd53c37d2c9aa25613f51d00a3) | [RhoaBot — Vivarium 3295](https://viv.eyeauras.net/build/3295) |
| 0.2.645 | 20261224T112254+0000 | [07258f4562bafd663c15ca9fca2d4b9456b4dd5f](https://github.com/iXab3r/RhoaMate/commit/07258f4562bafd663c15ca9fca2d4b9456b4dd5f) | [RhoaMate — Vivarium 3299](https://viv.eyeauras.net/build/3299) |
| 0.2.646 | 20261224T162440+0000 | [bb624a2ab14a29b87ea1067ad30ed33a504a85c5](https://github.com/iXab3r/RhoaMate/commit/bb624a2ab14a29b87ea1067ad30ed33a504a85c5) | [RhoaBot — Vivarium 3320](https://viv.eyeauras.net/build/3320) |
| 0.2.648 | 20261225T012708+0000 | [4626c2c9b23e174bf11b3bb3ee37f3769006fbc8](https://github.com/iXab3r/RhoaMate/commit/4626c2c9b23e174bf11b3bb3ee37f3769006fbc8) | [RhoaBot — Vivarium 3338](https://viv.eyeauras.net/build/3338) |
| 0.2.651 | 20261225T204334+0000 | [4282fcd7f4bdc60a36ede2922b62c6db22442ce6](https://github.com/iXab3r/RhoaMate/commit/4282fcd7f4bdc60a36ede2922b62c6db22442ce6) | [RhoaMate — Vivarium 3386](https://viv.eyeauras.net/build/3386) |
| 0.2.652 | 20261225T210111+0000 | [4282fcd7f4bdc60a36ede2922b62c6db22442ce6](https://github.com/iXab3r/RhoaMate/commit/4282fcd7f4bdc60a36ede2922b62c6db22442ce6) | [RhoaBot — Vivarium 3389](https://viv.eyeauras.net/build/3389) |
| 0.2.656 | 20261226T124440+0000 | [c4b2fe1832322ca62f56a8ca1a434800ff167860](https://github.com/iXab3r/RhoaMate/commit/c4b2fe1832322ca62f56a8ca1a434800ff167860) | [RhoaBot — Vivarium 3453](https://viv.eyeauras.net/build/3453) |
| 0.2.659 | 20261226T160352+0000 | [f92ca3315e247d0d93f68c499bbe1d7db84c47a7](https://github.com/iXab3r/RhoaMate/commit/f92ca3315e247d0d93f68c499bbe1d7db84c47a7) | [RhoaBot — Vivarium 3475](https://viv.eyeauras.net/build/3475) |
| 0.2.662 | 20261226T230812+0000 | [a8863cd93cb381524ad0ea71c01f62961ed2228d](https://github.com/iXab3r/RhoaMate/commit/a8863cd93cb381524ad0ea71c01f62961ed2228d) | [RhoaMate — Vivarium 3513](https://viv.eyeauras.net/build/3513) |
| 0.2.663 | 20261226T232555+0000 | [a8863cd93cb381524ad0ea71c01f62961ed2228d](https://github.com/iXab3r/RhoaMate/commit/a8863cd93cb381524ad0ea71c01f62961ed2228d) | [RhoaBot — Vivarium 3518](https://viv.eyeauras.net/build/3518) |
| 0.2.666 | 20261227T155808+0000 | [d0711ccc73d26b4cde7c157fffe048000d444673](https://github.com/iXab3r/RhoaMate/commit/d0711ccc73d26b4cde7c157fffe048000d444673) | [RhoaMate — Vivarium 3592](https://viv.eyeauras.net/build/3592) |
| 0.2.667 | 20261227T155716+0000 | [d0711ccc73d26b4cde7c157fffe048000d444673](https://github.com/iXab3r/RhoaMate/commit/d0711ccc73d26b4cde7c157fffe048000d444673) | [RhoaBot — Vivarium 3595](https://viv.eyeauras.net/build/3595) |
| 0.2.669 | 20261228T143224+0000 | [5ea279e3793996b19741168c71110048acfd6b42](https://github.com/iXab3r/RhoaMate/commit/5ea279e3793996b19741168c71110048acfd6b42) | [RhoaBot — Vivarium 3660](https://viv.eyeauras.net/build/3660) |
| 0.2.670 | 20261228T171543+0000 | [92590f752d03aa2ccabd6d07803e1f28d6df0d8b](https://github.com/iXab3r/RhoaMate/commit/92590f752d03aa2ccabd6d07803e1f28d6df0d8b) | [RhoaMate — Vivarium 3665](https://viv.eyeauras.net/build/3665) |
| 0.2.681 | 20261230T143205+0000 | [3b401daaa3e39aa82a82dcfee2fecc9ee8f2e818](https://github.com/iXab3r/RhoaMate/commit/3b401daaa3e39aa82a82dcfee2fecc9ee8f2e818) | [RhoaMate — Vivarium 3842](https://viv.eyeauras.net/build/3842), from `release/2026-12-30` |
| 0.2.682 | 20261230T143231+0000 | [c1f9025d1b493039d058a0298d22500fa9e60ea7](https://github.com/iXab3r/RhoaMate/commit/c1f9025d1b493039d058a0298d22500fa9e60ea7) | [RhoaBot — Vivarium 3841](https://viv.eyeauras.net/build/3841), from `release/2026-12-30` |
| 0.2.685 | 20270101T175745+0000 | [b2598005751556318ff0ca3e48ac690abc00b18f](https://github.com/iXab3r/RhoaMate/commit/b2598005751556318ff0ca3e48ac690abc00b18f) | [RhoaBot — Vivarium 4213](https://viv.eyeauras.net/build/4213), from `release/2027-01-01` |
