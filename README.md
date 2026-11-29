# Arabia — Harakat Atlas (review draft)

Standalone geography film studio, not a devotional-channel release. Live: https://mohdsohailbaig786-lab.github.io/arabia-harakat-film/

## Khulasa / istemal
Chalayein se narration aur mixed soundtrack chalte hain. Default geography-audio-01-2026-11-29.mp3 isi repo mein hai: 616.96 seconds, mono 44.1 kHz, 7,404,190 bytes. Source: https://github.com/mohdsohailbaig786-lab/geography-audio . Local audio input override hai; file server ko upload nahin hoti. Timeline aur ±0.25s nudge maujood hain. Music / SFX OFF se narration-only playback/export. NASA OFF slow phone ke liye.

Pehle 5 sec test export karein. Video download karein full real-time render hai: taqreeban 10 min 17 sec, tab khula aur screen on rakhein. MP4 supported ho to MP4, warna asli WebM (extension rename nahin). 960x540, 24fps target, 1Mbps video +128kbps audio. Full export takreeban 87 MB ho sakta hai; memory/thermal limits phone par depend karti hain. Physical Redmi 8 par test nahin hua. Camera and all maps animate; no still-photo slideshow.

## Reference editing analysis
Read-only reference https://youtu.be/cDf98hISlDA . Onscreen title inferred at ~32s: “50 Most Incredible Geography Facts That Will Leave You Speechless”; onscreen channel branding ~47s: GeoMap Unveiled. Metadata title/channel not independently retrieved. Landscape 16:9, hence this studio 16:9. Opening map push-in, quick montage, geography facts in roughly 15–30s units, maps intercut with terrain footage and diagrams; quick cuts/whip movement, white sans-serif labels and yellow emphasis, blue oceans and green/brown land, energetic explanatory narration. Only editing language adopted; no reference footage/audio copied.

This is an adapted review edit, not a claim of frame-exact reproduction or final narration-beat alignment. The geography narration has not been transcribed. Chapters below are proportional estimates from the older Arabia eight-scene 228s structure; they MUST be checked against the actual words. A six-second subshot cadence adds moving maps, parallax layers, wipes and directional sweeps, but is not speech-verified.

## Editable scene plan
Edit CONFIG starts / duration / Urdu / colors and SCENES Roman Urdu text in index.html.

|Start seconds|Chapter|
|---|---|
|0|Ibtida / Arabian peninsula hook|
|35.18|Jazeerat-ul-Arab / three seas|
|119.06|Hijaz / Makkah and Madinah|
|205.65|Rub al-Khali / dunes|
|292.24|Trade routes / Yemen–Hijaz–Sham and Misr|
|376.13|Red Sea / orbital footage and illustrative sea layers|
|446.48|Historic locations / Badr, Uhud, Khandaq|
|549.31|Closing / geography context|

Routes, reef points and landform cross-sections are illustrative, not survey data or historical border reconstructions. Modern Natural Earth boundaries are reference only. Geographic facts and section sync need owner review before publication.

## Comprehensive collection and actual reuse
collection.json is the structured asset register, with source, permission/license, credit and use per asset. It archives the full source of the 108-entry Satr-e-Noor collection (12 engines x9 variations) and the 108 map studies (96 country +12 historic studies). These are reusable presets, NOT 216 individually rendered clips and NOT all 216 inserted into this film. Existing repositories remain unchanged.
- arabia-video: eight chapter framework, globe, maps, dunes, routes, markers adapted.
- motion-graphics-pack: diagonal wipe and ink/ivory/copper visual language adapted.
- map-motion-studio: study collection archived; geographic motion vocabulary/historic locations reused through Arabia renderer.
- madinah-video: Nastaliq/local-audio workflow inspiration, not wholesale code reuse.
- ghazwat-video: offline Python renderer inspected, not used in browser.
- image-library: inspected, no still photographs used.
All six source repos: https://github.com/mohdsohailbaig786-lab (append repository name). Owner authorized reuse; this does not relicense their entire codebase.
New: moving Urdu title/atlas reticle, light sweep, parallax terrain/sea sections, subshot editorial cadence, compact footage integration, mixed-audio export and original sound design.

## Footage rights / credits
NASA / ISS Expedition 29 crew, public domain according to the per-file Wikimedia Commons PD-USGov-NASA records:
1. Day Pass down the Red Sea, 17 September 2011: https://commons.wikimedia.org/wiki/File:Day_Pass_down_the_Red_Sea.ogv . Local 240p derivative 289,713 bytes; moving segment 3–11s only.
2. Western Europe to the Arabian Peninsula, 21 October 2011: https://commons.wikimedia.org/wiki/File:Western_Europe_to_the_Arabian_Peninsula.ogv . Local 240p derivative 1,018,862 bytes; moving segment 18–26s only.
Opening/end title cards excluded. No people/faces in the selected segments. NASA credit is attribution, not endorsement. **Official NASA/eol/images/svs pages repeatedly failed through the browser network. Official per-clip terms verification remains unresolved; Commons per-file public-domain evidence was checked.** Do not mistake this for verified official NASA permission.

Other free material: Natural Earth public-domain maps, official terms https://www.naturalearthdata.com/about/terms-of-use/ . Made with Natural Earth. D3 7.9.0 and topojson-client 3.1.0 ISC; Noto Nastaliq Urdu SIL OFL 1.1. CDN/font availability requires internet. NASA clips and narration are local to this repo; no heavy image collection loads on startup.

## Sound design / new scope
Owner explicitly requested documentary music and sound effects for this standalone geography project. No commercial music or third-party SFX recordings are used. The new procedural score and SFX are original: slow sine-pad harmony, seeded filtered-noise desert wind/water-like ambience and brief transition sweeps. They are illustrative sound design, not recordings of space or actual locations. Newly authored score/SFX dedicated CC0-1.0; this dedication does not cover owner narration, adapted engines or other third-party assets. Narration RMS ducks the score; checkbox disables music/SFX. All connect to one WebAudio mix captured by MediaRecorder alongside canvas. Final subjective balance still needs listening review.

## Review state
No YouTube upload or social publication. Only this new repository changed. Owner review required before task closure. Timing/phone/performance/export results must be reported honestly; a short successful test is not proof of a complete 616.96s render. This project is not yet a verified final professional edit.
