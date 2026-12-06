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
| `combo-fix` | lite-blur + hi-refresh + stream-throttle together | candidate fix APK: every evidence-backed fix, glass look kept |
| `hybrid-glass` | his suggestion: one real blur (the composer), every other pane keeps the translucent fill + rim but skips BackdropFilter | H1, lightest glass |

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

## No decided fix before comparison

No variant here is the fix yet. This investigation has no access to his
phone or any Mali-G57 device: nothing was measured on the target hardware,
so nothing above can be called proven. The APKs are the experiment. Compare
on his A16 (steps below), then decide.

## Update after his Dec 6 21:31 UTC message

He confirmed the jank is worst scrolling a long, message-filled chat while
other screens are smooth, and asked for one APK with all fixes, keeping the
aesthetic effects. That is `combo-fix`: smaller single-pass blur (glass
look kept), 90 Hz display-mode request, and delta coalescing. The renderer
swaps (`no-impeller`, `impeller-gles`) stay out of the combo: unproven on
his device and they risk artifacts. If `combo-fix` still janks, the single
variants isolate which fix helped and whether the renderer is involved.

## Results

_To be filled from on-device measurements. Nothing on this phone has been
measured yet by this investigation; everything above the variant table is
research and code reading, not measurement._

## Notes

- Renderer flags verified against the Flutter 3.50.1 engine source; the
  older `FlutterLoader` meta-data path was refactored into
  `FlutterEngineFlags` but the same two keys remain.
- Personal test builds only. TRADEMARKS.md asks published builds to use a
  different name/icon/assets; these prereleases are private perf probes,
  labeled "Pomelu perf" with a `.perf` application id, not distribution.
