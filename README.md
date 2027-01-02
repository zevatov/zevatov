<div align="center">

# Stanislav Vostrikov (@zevatov)

### AI Engineering @ ITMO • Systems & ML Infrastructure • Native macOS Utilities

<br/>

[![Telegram Channel](https://img.shields.io/badge/Telegram-@vostr__dev-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/vostr_dev)
[![ITMO University](https://img.shields.io/badge/University-ITMO_AI-EC1C24?style=for-the-badge)](https://itmo.ru)
[![Location](https://img.shields.io/badge/SPb_%7C_Moscow_%7C_Remote-1F6FEB?style=for-the-badge)](#connect-with-me)

<br/>

</div>

---

### How I Build

I design AI products, agent harnesses, and cross-platform utilities using a disciplined **AI-assisted engineering workflow**:

- **My direct ownership:** problem discovery, specs & roadmaps, system architecture, model/provider evaluation & API routing, UX/UI direction, multi-agent orchestration (MCP, Obsidian source of truth, context governance), QA/verification, and release acceptance.
- **Implementation model:** code across these repositories is produced via coding agents (**Codex**, **Antigravity**, **Claude Code**, **VS Code** multi-role pipelines) under my architectural boundaries, automated CI/test gates, and manual edge-case verification — not solo manual coding across six languages.
- **Focus areas:** **Context Engineering** (eliminating token bloat before it reaches the LLM), **Closed-Loop Visual Verification** (`BEFORE | AFTER` feedback for 3D/UI agents), **Deterministic Proofs**, and **Local-First Tooling**.
- **Open to:** AI Implementation / Automation, AI Solutions & Integration, Agentic Tooling, and Junior AI Product/Systems roles *(Saint-Petersburg, Moscow, remote, or relocation)*.

---

### Flagship Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/RayLens">RayLens — 3D WebGL Viewer &amp; Visual QA MCP App</a></h3>
      <p><b>Local-first Three.js WebGL2 3D viewer &amp; live review bridge for Google Antigravity, Claude Desktop, and Cursor (SEP-1865).</b> Side-panel, inline chat preview &amp; native custom 3D file viewer for <code>.glb</code>/<code>.fbx</code>/<code>.obj</code>/<code>.stl</code>: unpack Unity <code>MaskMap</code> &amp; <code>.mat</code> GUIDs, stream pre-mesh &amp; Blender stages live, auto-hide physics colliders, drop BVH 3D sphere pins with exact UV <code>(px, py)</code> passports, and verify <code>BEFORE | AFTER</code>. Native <a href="https://github.com/RMvdesi/obsidian-prism">Obsidian Prism</a> sync.</p>
      <p>
        <img src="assets/badges/raylens-threejs.svg" alt="Three.js / WebGL2" />
        <img src="assets/badges/raylens-mcp.svg" alt="MCP Apps SEP-1865" />
        <img src="assets/badges/raylens-ts.svg" alt="TypeScript" />
        <img src="assets/badges/raylens-csp.svg" alt="1.35 MiB CSP-Strict" />
      </p>
      <p><code>v0.3.1 Latest</code> • <a href="https://github.com/zevatov/RayLens/releases/latest">Release Notes</a> • <a href="https://github.com/zevatov/RayLens">Repository →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/unity-grab">UnityGrab — Visual 3D &amp; UI Pinning for AI Agents</a></h3>
      <p><b>React Grab + Agentation for Unity 2022.3 &amp; Unity 6 (UPM).</b> Click any 3D mesh, non-readable UV pixel, or uGUI element in Play Mode or Scene View for <code>&lt;5ms</code> async saves, <code>Move A → B</code> deltas, 4-corner Area Boxes, <code>Smart Fit / Exact / Creative</code> placement intent, live 3D rotation turntable, 10 batch MCP commands (<code>triage_pins</code>, <code>set_status_batch</code>), 38 EditMode tests, and closed-loop <code>BEFORE | AFTER</code> camera verification.</p>
      <p>
        <img src="assets/badges/unitygrab-unity.svg" alt="C# / Unity 6" />
        <img src="assets/badges/unitygrab-upm.svg" alt="UPM Package" />
        <img src="assets/badges/unitygrab-mcp.svg" alt="MCP + Skills" />
        <img src="assets/badges/unitygrab-release.svg" alt="0B Release Build" />
      </p>
      <p><code>v0.2.1 Latest</code> • <a href="https://github.com/zevatov/unity-grab/releases/latest">Release Notes</a> • <a href="https://github.com/zevatov/unity-grab">Repository →</a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/zevatov/unity-cull">UnityCull — Context Culling for Unity MCP &amp; Antigravity Plugin</a></h3>
      <p><b>Zero-dependency cross-platform Stdio MCP Compacting Proxy &amp; native Google Antigravity <code>PreToolUse</code> plugin (Windows / macOS / Linux).</b> Culls repetitive Unity warnings, bridge stack traces, and multi-MB <code>scan_paths</code> / <code>scan_all</code> <code>issues[]</code> dumps (<code>49.4 MB → 5.3 MB</code>, <b><code>-89.2%</code></b>; peak <code>-99.8%</code>, <code>p50 = 0.23 ms</code>) while preserving <b>100%</b> of unique errors, 12-frame stacks, <code>compile.errors</code>, screenshots, and <code>mutation.output</code> verbatim. Verified by 42 tests (including cross-platform shell-level fail-open) + 637-file zero-loss corpus stress test.</p>
      <p>
        <img src="assets/badges/unitycull-node.svg" alt="Node.js >=18" />
        <img src="assets/badges/unitycull-mcp.svg" alt="MCP Proxy + Hook" />
        <img src="assets/badges/unitycull-deps.svg" alt="0 Dependencies" />
        <img src="assets/badges/unitycull-savings.svg" alt="-89.2% Payload" />
      </p>
      <p><code>v0.1.4 Latest</code> • <a href="https://github.com/zevatov/unity-cull/releases/latest">Release Notes</a> • <a href="https://github.com/zevatov/unity-cull">Repository →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/SingAR">SingAR — Voice Dictation &amp; Vibe Coding</a></h3>
      <p><b>Instant local voice-to-text agent for developers.</b> Orphan-safe warm Whisper + Silero VAD v6.2 on Metal GPU (Apple Silicon), tiered WAV/M4A history with 1-click re-transcription, 1ms injection into Cursor/VS Code/Terminal, and 257 unit tests.</p>
      <p>
        <img src="https://img.shields.io/badge/Swift_6-F05138?style=flat-square&logo=swift&logoColor=white" />
        <img src="https://img.shields.io/badge/Apple_Silicon-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/Metal_Shaders-0078D7?style=flat-square" />
        <img src="https://img.shields.io/badge/OpenAI_Whisper-412991?style=flat-square&logo=openai&logoColor=white" />
      </p>
      <p><code>v2.6.1 Latest</code> • <a href="https://github.com/zevatov/SingAR/releases/latest">Download DMG</a> • <a href="https://github.com/zevatov/SingAR">Repository →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/ReTypeR">ReTypeR — Smart Layout Auto-Switcher</a></h3>
      <p><b>Native macOS menu bar utility for smart keyboard layout conversion.</b> Offline QWERTY ↔ ЙЦУКЕН correction via 104k+ RU/EN frequency dictionaries, char-bigram &amp; phonotactic scoring, and race-free Accessibility injection.</p>
      <p>
        <img src="https://img.shields.io/badge/SwiftUI-0071E3?style=flat-square&logo=swift&logoColor=white" />
        <img src="https://img.shields.io/badge/Universal_macOS-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/macOS_15%2B-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/AppKit-5856D6?style=flat-square&logo=apple&logoColor=white" />
      </p>
      <p><code>v1.4.5 Latest</code> • <a href="https://github.com/zevatov/ReTypeR/releases/latest">Download DMG</a> • <a href="https://github.com/zevatov/ReTypeR">Repository →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/DuckMD">DuckMD — Ultra-Fast Markdown Workspace</a></h3>
      <p><b>Native macOS Markdown reader & editor in Apple Notes aesthetics.</b> Sub-second cold start with zero Electron overhead, synchronous split preview, and multi-format document export.</p>
      <p>
        <img src="https://img.shields.io/badge/SwiftUI-0071E3?style=flat-square&logo=swift&logoColor=white" />
        <img src="https://img.shields.io/badge/Apple_Silicon-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/AppKit-5856D6?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/TextKit_2-333333?style=flat-square" />
      </p>
      <p><code>v0.6.18 Latest</code> • <a href="https://github.com/zevatov/DuckMD/releases/latest">Download DMG</a> • <a href="https://github.com/zevatov/DuckMD">Repository →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/M-tovik">M-tovik — Silent Trackpad Virtual Keyboard</a></h3>
      <p><b>Native macOS menu bar utility turning the MacBook Trackpad or Magic Trackpad into a silent virtual keyboard & Split-Zone mouse.</b> Zero-keyboard corner/4-finger toggle, 1:1 resizable Glass HUD, 2D Bayesian EN/RU tap correction, CoreML swipe decoding, and 100% offline Unicode injection.</p>
      <p>
        <img src="https://img.shields.io/badge/Swift_5.9-F05138?style=flat-square&logo=swift&logoColor=white" />
        <img src="https://img.shields.io/badge/Apple_Silicon-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/macOS_15%E2%80%9327.3-000000?style=flat-square&logo=apple&logoColor=white" />
        <img src="https://img.shields.io/badge/120Hz_Multitouch-22C55E?style=flat-square" />
        <img src="https://img.shields.io/badge/CoreML-412991?style=flat-square" />
      </p>
      <p><code>v1.1.0 Latest</code> • <a href="https://github.com/zevatov/M-tovik/releases/latest">Download DMG</a> • <a href="https://github.com/zevatov/M-tovik">Repository →</a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/zevatov/PlayYa">PlayYa — Apple Music → Yandex Music «My Vibe» Interceptor</a></h3>
      <p><b>Ultra-lightweight native macOS utility (<code>LSUIElement</code>, <code>0.0%</code> idle CPU, <code>0</code> TCC permissions, <code>0</code> third-party dependencies).</b> Event-driven <code>NSWorkspace</code> interception stops macOS <code>rcd</code> from launching Apple Music on <code>F8</code> / AirPods / Bluetooth Play and starts Yandex Music «My Vibe» (<code>yandexmusic://play-vibe</code>) with PID deduplication, split warm/cold cooldowns, one-shot CoreAudio check, IOKit cold-start playback confirmation with automatic deeplink retry &amp; deferred focus restoration, optional macOS 26/27 Liquid Glass menu bar popover, and 40 unit tests (Universal <code>arm64 + x86_64</code>).</p>
      <p>
        <img src="assets/badges/playya-swift.svg" alt="Swift 6" />
        <img src="assets/badges/playya-macos.svg" alt="macOS 15–27" />
        <img src="assets/badges/playya-idle.svg" alt="0.0% Idle CPU" />
        <img src="assets/badges/playya-perms.svg" alt="0 Permissions" />
      </p>
      <p><code>v0.1.3 Latest</code> • <a href="https://github.com/zevatov/PlayYa/releases/latest">Download DMG</a> • <a href="https://github.com/zevatov/PlayYa/discussions">Discussions</a> • <a href="https://github.com/zevatov/PlayYa">Repository →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/RetroTAS">RetroTAS — AI Glitch Hunter &amp; TAS MCP</a></h3>
      <p><b>Local MCP server &amp; CLI for speedrunners, TAS creators, and 6502 reverse-engineering.</b> Connects coding agents to in-process <code>quickerNES</code> (<code>&gt;250k emu-fps</code>) &amp; headless <code>Mesen 2.1.1</code> for multi-bank disassembly, <code>CIRAM</code>-gated <code>Go-Explore</code>, multi-frame Concolic Z3, closed-loop <code>AutoPILOT</code>/<code>AutoResearch</code>, PNG reports, and <code>10/10</code> cold proofs.</p>
      <p>
        <img src="https://img.shields.io/badge/Python_3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/MCP_34_Tools-8B5CF6?style=flat-square" />
        <img src="https://img.shields.io/badge/6502_%2B_Z3_v2.5-0EA5E9?style=flat-square" />
        <img src="https://img.shields.io/badge/10%2F10_Cold_Proof-22C55E?style=flat-square" />
      </p>
      <p><code>v0.9.0 Latest</code> • <a href="https://github.com/zevatov/RetroTAS/releases/latest">Release Notes</a> • <a href="https://github.com/zevatov/RetroTAS">Repository →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/zevatov/NRA">NRA — Neural Ready Archive</a> <code>[Archived]</code></h3>
      <p><b>R&amp;D Prototype &amp; Systems Postmortem (EOL Dec 2026).</b> Rust/PyO3 ML archive format (FastCDC, Zstd, AES-256-GCM, HTTP Range) with a 177-finding security audit and empirical postmortem on solid-block over-fetch vs Lance v2 &amp; HF Xet.</p>
      <p>
        <img src="https://img.shields.io/badge/Status-Archived%20%2F%20EOL-red?style=flat-square" />
        <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
        <img src="https://img.shields.io/badge/Zstandard-00599C?style=flat-square" />
      </p>
      <p><code>Archived Case Study</code> • <a href="https://github.com/zevatov/NRA#readme">Postmortem →</a> • <a href="https://github.com/zevatov/NRA">Repository →</a></p>
    </td>
  </tr>
</table>

---

### Open Source Forks, Contributions & Hackathons

- **[zevatov/sculta-unity](https://github.com/zevatov/sculta-unity)** (`v0.6.0-unity.1` • [Release Notes](https://github.com/zevatov/sculta-unity/releases/tag/v0.6.0-unity.1) • Unity 6 MIT fork of [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) • Upstream [RFC #1015](https://github.com/wrong-nebula/sculta/issues/1015), [#958](https://github.com/wrong-nebula/sculta/issues/958#issuecomment-8300624425), [#980](https://github.com/wrong-nebula/sculta/issues/980#issuecomment-8300624936))
  - **Scope:** Opt-in pure-Rust `crates/sculta-unity` static mesh compiler, offline `<1 ms` preflight verifier, and 3-tool stdio MCP server (`1,310 B` / `348 o200k` tokens; `0 B` impact on default `sculta` / WASM, `0` new external crates) paired with a drop-in Unity 6 `glTFast 6.7+` C# importer (`ScultaUnityGltfImporter.cs`).
  - **Measured Speedup & Unity 6 Parity:** Compiles `.sculta` props directly into Unity-ready `.glb` with `55°` face-area `WeightedNormals`, doorway-safe per-group `*_COL` colliders (`isReadable=true` for Standalone PhysX while visual meshes call `UploadMeshData(true)`), grounding, unique material prefixes, and auto-UVs — **153× faster** on a 41-prop batch (`47.35 s → 0.309 s`, `7.5 ms/asset`), **18.3× less peak RAM** (`265.8 MB → 14.5 MB`), and live-verified in Unity `6000.0.85f2` URP (`0.00 mm` group delta vs FBX, `0.04/255` `COLOR_0` parity, `0` PhysX errors).

- **[zevatov/hullyeah-unity](https://github.com/zevatov/hullyeah-unity)** (`v0.5.2` • [Release Notes](https://github.com/zevatov/hullyeah-unity/releases/tag/v0.5.2) • Unity 6 MIT/Apache-2.0 fork of [wrong-nebula/hullyeah](https://github.com/wrong-nebula/hullyeah) • Upstream [#30](https://github.com/wrong-nebula/hullyeah/issues/30#issuecomment-8302037079), [#28](https://github.com/wrong-nebula/hullyeah/issues/28#issuecomment-8302037436))
  - **Scope:** Companion mesh conditioner, LOD generator, CoACD hull splitter, and FBX triage CLI/MCP/WASM engine to `sculta-unity` — adds native `.fbx` import (`ufbx`), UV-preserving `meshopt` decimation/LODs (plus pure-Rust seam-safe UV QEM fallback on `wasm32`), lossless embedded PBR texture passthrough (`PNG`/`JPEG`/`WebP` without `bake_maps()`), Bad Smooth Normals audit + deterministic Face-Area Weighted Normals, rigged-mesh safety guards, and direct Unity `*_COL` CoACD export (`--collider-naming unity`, `--hulls-only`, `--unity-axes`).
  - **Measured Speedup & Verification:** **142.2× faster** 188-asset catalog triage (`35.21 s → 0.248 s`, `0/188` TIER/rig mismatches vs Blender), **~125× faster** batch LOD0/1/2 build (`47` FBX → `141` Unity GLBs in `0.416 s`, `99.74%–100.0%` UV retention, `0` UV jumps), **27.0× faster** bit-exact `WeightedNormals` (`2.21% → 0.00%`), `69/69` Rust tests + Apple Silicon Metal GPU test + WASM/MCP 100% parity + 5 cross-platform release archives (`0` Clippy warnings on Rust `1.101.0`).

- **[zevatov/Shhifter](https://github.com/zevatov/Shhifter)** (`v1.0.2` • [Release Notes](https://github.com/zevatov/Shhifter/releases/tag/v1.0.2) • Minimal HUD-free fork of [nemoyworks/Shhifter](https://github.com/nemoyworks/Shhifter))
  - **Scope:** Native macOS 26+ Liquid Glass per-app volume mixer & output switcher built on CoreAudio Process Taps (`Swift 6.2`, `SwiftUI`, `Accelerate`) — stripped of custom Volume HUD and `CGEventTap` hooks (zero Accessibility permission).
  - **CoreAudio Energy & Sleep Optimization (`v1.0.2`):** Eliminated the upstream `v1.0.1` idle CPU & sleep-assertion leak (**`12.48% → ~0%`** idle `coreaudiod` CPU, **0** lingering `PreventUserIdleSystemSleep` assertions) via a 6s idle tap teardown grace timer, `willSleep`/`didWake` lifecycle, event-driven CoreAudio HAL listeners (`kAudioProcessPropertyIsRunning` + `kAudioDevicePropertyDeviceIsRunningSomewhere`, 0 ms resume) with 3-tier adaptive polling (`1.5s / 3.0s / 8.0s`), lazy icon caching with zero offscreen UI redraws (`LiquidMixer` `0.0%` idle CPU), and Accelerate `vDSP_vsmul` SIMD scaling.

- **[MAX Hackathon 2026: Team ZVERY — «Бизнес-навигатор»](https://github.com/neinmice/maxhackathon)** ([PR #1](https://github.com/neinmice/maxhackathon/pull/1) — Merged, +27k lines)
  - **Role:** Product Owner & Systems Lead (Product Scope, Architecture, UX/UI Direction, Acceptance).
  - **Contribution:** Architected full-stack Mini App & Bot platform for entrepreneurs inside MAX messenger; implemented deterministic navigator system, WebP asset pipeline (88% compression, zero layout shift), and prepared the final production jury release package.

- **[Lothrazar/Cyclic](https://github.com/Lothrazar/Cyclic)** ([PR #2513](https://github.com/Lothrazar/Cyclic/pull/2513) — Merged)
  - Major port stabilization to **NeoForge 1.21.1** for one of the most popular Minecraft utility mods.
  - Eliminated fatal networking crashes (`EncoderException: Empty FluidStack` on world load via custom stream codec bypass).
  - Resolved recipe manager registry crashes (`UnsupportedOperationException`), client-side rendering crashes with JEI fluid models, and projectile spawner logic bugs.
  - Injected 234 missing localization keys for 100% `ru_ru` parity.

- **[Lothrazar/FLib](https://github.com/Lothrazar/FLib)** ([PR #10](https://github.com/Lothrazar/FLib/pull/10))
  - Ported core modding library to **NeoForge 1.21.1**, updating mapping dependencies and resolving network codec compatibility for downstream mods.

---

### Ownership & Technical Scope

```text
Direct Ownership        │ Product Discovery • Specs & Roadmaps • System Architecture • Model/Provider Routing
                        │ Multi-Agent Orchestration (MCP, Obsidian, Handoffs) • Context Engineering • QA & Release Gates
AI & Media Tooling      │ OpenAI / Anthropic / Gemini / DeepSeek / OpenRouter / FAL • Flux • Whisper • Silero VAD • FFmpeg • Hugging Face
QA & Operations         │ Git / GitHub Actions CI • Docker / Compose • Playwright • pytest • Visual & Acceptance QA • Basic Python
Project Stacks Directed │ TypeScript / Three.js / React / Next.js • Python / FastAPI • C# / Unity 6 (UPM) • Swift / SwiftUI / AppKit • Rust / PyO3 • Go
(AI-Assisted Delivery)  │
```

---

### GitHub Activity

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=zevatov&theme=github_dark" height="165" alt="Stanislav's Profile Details" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=zevatov&theme=github_dark" height="165" alt="Top Languages by Commit" />
</div>

---

### Connect With Me

- **Telegram:** [@vostr_dev](https://t.me/vostr_dev)
- **GitHub:** [@zevatov](https://github.com/zevatov)
- **Academic Email:** `505258@niuitmo.ru`
- **Location:** Saint-Petersburg, Russia
