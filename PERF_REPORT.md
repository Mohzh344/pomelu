# PERF_REPORT — Galaxy A16 UI jank investigation

Branch `perf/a16-jank`, fork `Mohzh344/pomelu` (upstream `ateymoori/pomelu`).
Target device: Samsung Galaxy A16 4G — Helio G99 (2×Cortex-A76 + 6×A55),
Mali-G57 MC2, 90 Hz panel, Android 15 / One UI, rooted.

Every claim below is tagged **[measured]** (from a trace/profile run),
**[code]** (read in this repository, file + line), or **[external]** (a
linked source). Hypotheses are **[inferred]** until a phone measurement
confirms them.

## Method

1. External research first (Flutter/Impeller on Mali/Helio G99, One UI
   refresh-rate behavior).
2. Profiler-minded code read of the screens that scroll or animate.
3. One change per APK variant, all built by the same CI workflow
   (`.github/workflows/perf-build.yml`) with pinned Flutter 3.50.1, arm64
   release. `baseline` changes nothing and is the control.
4. Install side by side with the real app (`applicationIdSuffix .perf`,
   label "Pomelu perf") and A/B on the phone.

## Evidence

### External

- **[external]** flutter/flutter#174984 — "Android impeller backdrop filter
  is slower than skia": measured raster-time regression for BackdropFilter
  under Impeller vs Skia on Android (open, P2, engine).
- **[external]** Flutter docs (docs.flutter.dev/perf/impeller): Impeller is
  the default on Android API 29+; Vulkan preferred, GLES fallback.
- **[external]** Flutter engine source, tag 3.50.1
  (`shell/platform/android/io/flutter/embedding/engine/flags/FlutterEngineFlags.java`):
  manifest flags `io.flutter.embedding.android.EnableImpeller` and
  `...ImpellerBackend` still exist and are allowed in release builds —
  so renderer swaps are manifest-only variants.
- **[external]** flutter/flutter#35162 + flutter_displaymode package: on
  many high-refresh phones (Samsung included) Flutter apps render at 60 Hz
  unless the app asks the window for a faster display mode. A "smooth"
  90 Hz app next to a 60 Hz Flutter app reads as jank even at a perfect
  60 fps.
- **[external]** mjashem.com field report: ANR/jank clusters on exactly this
  class of hardware (Mali-G52/G57 MC2, Helio-class) in Flutter apps.

### Code

- **[code]** `lib/core/ui/app_glass.dart` — every glass pane wraps its
  content in `ClipPath` + `BackdropFilter(filter: glass.filter)`.
- **[code]** `lib/core/theme/tokens/glass.dart` — `GlassSpec.filter` is
  `ImageFilter.compose(outer: blur(sigma 24), inner: saturation 1.8
  matrix)`: two full-area filter passes per pane, recomputed every frame
  while content scrolls underneath.
- **[code]** Live panes on the chat screen: title capsule + back + search
  buttons in the header (`chat_chrome.dart`, `app_icon_button.dart` — each
  button is its own glass disc, hence its own BackdropFilter), the composer
  (`composer.dart`), plus per-message glass cards (`plan_card.dart`,
  `request_frame.dart`). A scrolling chat can run ~5+ concurrent
  BackdropFilters.
- **[code]** `docs/DESIGN.md` — "On Android the blur is a plain
  BackdropFilter per pane (no BackdropGroup)". Grouped blur exists in the
  framework but is not used.
- **[code]** `lib/features/chat/presentation/widgets/markdown_body.dart` —
  a streaming reply rebuilds `GptMarkdown` per gateway delta; the file's
  own comment notes the split runs on the UI thread per token. Parsing is
  cached per text, but the delta arrives as new text each event, so the
  cache never hits during streaming.
- **[code]** `lib/features/chat/presentation/controller/chat_session.dart`
  — `_onEvent` applies every `message.delta` to state immediately
  (`ChatReducer.apply`), no coalescing: one full transcript rebuild per
  delta event.
- **[code]** No code anywhere sets a preferred display mode / frame rate:
  default Android behavior on a 90 Hz One UI panel.

## Hypotheses (ranked)

1. **H1 — BackdropFilter storm under Impeller/Vulkan** [inferred, strongly
   supported by [external] #174984 + [code] pane count]: multiple composed
   blur+saturation BackdropFilters per frame exceed the Mali-G57's fill
   rate. Test: `solid-glass` (no blur at all) and `lite-blur` (one small
   blur) vs `baseline`.
2. **H2 — Vulkan driver path on Mali-G57** [inferred]: Impeller's Vulkan
   backend misbehaves on this driver generation. Test: `impeller-gles`
   (Impeller over OpenGL ES) and `no-impeller` (legacy OpenGL renderer)
   vs `baseline`.
3. **H3 — 60 Hz on a 90 Hz panel** [inferred]: app renders at 60 Hz while
   the rest of the phone runs 90 Hz. Test: `hi-refresh`. Cheap to check on
   device: Settings → Developer options → Show refresh rate.
4. **H4 — Per-token Markdown rebuild during streaming** [inferred, [code]
   confirmed the mechanism]: UI-thread markdown parse + layout per delta.
   Test: `stream-throttle` (coalesce deltas to ~12/sec). Only visible while
   a reply streams.

## Variants

| APK | One change | Tests |
|---|---|---|
| `baseline` | none (control) | — |
| `no-impeller` | manifest `EnableImpeller=false` | H2 |
| `impeller-gles` | manifest `ImpellerBackend=opengles` | H2 |
| `solid-glass` | `AppChrome(solidGlass: true)` — zero BackdropFilter | H1 |
| `lite-blur` | glass filter → plain blur sigma 8, no saturation pass | H1 |
| `hi-refresh` | MainActivity asks the window for the highest display mode | H3 |
| `stream-throttle` | coalesce `message.delta` to one state update / 80 ms | H4 |
| `hybrid-glass` | his suggestion: one real blur (the composer), every other pane keeps the translucent fill + rim but skips BackdropFilter | H1, lightest glass |
| `max-fix` | lite-blur + hybrid-glass + hi-refresh + stream-throttle + round-cards (v2) | every aesthetics-preserving optimization in one APK |
| `round-cards` | FormSection cards and tall sheets clip with RRect instead of superellipse | H5 |

All variants also carry the packaging-only base change (gradle
`perfSuffix`/`perfLabel` properties, launcher label via manifest
placeholder). That change touches no rendering or logic.

## How to test on the A16

1. Install the APKs (all install beside the real Pomelu as "Pomelu perf").
2. Developer options → enable "Show refresh rate" and GPU rendering profile
   (`adb shell setprop debug.hwui.profile bars` or the on-screen toggle).
3. For each variant, cold-start, open the same bot chat, scroll the
   transcript at a steady speed, then send a prompt that streams a long
   reply. Note: dropped-frame bars, the refresh-rate readout, and whether
   jank tracks scrolling (H1/H2/H3) or streaming (H4).
4. Optional hard data per variant:
   `adb shell dumpsys gfxinfo se.royan.pomelu.perf framestats` after a
   scroll, or `flutter run --profile --trace-systrace` on a local build.
   Note: all variants share the applicationId `se.royan.pomelu.perf`, so
   only one is installed at a time.

## What he gets, and what stays unproven

He asked (Dec 6 21:35 UTC) not to compare variants himself: apply every
possible optimization in one build so scrolling, navigation and general
smoothness benefit from the 90 Hz panel. That build is `max-fix`: smaller
single-pass blur everywhere, one real blur only on the composer, 90 Hz
display-mode request, and streamed-reply coalescing. It keeps the glass
look; renderer swaps are deliberately left out (unproven on his device and
they can draw wrong, not just slow).

Honesty check: this investigation has no access to his phone or any
Mali-G57 device, so nothing was measured on the target hardware. `max-fix`
is the best-supported combination, not a proven fix. If it still janks,
the single-change APKs in the same release isolate the cause: install one,
scroll the same long chat, compare (steps below).

## Results

- **[measured on his A16, Dec 6 ~22:24 UTC]** max-fix v1 fixed the chat
  jank: "حل التهنيج في واجهة الدردشة". The blur-heavy glass was the chat
  cause (H1 confirmed by A/B on device; H3/H4 shipped in the same build).
- **[measured on his A16, same message]** the bot details sheet (Skills /
  Tools / Instructions / Cron tabs) still janks when scrolling. It has no
  BackdropFilter in v1, so H1 does not explain it. Differential code read:
  the now-smooth chat surfaces use plain `BorderRadius`/`ClipRRect`, while
  that sheet is the one scrolling surface built from superellipse clips
  (`ClipRSuperellipse` per section card, `RoundedSuperellipseBorder` sheet
  pane) [code: form_section.dart, app_sheet.dart]. Superellipse shapes
  measured ~2x raster cost upstream (flutter/flutter#167366 [external]);
  the engine fix targeted blurred superellipses, and plain superellipse
  clips on a Mali-G57 remain suspect [inferred -> H5]. v2 swaps them to
  RRect, keeping the rounded grouped-card look.

## Notes

- Renderer flags verified against the Flutter 3.50.1 engine source; the
  older `FlutterLoader` meta-data path was refactored into
  `FlutterEngineFlags` but the same two keys remain.
- Personal test builds only. TRADEMARKS.md asks published builds to use a
  different name/icon/assets; these prereleases are private perf probes,
  labeled "Pomelu perf" with a `.perf` application id, not distribution.
