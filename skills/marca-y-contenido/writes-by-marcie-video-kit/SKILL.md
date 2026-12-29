---
name: "writes-by-marcie-video-kit"
description: "Use whenever editing, grading, or building any video for the Writes by Marcie brand — applies the official Video Brand Kit (color presets, logo animation, transitions, text/subtitle specs, sound design, safe zones). Do NOT apply for personal/non-brand videos."
---

# Writes by Marcie — Video Brand Kit (v1.0)

Source: "Video Brand Kit para Writes by Marcie" (uploaded PDF). Apply this whenever
Marcela asks to edit, grade, or assemble a video **for the Writes by Marcie brand**
(Reels, talking head, promos, testimonios, YouTube, etc.).

**Do not apply this kit when she says the video is personal / not for the brand**
(e.g. "es para algo personal") — in that case use natural color, no brand fonts,
no logo, no brand transitions, exactly as instructed at the time.

Base spec for every brand video: **30 fps, Rec.709**. Formats: 9:16 (1080×1920,
master/mother format) · 4:5 (1080×1350) · 1:1 (1080×1080) · 16:9 (1920×1080,
multiply all px values by 0.9). Edit in 9:16 first, derive the rest.

## Brand identity in one line
Idea rectora: "el trazo" — everything on screen behaves as if it were being
handwritten: reveals left-to-right, rises gently, settles. Cuts are fast, motion is
clean, **nothing bounces** (except the one explicit Pop-in overshoot, see §08).
Personality: creadora + sabia — cercana, lúcida, con criterio; reads like a warm
editorial magazine, never like a social-media template.

- **Edit style**: clean jump cuts on talking head, cuts on the beat of the voice,
  B-roll shots of 1–2s. Only **one** brand effect per scene.
- **Pace**: dynamic — new shot every 2–4s in Reels, 4–7s in 16:9. First on-screen
  text must appear before frame 15.
- **Movement**: L→R reveals, 24px rises, 92→100% scale-ins. Ease-out always on
  entry, ease-in on exit. No bounces, no spins (Pop-in is the sole exception).
- **Minimalism**: max 2 graphic elements on screen at once (plus text). Negative
  space is part of the frame — leave a third of the frame free on the text side;
  titles live in that third, never over the face.
- **Image treatment**: high-key warm, lifted blacks (never pure black), whites
  pushed toward Cream. Low sharpness, fine grain — never plastic/over-smoothed
  skin (max 15% skin smoothing), never paper/VHS noise/dust/lens flares/bokeh.
  Halation only in Moody/Soft looks (glow 8%, threshold 85%).
- **Skin**: warm natural tones on the skin-tone line of the vectorscope.
- **Grain**: fine (size 1, intensity 6–10%) in every preset.
- **Shadows**: warm-tinted (Ink #241B1D). Graphics drop shadow: 0 8px 24px at
  12% opacity, never pure black.
- **Typography**: Poppins only — Bold for titles, SemiBold for labels, Medium
  for subtitles, Regular for body. **The logo's script lettering is never used as
  a font.**

## Brand colors
| Name | Hex | Use |
|---|---|---|
| Berry | #C3094F | Primary accent: CTA, highlight, lower-third bar, transition panel |
| Coral | #F1555A | Secondary, occasional: emphasis stroke, standalone data point |
| Blush | #F6C4D0 | Soft card backgrounds, titles over Ink |
| Ink | #241B1D | Text on light, outro backgrounds, shadows |
| Cream | #FFF8F5 | Text over video, intro backgrounds — replaces white |

## 02 — Color presets (8 looks, one DNA)
Shared constants across all 8: lifted blacks, contained highlights, fine grain.
Correct each clip's white balance/exposure on its own layer FIRST (until skin is
neutral) — never mix correction and look in the same adjustment. Then apply the
look on top (Premiere: adjustment layer `WBM_LOOK_[NAME]` on V1–V2 with saved
Lumetri preset; CapCut: Ajustar → save as preset; look opacity 70–100%).

1. **SIGNATURE** (default for all brand video: talking head, Reels, testimonials)
   — Lumetri: Temp+8 Tint+4 Contraste−8 Altas−18 Sombras+12 Blancos−6 Negros+14
   Sat 96 Vibrance+10 Faded film 8 Sharpen−10 tinte sombras magenta cálido 10%
   HSL azules sat−15 Grano 8%. Avoid if clip is already very warm (bulb light) → use INDOOR.
2. **CLEAN** — tutorials, screens, product, white backgrounds; max legibility.
   Temp+3 Tint+2 Exp+0.2 Contraste−4 Altas−12 Sombras+8 Blancos+4 Negros+8 Sat100
   Vibrance+6 Faded film 3 Sharpen−5 Grano 5%. Avoid in strong outdoor sun (blows highlights).
3. **WARM** — personal stories, BTS, sunset, cafés. Temp+16 Tint+6 Contraste−6
   Altas−20 Sombras+10 Blancos−8 Negros+16 Sat102 Vibrance+8 Faded film 10 tinte
   altas luces ámbar 12% HSL naranjas lum+5 Grano 9%. Avoid for exact-color product ads.
4. **MOODY** — powerful lines, launch openers, reflection; cinematic. Temp+6
   Tint+6 Exp−0.3 Contraste+10 Altas−24 Sombras−6 Blancos−12 Negros+10 Sat82
   Vibrance−4 Faded film 12 tinte sombras berry 14% Viñeta−0.8 Halation 8% Grano
   12%. Avoid in testimonials/tutorials (loses closeness/detail).
5. **SOFT** — editorial content, quotes, delicate close-ups, Blush backgrounds.
   Temp+6 Tint+8 Exp+0.15 Contraste−18 Altas−20 Sombras+18 Blancos−10 Negros+22
   Sat86 Faded film 18 tinte altas rosa 8% Halation 6% Sharpen−20 Grano 7%. Avoid
   with lots of small on-screen text/screens.
6. **INDOOR** — bulb/mixed window+lamp light. Temp−10 Tint+2 Exp+0.2 Contraste−6
   Altas−10 Sombras+14 Negros+12 Sat94 HSL naranjas sat−8 HSL amarillos sat−12
   Faded film 6 Grano 8%. Avoid with daylight window as main light → use SIGNATURE.
7. **OUTDOOR** — daytime exteriors (tames sky/greens). Temp+6 Tint+4 Exp−0.1
   Contraste−10 Altas−30 Sombras+16 Blancos−14 Negros+12 Sat92 HSL azules sat−25
   lum−8 HSL verdes sat−20 tono+8 hacia amarillo Sharpen−20 Grano 8%. Avoid at
   night/full shade → use LOW LIGHT.
8. **LOW LIGHT** — night, dark rooms, events; recovers without adding noise.
   Exp+0.4 Contraste−10 Altas−16 Sombras+20 Negros+8 Sat85 Temp+4 Faded film 10
   Sharpen−30 Grano 14% (masks noise) + prior denoise (Neat Video / CapCut
   Denoise). It's a rescue preset, not an aesthetic — don't use it by choice.

CapCut field mapping is roughly 1:1 (Brillo/Contraste/Saturación/Exposición/
Luces/Sombras/Temperatura/Tono/Desvanecer/Grano/Viñeta) — see full PDF for each
look's exact CapCut values if needed.

**Before shooting** (pass along if relevant): iPhone Ajustes→Cámara→Grabar video
→ 4K or 1080p @30fps, HDR off, lock exposure/focus (long-press on face), clean lens.

## 03 — Logo animation system
All five share one gesture: a mask sweeping L→R like a pencil tip, minimal scale
for weight without exaggeration. 30fps.

- **Logo Reveal** `WBM_LOGO_REVEAL` · 45f/1.5s — linear L→R mask, 40px feathered
  edge, 12° tilt; scale 96→100% (f0–36); opacity 0→100% (f0–9); ease-out
  cubic-bezier(.22,.61,.36,1); no motion blur; sound: pencil-on-paper stroke 0.8s
  at f0, −22dB. Use for covers, long closes, brand pieces.
- **Logo Intro** `WBM_LOGO_INTRO` · 30f/1s — centered appear, exits toward camera;
  scale in 92→100% (f0–12), out 100→104% (f22–30); opacity in f0–8, out f24–30;
  ease-out in / ease-in (.64,0,.78,0) out; motion blur 180° on exit only; sound:
  soft marimba pluck f2 −20dB + air f22. Enters f0, cuts to hook at f30.
- **Logo Outro** `WBM_LOGO_OUTRO` · 75f/2.5s — reveal L→R f0–24, logo rises 24px
  as CTA enters f18–30; scale 96→100%; fades to Ink 100→0% f60–75; ease-out
  throughout, linear final fade; sound: full sonic signature (chord+stroke) f0,
  −18dB. Ends in Ink black, never a hard cut.
- **Logo Watermark** `WBM_LOGO_WATERMARK` (static) — 96px wide over a 1080
  canvas (≈9%), 160px over 1920. Top-right, inside safe zone. Opacity 55% Cream
  over video / 40% Ink over light backgrounds. Fade in 12f, 1s after the hook;
  fade out 12f before outro/CTA; linear; no sound. Hide during full-screen text,
  CTA, close-up testimonials.
- **Logo Transition** `WBM_TR_LOGO` · 18f/0.6s — Berry circle opens from center
  0→120% of long side; logo Cream scale 90→100% (f4–10); opacity in f4–8, out
  f10–14; ease-in-out (.65,0,.35,1); motion blur 180°; sound: short whoosh +
  pluck at f8, −24dB. **Max once per video**, centered on the cut (9f clip A, 9f clip B).

Build: one comp per animation, 1080×1080, 30fps, transparent background, logo
layer as precomposed PNG `WBM_logo_src` (swap once, updates all five). Export
each as `.mogrt` (AE) with Essential Graphics controls: logo color (Ink/Cream/
Berry), background (none/Cream/Ink/gradient), scale 80–120%. CapCut: export each
AE comp as `.mov` with alpha (or `.mp4` over Cream); if no AE, use logo PNG +
linear mask, 24-frame L→R position keyframe + 20% "Zoom suave" entrance.

## 04 — Transitions (7, one grammar)
Common rules: everything moves horizontally to the **right** (writing direction);
the real cut lands on the center frame; the only panel colors are Berry and Blush.
**80% of cuts in a video should be hard cuts** — these transitions are the
rhythm-marking exception.

- **Principal · Berry Swipe** `WBM_TR_MAIN` · 12f/0.4s, cut at f6 — Berry panel
  with curved leading edge sweeps L→R, covers f0–6, uncovers f6–12; ease-in-out
  (.65,0,.35,1); motion blur 180°; sound: paper swish −24dB. Use: idea change
  within the same topic, between Reel blocks. Avoid: more than 1 per 20s; in
  emotional testimonials.
- **Rápida · Impulso** `WBM_TR_FAST` · 6f (3 in A + 3 in B) — A scales 100→108%,
  B enters 108→100%, no panel; ease-in on A / ease-out on B; motion blur 180°;
  sound: none or micro-click −30dB. Use: talking-head jump cuts to mark rhythm.
  Avoid: max 1 in 3 cuts.
- **Suave · Disolución cálida** `WBM_TR_SOFT` · 10f/0.33s — cross dissolve +
  4px blur peak + +0.1 exposure at center; ease-in-out; sound: none, 10f ambient
  overlap (J-cut). Use: testimonials, B-roll, emotional beats, story endings.
  Avoid: promos or fast music (feels slow).
- **Con logo · Iris Berry** = Logo Transition above (`WBM_TR_LOGO`).
- **Cambio de escena · Push** `WBM_TR_SCENE` · 10f/0.33s — B pushes A left, full
  width; ease-in-out; motion blur 180° + 6px directional blur at center; sound:
  medium whoosh −22dB. Use: place/day/situation change. Avoid: within the same shot/location.
- **Cambio de sección · Capítulo** `WBM_TR_SECTION` · 36f/1.2s (panel 8·text 8·
  hold 12·exit 8) — Berry diagonal panel −12° sweeps L→R; number+title rise 24px
  (f6–14); panel ease-in-out, text ease-out; motion blur 180°; sound: whoosh+
  pluck on hold, −22dB. Use: chapters in educational/YouTube video. Avoid: Reels under 30s.
- **Dinámica · Whip + Flash** `WBM_TR_DYNAMIC` · 8f, 2f Blush flash at 45% —
  whip pan L→R ±30% position + 60px directional blur; expo in-out (.7,0,.3,1);
  motion blur 360°; sound: fast whoosh on the beat −20dB. Use: promos, launch
  announcements, music-driven montages. Avoid: more than 3 in a row; reflective talking head.

Save as: Premiere — panel transitions as AE `.mogrt` (1080×1920 comp with
precomps for 1:1/4:5/16:9) placed on V4 centered on the cut; transform-only ones
(Rápida/Suave/Push/Whip) as an effect preset in `WBM_TRANSITIONS` on a 12-frame
adjustment layer. CapCut — panel as `.mov` with alpha in Mis recursos;
transform-only via native transitions per the specs above.

## 05 — Intro
Brand presence must never delay the hook. In Reels, **max 12 frames of brand
before the voice is heard**.

- **Intro estándar** `WBM_INTRO` · 45f/1.5s — for YouTube, launches, brand
  pieces, over Blush→Berry 135° gradient. f0: gradient fills, sonic signature
  plays (marimba pluck + pencil stroke, −18dB), music starts. f0–24: Logo Reveal
  in Cream, scale 96→100%. f12–24: label "ESTRATEGIA · COPY · PRODUCCIÓN"
  Poppins SemiBold 36px, tracking 14%, rises 24px+fade (or swap for video name).
  f24–36: hold. f36–45: Berry Swipe sweeps L→R, cuts to content at f40, motion
  blur 180°, paper swish −24dB. f40+: first content shot; music ducks to −22dB
  under voice over 12f.
- **Intro ultracorta** `WBM_INTRO_FLASH` · 12f — f0–6: full-screen Berry panel
  with Cream logo at 60% width (static). f6–12: panel exits right with curved
  edge, reveals hook; voice enters f6; sound: short pluck f0, −22dB. Use for
  launch Reels/ads.
- **Intro cero** `WBM_HOOK` · 0f of brand (**recommended for Reels**) — video
  opens on speech immediately. Hook title enters f0–10 (§07). Watermark fades in
  at second 1 (12f fade). Brand is recognized through the look, typography and
  color, not a bumper.

## 06 — Outro
The CTA is an invitation, not a hard sell. One action per video.

- **Video normal** `WBM_OUTRO` · 150f/5s — f0–24: Coral logo reveals over Ink.
  f18–30: CTA Poppins Bold 64px (1920) rises 24px. f30–42: Berry pill with
  web/handle. f60: pill pulses 100→106→100% (12f). f135–150: fade to Ink. Music
  signature resolves at f0, bed fades over the last 30f. On YouTube, leave the
  right third free for end screens.
- **Reel/Short/TikTok** `WBM_OUTRO_REEL` · 60f/2s — no bumper, CTA lives over
  the last shot. f0: Ink 72% protective gradient rises from below (12f). f4–16:
  CTA Poppins Bold 72px (1080) rises 24px. f12–22: Berry pill Pop-in. Sound: soft
  pop −24dB. Ends on a hard cut matching the first frame so the Reel loops.
- **Video promocional** `WBM_OUTRO_PROMO` · 90f/3s — enters with Logo
  Transition. f0–12: deadline label Cream fade. f6–18: offer name Bold rises.
  f18–28: Cream button, Berry text, Pop-in + pop −22dB. f45 & f70: button
  emphasis pulses. Small Cream logo bottom-center. Ends on hold (no fade) so the
  ad shows the CTA through the last frame.

## 07 — Text system
Poppins, sentence case, and only one color word of emphasis at a time. Sizes in
px over a 1080-wide canvas (9:16/4:5/1:1); for 16:9 (1920×1080) multiply by 0.9.
Side margins 80px. Title line-height 1.05, body 1.3. Max 7 words per line.

- **Hook (opening text)** `WBM_TXT_HOOK` — Poppins Bold 88px, tracking −2%,
  Cream. Top third, left-aligned, y=280. Entry: line mask, each line rises from
  110% inside its mask, 10f, 3f stagger, ease-out. Exit: rises 8px+fade, 6f,
  ease-in. Duration: f0 to 2–3s. Max 3 lines, line-height 1.05.
- **Subtítulo (on-screen subtitle line, distinct from captions)** `WBM_TXT_SUB`
  — Poppins Medium 44px, Cream. 24px below the title, same alignment. Entry:
  rise 10f, 6f after the title. Exit: fade 6f with the title. Same duration as
  title. Line-height 1.3, max 2 lines.
- **Título** `WBM_TXT_TITLE` — Poppins Bold 80px, tracking −2%, Cream (Ink over
  light bg). Positioned in the frame's free third. Entry: rise 24px+fade, 10f,
  ease-out. Exit: fade 6f. Duration: min 1.5s + 0.3s per word. Spacing: 24px
  above the subtitle.
- **Subtítulos/Captions (auto captions)** `WBM_CAPTIONS` — Poppins SemiBold
  54px, Cream, Ink shadow 40% (0,4,16). Active word: Blush #F6C4D0 karaoke
  highlight, no outline/box. Centered, y=1180–1320 (above the UI). Entry: per
  phrase, Pop 4f ease-out. Exit: hard cut. Rule: 2 lines max, 32 chars max per
  line; CapCut saved style `WBM_Captions`.
- **Texto destacado (keyword)** `WBM_TXT_KEYWORD` — Poppins SemiBold 56px, Ink
  on Blush box, radius 16, padding 16/32. Beside the face, on the negative-space
  side. Entry: Pop-in 8f (80→103→100%). Exit: scale 96%+fade, 6f. Duration:
  1–2s synced to the spoken word. Limit: 1–3 words.
- **Frase importante (quote)** `WBM_TXT_QUOTE` — Poppins Bold 72px, Cream over
  full-screen Ink or Berry. Centered, max width 880px. Entry: word-by-word rise
  8f, 2f stagger, then Coral highlight under the key word, 10f. Exit: fade 8f.
  Duration: 0.4s/word + 1s hold. Limit: 18 words, once per video.
- **CTA** `WBM_TXT_CTA` — Poppins SemiBold 44px, Cream on Berry pill, 104px
  tall. Centered, y=1320 (9:16) / bottom third (16:9). Entry: Pop-in 8f + pop
  −24dB. Emphasis: one 100→106→100% pulse at 1.5s. Exit: fade 6f. Copy: 2–5
  word invitation, no exclamation marks.
- **Lower third (name)** `WBM_LT_NAME` — name Poppins Bold 40px Ink, role
  Regular 30px Ink 700%, separated by "·". Cream pill container, 88px tall,
  32px padding, shadow 0 8 24 Ink 12%. Position: 9:16 x=80,y=1400 · 16:9
  x=96,y=900. Entry: pill grows in width from the left 10f, text enters with
  line mask 8f (+4f). Exit: reverse, 8f ease-in. Duration: 4s, once per person.
- **Lower third (client/testimonial names)** `WBM_LT_CLIENT` — name Poppins
  Bold 44px Cream + detail Regular 32px. Top-left, y=240, over top protective
  gradient. Entry: fade+rise 8px, 10f. Exit: fade 8f. Duration: first 3s of the
  testimonial. More discreet than the name lower third — the client is the protagonist.
- **Texto de cierre** `WBM_TXT_END` — Poppins Bold 80px Cream over Ink.
  Centered, above the outro logo. Entry: rise 12f. Exit: with the outro fade.
  Duration: min 1.5s. Copy: reference lines from the manual; one invitation.

## 07B — Caption/subtitle presets (save once per app)
All Poppins, centered, no outline, **no emoji**.

- **Signature** `WBM_CAP_SIGNATURE` — default preset. Talking head + educational.
  Poppins SemiBold 54px Cream, line-height 1.15. Active word: Blush color change
  (no scale). Shadow: Ink 40%, distance 4, blur 16. Position: center, y=1250
  (9:16), 2 lines, width 880px. CapCut: Poppins SemiBold, size 9, shadow on,
  Karaoke animation, Blush color.
- **Highlight** `WBM_CAP_HIGHLIGHT` — dynamic Reels with on-screen text. Poppins
  Bold 58px Cream. Active word: Berry #C3094F box behind it, radius 12px,
  padding 4/12. Shadow: Ink 30%, 0 4 12 (text only). Position: center, y=1220,
  prefer 1 line, 3–4 words. CapCut: background-on-highlighted-word style, color C3094F, roundness 40.
- **Pop** `WBM_CAP_POP` — launch ads/promos, music with a beat. Poppins Bold
  76px Cream, tracking −2%. Rhythm: 1–3 words at a time, each enters with Pop 4f
  (80→104→100%). Shadow: Ink 45%, 0 6 20. Position: optical center, y=900–1000.
  CapCut: word-by-word, "Pop" entrance animation 0.1s.
- **Editorial** `WBM_CAP_EDITORIAL` — testimonials, stories, emotional content.
  Poppins Medium 46px Cream, line-height 1.3. Emphasis: Coral #F1555A 6px
  underline sweeping L→R under the spoken word. Background: Ink protective
  gradient 0→72% over the bottom 40%. Position: center, y=1300, 2 lines. CapCut:
  no color animation; underline via "Subrayar" style or an AE .mov.
- **Clean 16:9** `WBM_CAP_CLEAN_169` — YouTube and long horizontal video.
  Poppins Medium 44px over 1920, Cream. Rhythm: full phrase at a time, no
  per-word highlight. Background: bottom protective gradient. Position: center,
  y=960, max 42 chars/line. Premiere: subtitle track → style `WBM_CAP_CLEAN_169`, fade 4f.

**Rules for all captions**: proofread spelling/accents after auto-transcription.
Break lines by meaning unit, not length. Max 2 lines, 32 chars/line. Hide
captions whenever a title, quote, or CTA is on screen — never two texts competing.

## 08 — Animation library (11 gestures, 3 speeds)
Speeds at 30fps: **Rápido 6f · Base 10f · Lento 18f**. Entrances ease-out
cubic-bezier(.22,.61,.36,1); exits ease-in (.64,0,.78,0) and always shorter than
the entrance. AE: Easy Ease, 80% incoming influence / 20% outgoing. Save each as
an `.ffx` preset in `WBM_ANIM` and as a favorite animation in CapCut.

- **Pop-in** `WBM_A_POP` — scale 80→103→100%+opacity, 8f. The **only** animation
  with overshoot (3%). Labels, CTA, keywords.
- **Fade** `WBM_A_FADE` — opacity 0→100%, 10f, linear. Watermark, phrase
  captions, secondary elements.
- **Slide** `WBM_A_SLIDE` — 48px shift from the left + fade, 10f. Lists, steps, lower thirds.
- **Scale** `WBM_A_SCALE` — 92→100% + fade, 12f. Logos, cards, inserted images.
- **Reveal** `WBM_A_REVEAL` — L→R mask, 40px feathered edge, 18f. The brand
  gesture: logo, section titles.
- **Rise (line mask)** `WBM_A_RISE` — text rises 110% inside its mask, 10f, 3f
  per-line stagger. Hooks and titles.
- **Swipe** `WBM_A_SWIPE` — fast 6f horizontal move with motion blur. Card/data change.
- **Highlight** `WBM_A_HIGHLIGHT` — Blush marker at 38% height sweeps L→R under
  the word, 10f, after a 4f read delay.
- **Emphasis** `WBM_A_EMPH` — pulse 100→106→100%, 12f, **once only** — never looped.
- **CTA** `WBM_A_CTA` — Pop-in 8f + one emphasis pulse at 1.5s + pop −24dB.
- **Icon** `WBM_A_ICON` — stroke icons (Lucide 1.5px as substitute): trim path
  0→100% in 10f, or 24px slide. Always Ink or Cream. **Icons, never emoji.**

## 09 — Sound design
Identity: paper, pencil, wood — someone writing. Sounds live in project folder
`10_SOUND_FX` as WAV (`wbm_*.wav`); normalized to peak, so pull each down to its
target level below.

| Sound | Level | When |
|---|---|---|
| `wbm_logo_signature.wav` (pencil + marimba arpeggio) | −18dB | Intro estándar, Logo Reveal |
| `wbm_pluck.wav` | −20dB | Logo Intro, intro ultracorta, section-transition hold |
| `wbm_pencil_scribble.wav` | −24dB | Section title reveal, quote highlight |
| `wbm_swish_paper.wav` | −24dB | Berry Swipe (default transition sound) |
| `wbm_whoosh_soft.wav` | −22dB | Push scene-change, logo transition, chapter |
| `wbm_whoosh_fast.wav` | −20dB | Whip+Flash in promos, placed 4f before the cut |
| `wbm_pop.wav` | −24dB | CTA entrance, keywords, Pop caption (first word only) |
| `wbm_click.wav` | −28dB | Lists/steps entering one by one, max 3 in a row |
| `wbm_text_tick.wav` | −30dB | Opening hook (once) or a numeric stat — never in captions |
| `wbm_outro_chord.wav` | −18dB | Normal + promo outro, resolves the piece over the logo |
| `wbm_room_tone.wav` (loop) | −40dB | Fill silence between jump cuts so audio doesn't feel "cut" |

**Mix levels**: voice −14 LUFS integrated, peaks at −1 dBTP (IG/TikTok/YouTube
standard). Music under voice: −22 to −26dB; music alone: −16dB. SFX: −20 to
−30dB, always under the voice.

**Don't over-saturate**: max 1 SFX every 2 seconds, never over a keyword. Not
everything needs sound — captions and watermark stay silent. Only whoosh if
there's an actual moving transition. Sonic signature max twice per video (intro
+ outro). If the music has strong percussion, drop the clicks and keep only whooshes.

**Music**: no fixed pick — functional criteria. Talking head/testimonials:
acoustic pop or warm lo-fi, 80–100 BPM. Dynamic Reels/promos: minimal pop /
soft electronic, 110–128 BPM. Commercially licensed sources: Artlist, Epidemic
Sound, or CapCut's library (verify commercial use). Cut on the beat.

## 10 — Master template structure
Project `WBM_MASTER_v1.prproj` (or a CapCut `WBM_MASTER` project) is never
edited directly — duplicate it per video (`AAAA-MM-DD_WBM_nombre`).

Sequence tracks (top to bottom): V8 safe-zone guide (disabled on export) · V7
Watermark · V6 Captions · V5 Textos/Lower thirds/CTA · V4 Transitions (.mogrt)
· V3 Look (adjustment layer) · V2 B-roll · V1 A-roll (talking head)+Intro+Outro
· A1 Voice (−14 LUFS) · A2 extra voice/testimonials · A3 SFX · A4 Music
(ducking on) · A5 Ambient.

Workflow per new video: (1) duplicate master, import clips to `01_CLIPS`; (2)
A-roll on V1, B-roll on V2, cut silences; (3) normalize each clip, then stretch
the right `WBM_LOOK_*` adjustment layer over V3; (4) if the logo changed, swap
only `WBM_logo_src.png` — all mogrts update; (5) drag text/lower-third/CTA
graphics to V5, edit copy; (6) generate captions, apply the matching
`WBM_CAP_*` style, check accents; (7) place transitions on V4, intro at the
start, outro at the end, add SFX+music; (8) disable V8, export with the
format's `WBM_*` preset, duplicate the sequence for other formats.

Export presets: `WBM_REEL_1080x1920_H264_16Mbps` · `WBM_YT_1920x1080_H264_20Mbps`.

## 11 — Safe zones per format
Edit 9:16 first, derive the rest. All text/logo/CTA must live inside the safe
area. Animation distances (24px rise, 48px slide) are computed on the short
side, so they're equal across formats; transition panels cover the long side +20%.

- **9:16 (1080×1920, master format)** — top 250px and bottom 480px reserved for
  UI; right 160px for icons. Captions at y=1180–1320.
- **4:5 (1080×1350)** — 80px margins. The profile-grid crop cuts the sides:
  nothing important in the outer 45px. Titles at 90% of the 9:16 size.
- **1:1 (1080×1080)** — 80px margins. Center the face, reduce titles to 80% so
  they fit in 2 lines.
- **16:9 (1920×1080)** — 96px side margins, 80px vertical. Text in the left
  third, person on the right. On YouTube, leave the last 20s' right third free
  for end screens.

## Notes on Marcela's own reference clips (context, not a rule)
Her iPhone reference clips are 1080×1920 shot outdoors; her raw footage tends to
run over-sharp with saturated blue sky (typical mobile processing) — the
OUTDOOR preset exists specifically to tame that (pulls sharpness and blue
saturation down). Any non-brand serif text she's used before is NOT part of the
kit — brand text is Poppins only.