# Review 8 — word-by-word karaoke subtitles

The active word is highlighted gold on both the canvas export and mobile caption overlay. Previous words are white, upcoming words grey. Word timing is computed on demand from character-weighted cue duration, not detected from speech. It can run ahead or behind the narration. Adjust each cue start/end in the existing editor and CONFIG; global CONFIG.wordHighlight.offsetSeconds (also a UI control) advances or delays the highlight. Positive values advance it. No thousands of word timing entries or heavy font dependencies are added.

All 155 verbatim cues, 106 visuals and 54 unique real clips remain unchanged; source assignments are still at most twice.

# Current review 7d — subject correction

106 editable visuals: **73 real-footage slots + 33 original animated explanation slots, 54 distinct active real sources, maximum two assignments per source**. Previous review counts below are historical.

The final Namib shots now show Namibian dunes rather than stars. Water/canal passages use new animated Luni/Indira Gandhi Canal schematics, and Okavango uses an animated delta-flow explanation instead of unrelated orbital footage. A Welwitschia schematic is explicitly labelled as an illustration, not real plant footage. All schematics are conceptual, not surveyed maps or measured reconstructions.

155 verbatim Roman Urdu narration cues retain REHAN/ZOYA names. Cue times remain approximate and individually editable, not acoustically verified. Mobile 390px captions and a mixed-audio MP4 test are subject to review; full-length device export is not claimed tested.

# Review 7 — exact narration subtitles and subject footage

**106 visual slots, 78 footage slots, 28 animated explanation slots, 57 distinct real sources. Maximum source assignment: twice.**

155 subtitle cues preserve every word of the owner-supplied 35-paragraph script, with REHAN / ZOYA names. The original script is kept unchanged in this repository. Cue times are estimates from the owner's approximate bracket timestamps, NOT acoustically verified alignment. Each cue is editable in CONFIG.subtitleCues and the Roman Urdu cue editor (browser-local save and JSON download). 18 chapter starts now follow that script.

Phone repair: system Arial fallback, contrasting canvas subtitle backing, and a mobile HTML overlay at 390px. Canvas captions are burned into exports.

New screened moving sources: Egyptian camel caravan (illustration, not Arabia), Bolivian flamingos (illustration, not Kutch), fossil handling (not proven Gobi), coastal fog (not proven Namibia), and actual Great Indian Bustard. Source-location labels remain visible. A candidate Okavango time-lapse was static when inspected and was rejected. Luni, canal, Welwitschia and Okavango passages use original explanatory motion where no suitable moving source was established; no wrong species is substituted.

### Licenses and credit
All credits, source URLs, license URLs, modifications and assigned slots are in collection.json. New Pexels material uses the Pexels License. Great Indian Bustard call: Shiv's fotografia, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Great_Indian_Bustard_call.webm ; https://creativecommons.org/licenses/by-sa/4.0/ . Source sound muted; trimmed/graded with overlays. Adapted material retains the same ShareAlike license; this project does not claim exclusive ownership or unrestricted licensing of that material. Review ShareAlike obligations before distributing a final combined film.

New moving media adds about 3.12 MB streamed on demand. Prior active Pexels transfers total 66,903,845 bytes, with NASA/Commons media and 7,404,190-byte narration additional. Full viewing can exceed 80 MB; this is not an offline-small download. Only current/next footage is loaded. Low-resolution streams keep the repository light.

Facts and script figures are owner narration, not independently verified here; captions are deliberately verbatim. Exact line sync and the full 10:17 export still need owner listening/device review. No YouTube upload has been made.

# Review 6 — clip limit and phone subtitle repair

Current plan: **106 slots = 74 real-footage slots + 32 animated explanation slots; 52 unique real sources, maximum two uses per source.** The source-level counts and slot starts are in collection.json / reuseAudit. Geographic footage is kept with its region; broad climate shots are marked illustrative. Salt-flat explanation uses original animation rather than mislabelled sand footage.

## Narration subtitles pending script
The existing summary lines are explicitly PLACEHOLDERS, not the words of the narration. Exact Roman Urdu subtitles require the owner narration script. Add individual `{start,end,text}` cues in `CONFIG.subtitleCues`; cues are independent of the 106 visual slots.

Phone repair: removed remote Nastaliq font dependency; larger wrapped Arial/system-font canvas subtitles with solid backing; a separate 16px white-on-dark HTML subtitle overlay at widths up to 600px. Export includes the canvas subtitles.

32 original animated explanations use moving parallax terrain, wind trails, thematic diagrams and a moving world-map layer. They are labelled illustrative, not real measured geographic data. This avoids repeating real clips more than twice when no suitable regional shot is available in the screened collection.

All earlier review notes below are historical and superseded by these current counts. Full 616.96-second export remains unverified.

# Desert film — motion-screened review 5

Current audit: **63 candidate sources, 52 active real-video sources, 106 editable visual slots**. Seven former sources and four new candidates are excluded from playback for insufficient visible motion. The audit register retains them for transparency, not as usable collection claims.

Active Pexels SD remote files total 66903845 bytes; NASA/Commons remote files and local narration/footage are additional. Clips stream on demand; these remote files are not committed to this repo. Slow data can cause buffering. The recorder pauses with the narration while waiting for footage.

Six new candidates were watched completely; only the road-grid drone sweep and Ouarzazate oasis pan were accepted. The opening now uses a previously screened moving drone shot rather than near-static sand ripples.

Review limits: subtitles are editable Roman Urdu summaries, not a verified transcript; all 106 timings are approximate, not speech-aligned. Geographic illustrative shots are labelled; not every shot depicts its named chapter location. NASA RATS footage is Arizona research context, with original source audio muted and NASA broadcast overlay retained. The full 616.96-second export is not yet certified.

# SEHRA — Footage-first review 2

Latest review changes: 57 distinct video sources drive 106 editable visual slots across 616.96 seconds / 18 chapters. Full-frame footage replaces the old procedural visual backbone. Roman Urdu key-line summaries, chapter titles, a pulsing world locator, quick cuts/sweeps/wipes, procedural score and ducking remain.

## Size and streaming
50 Pexels SD files were fully fetched with CORS access: 69,256,702 bytes total; largest 5,512,763 bytes. They stream on demand, with only current/next video elements loaded. Six NASA videos (three local, three remote) and one local CC0 Teri landscape bring the collection to 57 sources. Existing local narration/media is about 12.2 MB; full streamed viewing requires additional data and CDN availability. No 50-file bulk download on launch. No file over 100 MB was added.

## Review limitations
These are editable topic summaries, NOT a verbatim transcription or confirmed line-aligned subtitles. Each slot start/source/in-point/crop/transition/subtitle is in CONFIG.visuals. The page offers per-slot time/text editing, browser-local saving and JSON download. Listen and tune before publishing. Exact Rub al-Khali/Kalahari ground locations are not established; Saudi/African clips are illustrative and labeled. Pexels metadata/licenses and all 50 download URLs were checked; full individual visual screening of every source remains pending. NASA Desert RATS equipment/spacesuit tests (Arizona, 2004) are now included as explicitly labeled research-context footage. Source: https://commons.wikimedia.org/wiki/File:KSC-04-S-00323_(ksc_092204_desertrats).webm . NASA Kennedy Space Center; PD-USGov-NASA. Only watched 7–15s footage is used; original soundtrack/music is muted. This is not claimed to depict a named desert in the narration. No speaker names are invented; the narrator is the owner's voiceover.

## Rights
Per-source URLs, creator credits, licenses and chapter usage: collection.json. Pexels License https://www.pexels.com/license/ permits free use/modification in websites/apps/video; no stock-platform redistribution or implied endorsement. The public CDN files are streamed, not resold as stock. NASA material: public-domain crew footage, credit Earth Science and Remote Sensing Unit, NASA Johnson Space Center; no endorsement. Teri sands CC0 is Tamil Nadu illustrative footage, not claimed Sahara.

## Style
Owner's later documentary sample is now the master style: real moving landscapes, Roman text, locator map, bold chapter cards, fact-style flow. No unlicensed reference footage was copied. His existing source engines remain archived/adapted as documented below; archived preset counts are not video-clip counts.

---

# SEHRA — World Desert Atlas

Reviewable 16:9 animated documentary studio for the owner's 616.96-second worldwide-deserts narration. Repository name is historical: this is NOT an Arabia-only film or Fikr_e_Akhirat_77 release. Nothing has been uploaded to YouTube.

## Open / export
GitHub Pages: https://mohdsohailbaig786-lab.github.io/arabia-harakat-film/

Roman Urdu controls: Chalayein, Dobarah, Bina audio preview, Video download karein, 5 sec test export. Default narration is the owner's geography-audio-01-2026-11-29.mp3, copied with permission from https://github.com/mohdsohailbaig786-lab/geography-audio . Local audio selection overrides it without uploading the file. Duration auto-detects; seek and +/-0.25 second sync nudge are provided. Browsers require a tap to play sound.

Export is real time (about 10:17), 960x540 at 24fps target, 1Mbps video and 128kbps audio. MP4 is preferred when MediaRecorder supports it; otherwise the actual WebM format is offered, never a renamed WebM. Narration, original score and SFX share the recorded Web Audio mix. Music/SFX can be disabled. Keep the tab visible and phone awake; interruption is reported. Test first on Redmi 8: full-film export and sustained frame rate on that physical phone are not guaranteed. External map libraries/data/font need internet on first load. Media loads lazily; low-resolution clips deliberately keep data costs small.

## Collection FIRST
The deserts-themed collection was assembled and its live register checked before final desert-edit integration. See [collection.json](collection.json): every media file, source, rights, credit, intended use; archived engine source snapshots; new renderer, sound and editable presets. 216 archived presets are NOT 216 rendered clips. This is a comprehensive collection for this film's planned topics, not every asset on the internet.

- motion-graphics-pack: 108 Satr-e-Noor presets, 12 families x 9; archived source and adapted diagonal wipe / ink-ivory-copper typographic vocabulary.
- map-motion-studio: 108 map studies (96 country / 12 historic); archived source, map/camera/locator treatment adapted.
- arabia-video: eight-scene framework, globe/map/dune/particles/local-audio workflow adapted. Old Arabia narrative replaced.
- madinah-video: typography and local-voice studio reference; archived source, not a claim every engine is reused.
- ghazwat-video: inspected offline Python renderer, not used in browser.
- image-library: inspected; no still photos used.

All are the owner's repositories under https://github.com/mohdsohailbaig786-lab . Existing repositories remain read-only. New work: six-desert locator plan, layered dune/cold/salt/green/fog/oasis habitats, water-balance/types diagrams, animated labels, transitions, and original procedural score/SFX. Maps and terrain are explanatory illustrations, not surveyed desert boundaries.

## Editable timeline / honest sync limits
CONFIG in index.html holds Urdu/Roman text, start times, centers, colors, audio and shot duration. Cuts vary with six-second subshots, map match cuts, directional sweeps, diagonal wipes and continuously moving parallax layers. Approximate section cues are not word-aligned transcription. Review and adjust to the narration; no claim of exact narration-beat synchronization.

- 0s: 0
- 33s: 33
- 83s: 83
- 142s: 142
- 180s: 180
- 235s: 235
- 265s: 265
- 282s: 282
- 304s: 304
- 325s: 325
- 355s: 355
- 389s: 389
- 431s: 431
- 464s: 464
- 485s: 485
- 537s: 537
- 577s: 577
- 610s: 610

Total: 616.96 seconds. Sahara, Rub al-Khali, Thar, Gobi, Kalahari and Namib are covered, with a hook and closing. No literal “space sound” claim: ambience is designed, not recorded in space.

## Reference editing analysis
Read-only reference: https://youtu.be/cDf98hISlDA . Onscreen title observed around 32s: “50 Most Incredible Geography Facts That Will Leave You Speechless”; branding appears as GeoMap Unveiled. Exact platform metadata could not be independently confirmed. Landscape 16:9, opening map zoom, fast fact montage, approximately 15–30-second fact units, map/real-footage/diagram alternation, quick cuts and whip movement, bold white/yellow typography, blue-ocean/earth-tone palette and energetic narration. This project adopts a moving documentary vocabulary, not the reference's footage/music or copyrighted edit. Its slower Urdu narration and Nastaliq headings require adaptation; it is not an identical replica.

## Footage rights and exact usage
All video sources are muted. Uniform navy/copper grade, grain and vignette unify the sources.

- [Day Pass down the Red Sea](https://commons.wikimedia.org/wiki/File:Day_Pass_down_the_Red_Sea.ogv): NASA ISS Expedition 29, 17 September 2011, public domain; 3–11s, orbital Arabia/Red Sea context only. Local nasa-red-sea-240p.webm, 289,713 bytes.
- [Western Europe to the Arabian Peninsula](https://commons.wikimedia.org/wiki/File:Western_Europe_to_the_Arabian_Peninsula.ogv): NASA ISS Expedition 29, 21 October 2011, public domain; 18–26s, Arabia orbital context. Local nasa-arabia-night-240p.webm, 1,018,862 bytes.
- [Evening Pass over the Sahara Desert and the Middle East](https://commons.wikimedia.org/wiki/File:Evening_Pass_over_the_Sahara_Desert_and_the_Middle_East.ogv): NASA ISS Expedition 29, 6 October 2011. [Official NASA listing](https://eol.jsc.nasa.gov/beyondthephotography/crewearthobservationsvideos/Africa.htm). Only 3–7s used for Sahara, excluding title cards and later Middle East. Local nasa-sahara-240p.webm, 451,169 bytes.
- [Teri sands](https://commons.wikimedia.org/wiki/File:Teri_sands.webm), L. Shyamal, 2022, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). 1–14s, general sand/vegetation illustration, explicitly labeled TAMIL NADU; not represented as footage of a narrated desert. Local teri-sands-cc0-240p.webm, 3,042,814 bytes.

NASA credit: Earth Science and Remote Sensing Unit, NASA Johnson Space Center; ISS Expedition 29 crew. [Official crew imagery/video reuse FAQ](https://esrs.jsc.nasa.gov/FAQ/) permits free use including commercial reuse, subject to noted exceptions and credit; no NASA endorsement is implied. All selected portions contain moving landscapes, not people. Commons delivery is used for compressed public-domain copies; official NASA source/policy were checked.

## Music / software / data
The new procedural sine-pad score, filtered-noise ambience and transition sweeps are original work dedicated CC0-1.0. No third-party commercial music or field recordings. Narration RMS ducks the score; final perceived mix should be checked on headphones/phone. This CC0 dedication does not relicense the owner's narration or adapted repository code.

Natural Earth maps: public domain, https://www.naturalearthdata.com/about/terms-of-use/ . Credit: Made with Natural Earth. No warranty of geographic accuracy.
D3 7.9.0, Copyright 2010–2023 Mike Bostock, ISC: https://cdn.jsdelivr.net/npm/d3@7.9.0/LICENSE . topojson-client 3.1.0, Copyright 2012–2019 Michael Bostock, ISC: https://cdn.jsdelivr.net/npm/topojson-client@3.1.0/LICENSE . Preserve their copyright/permission notices when redistributing. Noto Nastaliq Urdu, Noto Project Authors, SIL OFL 1.1: https://raw.githubusercontent.com/notofonts/nastaliq/main/OFL.txt . Fonts and libraries remain linked to their upstream distributions.

## Review state
This is a browser-rendered film project, not a pre-rendered ten-minute MP4. A short export is the verification target; full-length mobile rendering and exact speech-aligned cuts remain owner-review items. Nothing is submitted to a video platform. Owner review is required before considering the task closed.
