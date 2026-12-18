# StudioX Studio PWA

Installable, local-first photo and video editing PWA. Deploy the files in this folder to the root of a GitHub Pages repository.

## Video Studio features
- Multi-clip sequence, reorder, remove, trim, speed and per-clip volume.
- Per-clip and global visual filters, aspect-ratio and resolution presets, 24/30/60 fps settings.
- Titles, captions, watermark and video-frame capture.
- SRT subtitle import/export and timed burned-in captions. Plain text captions can also be entered and are spaced at three-second intervals.
- Green/blue chroma key with sensitivity control and selectable background colour. This is colour-keying, not AI background segmentation.
- Background music track with volume and fade-in/fade-out envelope.
- Browser MediaRecorder export to WebM where supported.
- Project settings JSON export/import; source media must be reselected when reopening.

## Photo Studio features
- Passport/ID/social presets, custom dimensions, crop/contain/stretch, filters, rotate/flip and export.
- Best-effort KB compression for JPEG/WebP.
- Batch resize and 4x6/A4 print-sheet generator.
- Creator cover/thumbnail designer.

## Important limitations
- MP4/H.264 is not guaranteed; current video export is WebM via the browser MediaRecorder API.
- No automatic AI speech transcription, AI background removal, true overlapping multi-track video crossfades, object tracking, or professional colour-grading suite.
- The video sequence has one background music/voice-over input.
- Green-screen keying is CPU-intensive and works best with evenly lit solid backgrounds.
- Browser/device codecs and memory determine export capability. Shorter projects are more reliable on phones.
- All media editing runs locally in the browser; media is not uploaded to a StudioX server. The app shell is cached for offline opening after the first visit.

## GitHub Pages
1. Create a public GitHub repository.
2. Upload all files from this folder to the repository root.
3. Open Settings → Pages → Deploy from a branch → `main` → `/(root)`.
4. Open the Pages URL in Chrome on Android, then choose Install app / Add to Home screen.

The repository contents are public when the repository is public. Do not place private media or personal documents in the repository.
