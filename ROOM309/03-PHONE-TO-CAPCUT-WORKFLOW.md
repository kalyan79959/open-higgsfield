# Android-only production workflow — Room 309

## Zero-budget operating rule
The repo/studio UI can be self-hosted without a studio subscription, but provider generation calls still require a supported API key and may cost credits. Do not assume a free API or unlimited generation. If there is no free credit available, use still images + CapCut keyframe motion, sound design and cuts. This still produces a complete Short without paying for video generation.

## Before production
1. Create a project folder: `Room309/EP01/{references,stills,clips,audio,exports}`.
2. Keep the original Kalyan reference photo unchanged. Duplicate it into references; never use a generated face as the master identity.
3. Create a shot ledger with shot number, duration, prompt, dialogue, final-frame note and continuity status.
4. Generate/test one short shot first. Do not batch all scenes before identity is approved.
5. Save every accepted final frame and clip with numbered filenames.

## Prompting loop
1. Upload the same Kalyan reference photo for every shot when supported.
2. Paste the common identity/visual prefix from EP01, then only the current shot prompt.
3. Generate only the next shot—not the entire story.
4. Inspect face, clothes, bracelets, hands, door geography and phone continuity.
5. Reject any face drift. Try a still-image shot with a slow CapCut zoom instead of spending more credits.
6. Use the previous clip's final frame as the next shot's start/reference image where the tool supports it.
7. Keep dialogue in a separate voice track so timing can be corrected without regenerating video.

## CapCut edit
1. New project → choose accepted clips/stills in shot order.
2. Set canvas to 9:16. Keep important face/phone/door clues centered.
3. Trim each shot to the time table. Use hard cuts for CCTV inserts; use slow keyframe push-ins for still images.
4. Record or import Telugu dialogue as separate audio. Align each line to the listed timecode; trim silence before the first word.
5. Add English/Hindi subtitle tracks as separate text layers. Keep subtitles short, high contrast, and inside safe margins.
6. Add overlays manually: ROOM 309 caller ID, CCTV status, door number, date. Do not rely on AI-generated text.
7. Add low HVAC tone, fluorescent buzz, phone vibration, CCTV hiss, three knocks, paper slide and final ring.
8. Duck ambience under dialogue. Keep peaks below clipping; listen once on phone speaker and once with earphones.
9. Export 1080×1920, 30 fps, H.264. Watch the exported file end-to-end before posting.

## Phone storage and performance
- Keep only approved clips in the active edit folder.
- Use proxy/preview quality if CapCut offers it; export at final quality.
- Clear temporary cache only after verifying the final export and retaining source assets.
- Back up the master project and accepted source clips before deleting anything.

## Quality gate
- [ ] First 5 seconds have an immediate visual + spoken hook.
- [ ] Kalyan's face and outfit remain consistent.
- [ ] Every dialogue line matches the visible action.
- [ ] No unexplained long silent gap.
- [ ] All text overlays are readable on a phone.
- [ ] Audio is clear and not clipping.
- [ ] Final twist is understandable without explanation.
- [ ] End frame creates a reason to watch EP02.
