---
name: "writes-by-marcie-video-kit-v2"
description: "Use whenever editing, grading, or building any video for the Writes by Marcie brand — supersedes the older writes-by-marcie-video-kit: adds the Logo Wink system, Intro Cream variant, and real brand SFX. Do NOT apply for personal/non-brand videos."
---

# Writes by Marcie — Video Brand Kit v2

Sources of truth (identical content, confirmed Oct 2026):
- The published Video Brand Kit V1.0 page (private). NOTE: it does NOT contain the WAV sound files.
- The bundled HTML file "Writes by Marcie - Video Brand Kit" Marcela uploads — this one DOES contain the logo PNGs and all 11 WAVs (see **Extracting assets**).
- A text summary of the kit kept in her Claude Project (read it at the start of any brand video job).

**Do not apply this kit when she says the video is personal** ("es para algo personal") — use natural color, no brand fonts, no logo, no brand transitions.

## Logo Wink system (signature animated gesture)

`WBM_LOGO_WINK` · 120f/4s standalone (30f nested in the Intro, 75f nested in the Outro). The illustrated isologo (Marcela's hand-drawn portrait: glasses, curly hair, holding a pen, "writes · by · marcie" lettered into a hair swirl) fades/scales in (96→100%, f0–f12), the right eye closes for 8 frames in a single wink, then holds. One wink per appearance, no loop. Ease-out entrance (.22,.61,.36,1). Sound: `wbm_pluck.wav` on the wink frame, −20dB.

- **Recoloring**: take the PNG's alpha channel as a mask and flood-fill with the target color (Ink #241B1D on light, Cream #FFF8F5 on Berry/gradient, Coral #F1555A on Ink). Crop to the alpha bbox (≈226,52,1847,1878 in the 2000px source) before scaling.
- **Wink mechanics**: in 1000×1000 reference space the eye is a circle `cx=558, cy=406, r=35`; during the wink zero the alpha inside it and draw a closed-eyelid quadratic bézier `M532,414 Q558,392 584,414`, width 7px, same color (scale by `source_width/1000`).
- **Legibility**: illegible below ~300px wide. Never use it as the watermark — keep the "writes by marcie" Poppins text wordmark there. Reserve the illustrated logo for intros/outros at 60–82% width.

## Intro Cream variant
`WBM_INTRO_CREAM` · 45f: flat Cream bg, Logo Wink in Ink, eyebrow in Berry, Berry Swipe exit f36–f45. For light/editorial pieces.

## Real SFX files (peak-normalized — always attenuate)

| File | Use | Level |
|---|---|---|
| `wbm_logo_signature.wav` | Intro estándar & Logo Reveal | −18 dB |
| `wbm_outro_chord.wav` | Outro normal & promo | −18 dB |
| `wbm_pluck.wav` | Logo Intro, intro ultracorta (−22), section hold, the Wink | −20 dB |
| `wbm_whoosh_fast.wav` | Whip + Flash, 4f before the cut | −20 dB |
| `wbm_whoosh_soft.wav` | Push, Logo Transition, chapter | −22 dB |
| `wbm_pencil_scribble.wav` | Section-title reveals, quote highlights | −24 dB |
| `wbm_swish_paper.wav` | Berry Swipe (default transition sound) | −24 dB |
| `wbm_pop.wav` | CTA/keyword entrance, Pop captions (first word) | −24 dB |
| `wbm_click.wav` | Lists/steps one by one, max 3 in a row | −28 dB |
| `wbm_text_tick.wav` | Opening hook (once) or a numeric data point — never on captions | −30 dB |
| `wbm_room_tone.wav` | Fill silences between jump cuts, looped | −40 dB |

## Sound design — mix levels and rules (section 09)
- Voice: −14 LUFS integrated, peaks −1 dBTP.
- Music under voice: −22 to −26 dB; without voice: −16 dB (use sidechain ducking).
- SFX: −20 to −30 dB, always under the voice. Max 1 SFX every 2 s, never on top of a keyword. Captions and watermark are silent. A whoosh only when a transition actually moves. Brand signature max 2 times per video (intro + outro). If the music has marked percussion, drop the clicks and keep only whooshes.
- **Music**: no defined preference, functional criterion — talking head/testimonials/voice-over: warm acoustic pop or lo-fi 80–100 BPM; dynamic Reels/promos: minimal pop / soft electronic 110–128 BPM. Licensed sources: Artlist, Epidemic Sound, CapCut library (verify commercial use). Cut on the beat. If no track is supplied, an original generated bed (synthesized in code, no samples) is acceptable — say so and offer to swap in her own track.

## Extracting assets from the HTML kit
Self-contained bundle. `<script type="__bundler/ext_resources">` = JSON array `[{id, uuid}]`; `<script type="__bundler/manifest">` = JSON object keyed by uuid `{mime, compressed, data}`; decode `base64` and, when `compressed:true`, `gzip.decompress` on top. ids: `logoP` (logo-principal.png, 2000×2000 RGBA line art — use this, recolored via alpha), `logoC` (flattened coral export, don't use), `s_wbm_*` (the 11 WAVs). Project docs are text-only (binary is refused), so the assets live only in the session; re-extract from the HTML each new session, or ask her to re-attach it.

## Base, colors, identity
30fps, Rec.709. 9:16 (1080×1920, master) · 4:5 · 1:1 · 16:9 (×0.9 all px). Berry #C3094F · Coral #F1555A · Blush #F6C4D0 · Ink #241B1D · Cream #FFF8F5 (replaces white). "El trazo": reveals L→R, rises gently, settles; nothing bounces except Pop-in's 3%. Jump cuts on the voice, B-roll 1–2s, one brand effect per scene, new shot every 2–4s in Reels, first text before frame 15, max 2 graphic elements + text. High-key warm image, lifted blacks, fine grain. Poppins only (Bold titles, SemiBold labels, Medium subtitles, Regular body).

**8 color presets**: SIGNATURE (default), CLEAN, WARM, MOODY, SOFT, INDOOR, OUTDOOR, LOW LIGHT — normalize each clip first, then apply the look at 70–100%.

**Logo uses besides Wink**: Logo Reveal (45f) · Logo Intro (30f) · Logo Outro (75f, fades to Ink) · Watermark (text wordmark, top-right, 55%/40%) · Logo Transition (18f Berry iris, max once).

**7 transitions**: Berry Swipe (12f, default) · Impulso (6f) · Disolución cálida (10f) · Iris Berry (18f, once) · Push (10f) · Capítulo (36f, YouTube) · Whip+Flash (8f, promos). 80% of cuts stay hard cuts.

**Intro**: Intro cero (recommended for Reels; never >12 frames of brand before the voice) · Intro ultracorta `WBM_INTRO_FLASH` 12f (f0–6 full Berry panel with Cream logo at 60% width; f6–12 panel exits right with a curved edge revealing the hook; voice enters f6 → delay voice 0.2s; pluck f0 −22dB; for launch Reels/ads) · Intro estándar 45f · Intro Cream.

**Outro**: Reel `WBM_OUTRO_REEL` 60f — no bumper, CTA over the last shot: Ink 72% gradient rises from below (12f), CTA Poppins Bold rises 24px, Berry pill Pop-in 8f + pop −24dB; CTA copy 2–5 words, no exclamation marks. Normal 150f (logo Coral on Ink, CTA, pill, fade to Ink). Promo 90f (ends on hold).

**Text**: Hook Bold 88px top third (max 3 lines, 7 words/line; auto-shrink if it would wrap to 3 lines inside the safe zone) · Title 80px · Sub Medium 44px · Captions SemiBold 54px Cream, Ink 40% shadow, active word Blush karaoke, max 2 lines/32 chars, y=1180–1320, hidden while a title/quote/CTA is on screen · Keyword SemiBold 56px Ink on Blush pill · Quote Bold 72px (once) · CTA SemiBold 44px Cream on Berry pill 104px tall, y=1320 · lower thirds · End text Bold 80px. Proofread accents after auto-transcription.

**Caption presets**: Signature (default) · Highlight · Pop · Editorial · Clean 16:9.

**Safe zones 9:16**: top 250px, bottom 480px (UI), right 160px (icons); captions y=1180–1320. ALWAYS QA a frame with these zones drawn before rendering the full video.

**Master template**: `WBM_MASTER_v1.prproj` duplicated per video; tracks A1 voice (−14 LUFS), A2 voice extra, A3 SFX, A4 music with ducking, A5 ambient.

## Code-only pipeline (ffmpeg + PIL) — proven recipes
- **Footage grade**: approximate Lumetri with `eq` + `curves` (lifted blacks) + `colorbalance` + `noise`. Check every clip for third-party trademarks.
- **Stock B-roll crop**: `crop=<src_h*9/16>:<src_h>:<x>:0,scale=1080:1920`, x chosen per clip after a test frame.
- **Screen-recording Reels** (e.g. her Excel/dashboard walkthroughs): transcribe with faster-whisper word timestamps (HF is blocked; a CTranslate2 Whisper-small is available on npm as `@skillninja/shortmovie-telop-model-p0..p3` — `npm pack` the 4 parts, concatenate `model.bin.part0..3`, verify `model.sha256`; pass audio as a numpy array to avoid a PyAV `metadata_errors` bug). Cut silences >0.3s with ~0.1s padding and drop filler/repetitions on word boundaries; decode the source to 30fps JPGs once and map each output frame to its source frame. Layout: eyebrow Berry pill + Cream title at top (inside the 250px zone), the zoomed screen crop as a rounded panel (1000×660 at y=500, slow 3.5% push-in per cut), Signature captions at y=1180. Section labels sync to the words she says. Never hard-link copies of frame folders and then overwrite files in them (it changes every copy) — remove the file before copying the replacement.
- **Voice chain** (ffmpeg): `highpass=f=80, arnndn=m=std.rnnn:mix=1` (RNNoise model from github.com/richardpl/arnndn-models), `equalizer f=220 g=-3`, `equalizer f=120 g=+2`, `equalizer f=3000 g=+3`, `treble g=2.5 f=9500`, `deesser=i=0.45`, `acompressor threshold=-22dB ratio=3`, `agate` soft expander (ratio 2.5, range 0.2), `alimiter`, `loudnorm I=-14:TP=-1`. Measured ~8 dB lower noise floor than EQ/afftdn alone. AI voice replacement/cloning is not available in this environment — offer enhancement and suggest an external tool if she wants a different voice.
- **Music bed**: when none is supplied, synthesize an original warm lo-fi bed (pad + marimba-like pluck arpeggio + soft kick/rim/hat, light convolution reverb, 9 kHz low-pass) at the kit's BPM, normalize to −20 LUFS, `volume=-6dB`, then `sidechaincompress` keyed by the voice (threshold 0.025, ratio 6, attack 30, release 450) → measured ≈23 dB under the voice (within −22/−26).
- **Hook variants**: deliver 3 versions that differ only in the opening title (her methodology: "probar 3 ganchos por ángulo"); only the hook frames need re-rendering.
- **Standard CTAs she uses**: "¿Quieres la skill con la que creé esto?" + pill "Comenta RADAR" (keyword in comments); "Sígueme para más" + pill "@marcie.copy".