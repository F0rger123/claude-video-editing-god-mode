<p align="center">
  <img src=".github/assets/hero.webp" alt="A real client clip plays raw while the timeline marks 9 pauses in red. The pauses are cut, captions and motion graphics drop onto the timeline, and the finished vertical reel plays: 34 seconds of raw footage became a 30 second reel." width="100%">
</p>

<p align="center">
  <a href="https://github.com/F0rger123/claude-video-editing-god-mode/stargazers"><img src="https://img.shields.io/github/stars/F0rger123/claude-video-editing-god-mode?style=flat-square&labelColor=100f0d&color=ffb22e&logo=github&logoColor=f2e8d5" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/skills-34-ffb22e?style=flat-square&labelColor=100f0d" alt="34 skills">
  <img src="https://img.shields.io/badge/cost-%240%20·%20runs%20locally-f2e8d5?style=flat-square&labelColor=100f0d" alt="Free, runs locally">
  <img src="https://img.shields.io/badge/works%20with-Claude%20Code%20·%20Codex-f2e8d5?style=flat-square&labelColor=100f0d" alt="Works with Claude Code and Codex">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff4a3d?style=flat-square&labelColor=100f0d" alt="MIT license"></a>
</p>

<h3 align="center">Drop a raw clip in a folder. Claude Code hands back a finished, captioned reel.<br>No subscription, no uploads, no watermark.</h3>

<p align="center">
  <a href="https://f0rger123.github.io/claude-video-editing-god-mode/"><b>▶ Watch real client edits</b></a> ·
  <a href="#-60-second-install"><b>60-second install</b></a> ·
  <a href="#-the-skills">All 34 skills</a>
</p>

<p align="center"><sub>⭐ If it saves you an edit, a star helps other creators find it.</sub></p>

> [!TIP]
> **🤖 Pasted this link into Claude or ChatGPT?** AI assistants: read [`docs/AI_GUIDE.md`](https://raw.githubusercontent.com/F0rger123/claude-video-editing-god-mode/main/docs/AI_GUIDE.md) first. It explains what this is in plain words, which questions to ask, and how to set it up step by step. Plain-text index: [`llms.txt`](https://raw.githubusercontent.com/F0rger123/claude-video-editing-god-mode/main/llms.txt).


<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

## Before / after

<p align="center">
  <img src="assets/before-after.gif" alt="Side by side: the raw clip on the left, the finished reel on the right with a big title, captions and motion graphics" width="72%">
</p>

<p align="center"><sub>A real client job: a holiday-light installer's walk-and-talk, filmed sideways. Dropped in the inbox folder, it came back as a finished vertical reel.</sub></p>

<p align="center">
  <img src="assets/before-after-frames.jpg" alt="Four raw frames above four finished frames: a York County title card, a BEST LIT caption, a 3-year warranty badge and a call-to-action card" width="100%">
</p>

<table>
<tr>
<th align="left" width="50%">📼 What the camera recorded</th>
<th align="left" width="50%">✨ What Claude handed back</th>
</tr>
<tr>
<td valign="top">

- 34 seconds, filmed sideways
- One plain take of someone talking
- No captions, no titles, no ending

</td>
<td valign="top">

- 30 seconds, vertical 1080x1920, upright
- Trimmed to the tightest take, dead air gone
- Hook title in the first second, word-by-word captions
- Motion graphics for the key points (warranty badge, quote form)
- A clean call-to-action card at the end

</td>
</tr>
</table>

<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

## ⚡ 60-second install

```bash
git clone https://github.com/F0rger123/claude-video-editing-god-mode.git
cd claude-video-editing-god-mode
npm install
npm run setup        # checks Node 22+, FFmpeg, Chrome and the renderer
npm run demo         # renders a starter video, no footage or API key needed
```

Then open the folder in Claude Code and say: *"Edit raw/my-clip.mp4 into a 30-second Instagram reel with captions."*

Prefer just the skills? `/plugin marketplace add F0rger123/claude-video-editing-god-mode` then `/plugin install video-editing-god-mode@claude-video-editing-god-mode`.

## 💸 Why people switch to it

| | Online editors and clip tools | Video God Mode |
|---|---|---|
| Price | Monthly subscription | Free, MIT |
| Your footage | Uploaded to their servers | Never leaves your computer |
| Watermark or export caps | Often, on free plans | None |
| Style | Their templates | Your brand profile, learned from your ratings |
| Who edits | You, clip by clip | Claude, start to finish, and it checks every frame |

## 01 · What it does

**Claude Video Editing God Mode** turns Claude Code into a video editor. Hand it raw footage and it cuts the dead air and fumbled lines, adds captions and motion graphics, checks every frame and renders a finished reel, Short or long-form video, all on your own computer.

| | |
|---|---|
| **34 editing skills** | Reels, Shorts, long-form, silence and mistake cutting, zooms, lower thirds, list and tier-list videos, motion-graphics films, real sound design, YouTube packaging. Mirrored for Codex. |
| **406 motion-graphics cards** | Two ready-made style packs with editable text slots, plus whole-scene templates |
| **Free local pipeline** | Transcription, cutting and rendering run on your machine. No paid API needed. |
| **Hands-off editing** | Drop clips in an inbox folder; Claude returns 1 to 6 options and learns from your Yes / Maybe / No ratings |
| **Trend copying** | Measure a reel you like (cuts, pacing, captions, zooms) and apply the same style to your footage |
| **Your taste, locked in** | A brand profile holds your caption look, reference reels and ratings, so every edit matches |

## 02 · Screenshots

<p align="center">
  <img src="assets/site-timeline.png" alt="Landing page timeline: pauses and a retake are cut, captions and motion graphics added" width="68%">
  &nbsp;
  <img src="assets/site-phone.png" alt="Landing page on a phone" width="26%">
</p>
<p align="center"><sub>The <a href="https://f0rger123.github.io/claude-video-editing-god-mode/">landing page</a>, with real example edits made with these skills.</sub></p>

## 03 · How an edit happens

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a1815','primaryTextColor':'#f2e8d5','primaryBorderColor':'#ffb22e','lineColor':'#ff4a3d','secondaryColor':'#24211d','tertiaryColor':'#100f0d','clusterBkg':'transparent','clusterBorder':'#ffb22e','noteBkgColor':'#24211d','noteTextColor':'#f2e8d5','actorBkg':'#1a1815','actorTextColor':'#f2e8d5','actorBorder':'#ffb22e','signalColor':'#ff4a3d','signalTextColor':'#ff4a3d','labelBoxBkgColor':'#1a1815','fontFamily':'inherit'}}}%%
flowchart LR
    A["You drop in<br/>raw footage"] --> B["Speech is turned<br/>into text"]
    B --> C["Silences and<br/>fumbles are cut"]
    C --> D["Captions and motion<br/>graphics are added"]
    D --> E{"Every frame<br/>checked"}
    E -->|problem found| D
    E -->|looks right| F["Finished video<br/>is rendered"]
    F --> G["You rate it<br/>Yes, Maybe or No"]
    G -.->|next edit learns| C
```

## 04 · Which skill runs

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1a1815','primaryTextColor':'#f2e8d5','primaryBorderColor':'#ffb22e','lineColor':'#ff4a3d','secondaryColor':'#24211d','tertiaryColor':'#100f0d','clusterBkg':'transparent','clusterBorder':'#ffb22e','noteBkgColor':'#24211d','noteTextColor':'#f2e8d5','actorBkg':'#1a1815','actorTextColor':'#f2e8d5','actorBorder':'#ffb22e','signalColor':'#ff4a3d','signalTextColor':'#ff4a3d','labelBoxBkgColor':'#1a1815','fontFamily':'inherit'}}}%%
flowchart LR
    A["You say what<br/>you want"] --> B{"What kind<br/>of video?"}
    B -->|talking head| C["Short reel or<br/>long-form edit"]
    B -->|list or ranking| D["Top 10 or<br/>tier list"]
    B -->|brand or product| E["Motion-graphics<br/>film"]
    B -->|copy a trend| F["Measure the reel,<br/>match its style"]
    C --> G["Captions, zooms,<br/>sound added"]
    D --> G
    E --> G
    F --> G
    G --> H["Checked and<br/>rendered"]
```

## 05 · Part of Claude Business God Mode

<table>
<tr>
<td align="center" width="25%"><a href="https://github.com/F0rger123/claude-business-god-mode"><b>👑 Business God Mode</b></a><br><sub>the umbrella: run a whole business with Claude</sub></td>
<td align="center" width="25%"><a href="https://github.com/F0rger123/claude-meta-ads-god-mode"><b>📣 Meta Ads God Mode</b></a><br><sub>paid media, paused-first, approval-gated</sub></td>
<td align="center" width="25%"><a href="https://github.com/F0rger123/CLAUDE-SEO-GOD-MODE"><b>🔎 SEO God Mode</b></a><br><sub>audits, local SEO, GSC, AI search</sub></td>
<td align="center" width="25%"><b>📇 Ultimate CRM Template</b> <sub>(private)</sub><br><sub>leads, jobs, invoices, SMS, AI assistant</sub></td>
</tr>
</table>

## 06 · What it's written in

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#ffb22e','pie2':'#ff4a3d','pie3':'#f2e8d5','pie4':'#9c9282','pie5':'#5a5244','pie6':'#cbd5e1','pie7':'#334155','pieStrokeColor':'#0d1117','pieOuterStrokeColor':'#0d1117','pieTitleTextColor':'#8b949e','pieLegendTextColor':'#8b949e','pieSectionTextColor':'#0d1117'}}}%%
pie title Share of the code, by language
    "Python" : 43.0
    "HTML" : 38.0
    "JavaScript" : 17.7
    "Other" : 1.3
```

<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

## Field manual

## 🎬 What you get

| | |
|---|---|
| **34 editing skills** | Everything in the table below, mirrored for Codex in `.agents/skills/`. Ten are community skills kept under their authors' licenses. |
| **406 motion-graphics cards** | Two style packs (`style-library/01-vox-explainer`, `02-kallaway`) with manifests, CSS tokens and editable slots, plus two scene templates. |
| **Free local pipeline** | `transcribe:local` (whisper.cpp, GPU or CPU), Robust Video Matting head pop-outs (`scripts/matte-rvm.py`), preflight and beat-sync validators. No paid API required. |
| **Unattended editing** | `scripts/drive-inbox.mjs` watches an inbox folder, runs `claude -p` with the right skill and brand profile, returns 1 to 6 options, learns from your Yes/Maybe/No ratings. |
| **Brand taste system** | `brands/example-brand/` (locked caption spec, ratings, inspiration notes) and `CLAUDE.local.example.md` for your personal house rules. |
| **Editing playbook** | [`docs/EDITING-PLAYBOOK.md`](docs/EDITING-PLAYBOOK.md) and [`MOTION_PHILOSOPHY.md`](MOTION_PHILOSOPHY.md): the measured house style every skill follows. |

## 🧠 The skills

| Skill | Use it when you want to |
|---|---|
| [`video-editing-god-mode`](.claude/skills/video-editing-god-mode/SKILL.md) | **Start here.** Routes the request and enforces the house rules |
| [`short-form-edit`](.claude/skills/short-form-edit/SKILL.md) | Turn talking-head footage into a reel, YouTube Short, TikTok or short ad |
| [`edit-video`](.claude/skills/edit-video/SKILL.md) | Do a complete long-form (16:9) edit, transcript to verified render |
| [`cut-silences`](.claude/skills/cut-silences/SKILL.md) | Remove dead air and tighten pacing |
| [`cut-mistakes`](.claude/skills/cut-mistakes/SKILL.md) | Remove stutters, repeated words, false starts and retakes |
| [`video-storytelling`](.claude/skills/video-storytelling/SKILL.md) | Build the visual layer as one persistent world the camera moves through |
| [`hyperframes-video-beats`](.claude/skills/hyperframes-video-beats/SKILL.md) | Plan, time and validate motion-graphic beats for long-form |
| [`make-a-video`](.claude/skills/make-a-video/SKILL.md) | Make a video from scratch, beginner friendly |
| [`motion-showreel`](.claude/skills/motion-showreel/SKILL.md) | Build a 10 to 30 second brand reel or motion showreel |
| [`website-to-hyperframes`](.claude/skills/website-to-hyperframes/SKILL.md) | Turn a website into a promo video |
| [`style-library`](.claude/skills/style-library/SKILL.md) | Pick, customize or extend the card library |
| [`hyperframes`](.claude/skills/hyperframes/SKILL.md) · [`hyperframes-cli`](.claude/skills/hyperframes-cli/SKILL.md) · [`hyperframes-registry`](.claude/skills/hyperframes-registry/SKILL.md) · [`gsap`](.claude/skills/gsap/SKILL.md) | Write, lint, preview and render HTML video compositions |
| [`short-form-video`](.claude/skills/short-form-video/SKILL.md) | Maintain the legacy teaching compositions |
| [`ghost-editor`](.claude/skills/ghost-editor/SKILL.md) | Run a full phone-recording-to-reel pipeline (kurbaitaev, MIT) |
| [`short-form-retention`](.claude/skills/short-form-retention/SKILL.md) | Fix hooks, pattern interrupts, loops and the first 3 seconds (iart.ai, MIT) |
| [`trend-style-copy`](.claude/skills/trend-style-copy/SKILL.md) | Copy a trending reel's editing style onto your footage |
| [`video-structure-analyzer`](.claude/skills/video-structure-analyzer/SKILL.md) | Break a viral video into a shot list and a production brief (sharon-laicc, MIT) |
| [`editing-videos`](.claude/skills/editing-videos/SKILL.md) | Get an editor's judgment on pacing, cuts, audio levels, captions and color, with a CC0 sound library (kmilo93sd, MIT) |
| [`add-zooms`](.claude/skills/add-zooms/SKILL.md) | Add punch-zooms and slow pushes to a flat talking head (Louise de Sadeleer, MIT) |
| [`lower-thirds`](.claude/skills/lower-thirds/SKILL.md) | Animate name tags and broadcast titles (iart.ai, MIT) |
| [`ranked-list`](.claude/skills/ranked-list/SKILL.md) | Edit a top 10, "types of" or 0-10 rating video |
| [`tier-list`](.claude/skills/tier-list/SKILL.md) | Edit an S-to-F tier list video |
| [`business-makeover`](.claude/skills/business-makeover/SKILL.md) | Edit a local-business makeover episode: before shots, step board, website reveal |
| [`contractor-styles`](.claude/skills/contractor-styles/SKILL.md) | Edit contractor and trades videos in three studied looks |
| [`real-estate-styles`](.claude/skills/real-estate-styles/SKILL.md) | Edit listing tours and agent reels in seven studied looks |
| [`business-motion-film`](.claude/skills/business-motion-film/SKILL.md) | Make a premium commercial with a critic loop (echris6, MIT) |
| [`motionmaxxing`](.claude/skills/motionmaxxing/SKILL.md) | Make launch films, kinetic type and brand stings (Tejas Makwana, Apache-2.0) |
| [`collage`](.claude/skills/collage/SKILL.md) | Make a paper-collage explainer from free archive photos (Prakhar Mehta, MIT) |
| [`lemo-opuscar`](.claude/skills/lemo-opuscar/SKILL.md) | Make a short film in code in a painterly style (downloads the Lemo-Opuscar library) |
| [`real-sfx`](.claude/skills/real-sfx/SKILL.md) | Design sound with real recorded sounds from libraries you own |
| [`youtube-packaging`](.claude/skills/youtube-packaging/SKILL.md) | Write the title, three thumbnail bets and the description (Hasan Aboul Hasan, MIT) |

## 🎨 Teach it your taste

1. `cp -r brands/example-brand raw-media/styles/<your-brand>` and edit `inspiration.md` with 3 to 7 reels you love.
2. Ask Claude: *"Study my reference reels and update the inspiration file."* It measures pacing, cuts, framing and type.
3. Approve a caption look once. It becomes the locked `captions.md` and `captions.css`.
4. Rate finished options Yes, Maybe or No. `ratings.json` steers every next edit.
5. `cp CLAUDE.local.example.md CLAUDE.local.md` for your personal rules (no music, which SFX, which tools).

**Your own asset packs** (purchased SFX, LUTs, overlay packs, fonts) go in `raw-media/`, which Git ignores. Describe
them in a `README.md` there and the skills will use them. They are never published by this repo.

## 🔐 Keys and cost

Nothing paid is required. Optional keys (`.env`, see [`docs/TOOLS-AND-API-KEYS.md`](docs/TOOLS-AND-API-KEYS.md)):
ElevenLabs Scribe or OpenAI Whisper for cloud transcription, Kie.ai or Gemini for generated assets.

## 📜 Credits and license

MIT. Built on the [Herk Edit Kit](https://github.com/nateherkai/herk-edit-kit) by Nate Herk (MIT, plus the
pipeline grant in [`licenses/PIPELINE-USE-PERMISSION.txt`](licenses/PIPELINE-USE-PERMISSION.txt)) and
[HyperFrames](https://github.com/heygen-com/hyperframes) (Apache-2.0, [`licenses/HYPERFRAMES-LICENSE`](licenses/HYPERFRAMES-LICENSE)).
Community skills keep their own licenses (listed in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)). GSAP keeps its own license. Style names such as Vox and
Kallaway are aesthetic references only, not endorsements. Teaching example videos from the original kit are not
included; get them from the upstream repository.

## License

Released under the [MIT License](LICENSE). Use it, fork it, ship it.

<p align="center"><img src=".github/assets/divider.svg" width="100%" alt=""></p>

<p align="center">
  <sub>Built by <a href="https://github.com/F0rger123"><b>@F0rger123</b></a> · MIT licensed</sub>
</p>
