## 7. Integrated narration per clip

For each reviewed image:
Verify its ledger confirms the story's same master character reference was used. If a visible reference selector remains present, keep that master selected.

1. Enter its regular visual motion prompt.
2. Select Narration Video (Choose my Audio); keep Advanced Mode off.
3. Click Create Video to open integrated narration/TTS.
4. Choose CloneVoice, then System Voice, then the selected voice.
5. Enter only this scene's narration in the dedicated TTS box.
6. Create/generate audio within the dialog.
7. Confirm audio generation is ready using the visible status and duration; do not preview or listen to each speech output during submissions.
8. Use the preplanned narration targeting natural 3–5 seconds; defer speech-output quality review until the final review pass.
9. Generate the video with that selected audio.
10. Record the submission/job ID immediately and prepare the next image in the same generation panel while this video renders. Track completion and actual duration later without blocking the next submission. Generate once; retry only confirmed failure or clearly unusable output.

Confirm generation status and actual clip durations using available controls or metadata. Keep the integrated narration associated with its clip; if audio and video are separate, preserve their alignment. Detailed listening, synchronization, motion and endpoint review are optional in fast production mode. Do not claim checks that were not performed. Retry only confirmed failure or clearly unusable output, and do not fall back to standalone CloneVoice downloads or another provider.


### V4 fallback if integrated narration is unavailable
Check existing jobs first. Use Import Media → Text to Speech Integration → CloneVoice.ai → Category System → selected narrator → Import Speech. Generate the connected narration once, measure duration and map visuals to the words. For each reviewed image leave Narration Video and Lipsync HD off, enable Advanced Mode, video enhancer off, Video Only (No Sound) on and Manual Video Length between 3 and 10 seconds. Put silent visuals on track 1 and narration on track 2 at 00:00. Align visuals, preserve complete speech, and trim visual surplus to the audio endpoint. The documentary dev run supports this route; Stickman end-to-end fallback remains untested. Report which narration route was used.
## 8. Assembly and completion
Before adding any clips, create or select a clean project in the requested ratio and save it under a unique name using Save Project As (or the naming dialog on first Save). After the concurrent submissions finish, open Media Library → My Media → My AI Videos. Match each completed video to its scene using the recorded job/asset ID and identifying title; do not rely on newest-first library order. In planned story order, right-click that video's library thumbnail/card and choose Add to Timeline from the context menu. Verify that one new clip appears on the intended video track before adding the next scene. Add each scene exactly once; if a click times out or its result is unclear, inspect the timeline before clicking again to prevent duplicates. Keep each clip’s integrated narration attached, or follow Section 7’s separate narration alignment if the fallback was used. After all scenes are added, run Auto Align Clips on relevant populated tracks, verify clip count, story order and timing, then save the project and confirm the save.

Use a clean project in the requested ratio and Save Project As under a unique title before editing. If an empty new project has no Save As option, verify the first Save opens a naming dialog. V4 exposes New, Open and Save in the top bar, with Save dropdown. Never overwrite the loaded project. Place accepted clips once each in story order from 00:00. Keep narration associated with its clip; avoid duplicate playback if the output already contains it. Preserve complete speech. Check joins for continuous narration, visual progression, consistent characters/geography, and gaps.

Assemble from the planned scene sequence and reviewed source images. Verify timeline order, clip count, durations and timing boundaries. Detailed endpoint-to-start comparison, full playback and frame-level continuity review are optional in fast production mode. Do not regenerate clips for minor continuity differences. Auto Align closes timing gaps; it does not prove visual or audio quality.

For separate tracks, verify each pair's start/end at editor precision; trim only surplus visual tail when needed. Do not cut or time-stretch accepted speech. After final fitting, press Auto Align Clips on every relevant populated track, then verify there are no gaps, overlaps, shifted narration, or duplicate playback. Check final audio/video endpoints when separate.

Replace only clips with confirmed generation failure or clearly unusable output. Preserve prior successful assets, verify affected timeline positions, run Auto Align after final adjustments and save again. Respect mandatory deletion confirmation when applicable.

Measure the assembled timeline after Auto Align. Verify intended clip count and order, no timing gaps or duplicate playback, and a visibly successful save. Honor an explicit user duration; otherwise a complete story has no minimum or maximum runtime gate. Detailed motion and audio QA are not required to continue when inaccessible; report the limitation. Proceed to export.

Completion evidence must match the claim: generation requires a completed asset; editing requires the intended clips and integrated narration in the correct timeline order; saving requires visible confirmation for the correct project; export requires the expected item or file to exist and open. Report title, ratio/style, voice, scene count, measured duration, integrated narration route, Auto Align status, save and export status. State that source images were reviewed and detailed motion, continuity and audio quality were not fully verified unless those checks actually occurred. Never infer a security flag from a generic technical error.

## 9. Final export

After final assembly, Auto Align and verified save, click Export Video. Use MP4, Full HD/1080p and High quality when available within the existing account; retain the project's chosen 9:16 or 16:9 ratio. Do not purchase an upgrade. Use the closest included setting if a preferred quality is unavailable without payment and report it. Submit export once, record its status and wait for completion. Check existing exports before retrying an uncertain submission. Open the completed item in My Videos or the product's export results, verify that the exported item/file exists and opens. Do not claim successful export from a submitted job or clicked button alone. Report the saved project, actual runtime, ratio, voice, scene count, exported item/file and any QA limitations. If export fails after 2–3 informed recovery approaches, preserve the saved project and report the observed export blocker. Public-gallery publishing is not part of export.

See docs/troubleshooting.md for recovery. If a progress box offers Close and Stop, close it and let the export finish. Report a queued export with resume steps if completion cannot be observed.

END OF PLAYBOOK — Stickman Story — v4.0.0-rc1 — Sections 0–9 complete.
