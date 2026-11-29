# Review 9 — topic tags and Tez Export (beta)

73 editable CONFIG.topicTexts entries follow the supplied narration script: place/species/phenomenon names and figures. Times are estimates, not speech alignment; figures repeat the script and are not independently fact-checked. position accepts upper-left or mid-left; documentary style uses a gold rule. Captions remain verbatim with estimated character-weighted highlighting.

## Tez export — film dekhna zaroori nahin
Tap **12 sec Tez test** first, then **Tez Export (beta)**, leave the tab open, and use the download link when ready. It renders a virtual clock and seeks footage frame-by-frame, not real-time playback. Internet, clip seeking and device speed may make it faster OR slower than real time. Cancellation is available. On unsupported WebCodecs/H.264 browsers, use **Normal Export (real-time)**. Physical Redmi 8 support and full-length export are not verified. Full export requires considerable RAM for decoded/offline mixed audio and the in-memory MP4; low-memory phones can fail.

Fast quality defaults: SAME 960x540 canvas as normal, 24fps, H.264 2.5Mbps vs normal MediaRecorder 1Mbps; audio 128kbps. No silent resolution downgrade. CONFIG.fastExport is editable; width/height must match the canvas attributes or export stops with a clear error. Higher bitrate cannot create detail absent in SD source clips. AAC is tried first; this browser uses Opus inside MP4, whose compatibility varies by player. The offline mix contains narration, ducked original score, wind and transition effects.

Fast module lazy-loads only on tap (about 80KB). It vendors **mp4-muxer 5.2.2**, MIT, copyright Vanilagy. Full MIT notice is included at the top of fast-export.js. Source: https://github.com/Vanilagy/mp4-muxer/tree/v5.2.2 . No CDN required for the encoder module.

Browser short tests: 12s virtual film exported with mixed audio and moving footage; only short tests, not a full 616.96s encode, have been verified. Word boundaries remain estimated and require listening review.

---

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
