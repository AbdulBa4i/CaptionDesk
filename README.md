# CaptionDesk

Compare two versions of an SRT or WebVTT subtitle track, check edits against the video, and send the editor timecoded feedback. When the next version arrives, CaptionDesk brings back unresolved requests so you can verify each fix.

![CaptionDesk highlights a change from eight to nine alongside a 240 ms timing shift](docs/screenshots/captiondesk.png)

## Try a review

Choose **Open sample** to explore two caption tracks without supplying your own files.

1. Select the first change. The opening time changed from *eight* to *nine*, and the caption moved 240 milliseconds. With your own tracks, use **Attach media** and **Play cue** to check what the speaker said.
2. Select the removed `[Air conditioner humming]` cue. Choose **Needs changes**, add a note asking the editor to restore the sound description, and save your decision.
3. Choose **Check next revision**, then **Use sample return** and **Start next round**. Open **Show follow-ups** and check the restored cue before marking the request resolved.
4. Use **Review handoff** to export a CSV for the editor or a JSON backup to resume later.

## How comparisons work

CaptionDesk matches cues in sequence using timing and normalized text. It highlights word changes, estimates timing shifts and suggests matches when a cue splits into two or two cues merge. A heavily rewritten or reordered caption may appear as a removal and an addition. Check the source lines and playback before accepting a match.

The inspector flags potential problems with reading speed, line length, duration and overlapping cues. Reviewers still decide whether the subtitles accurately convey speech, speaker identity and meaningful sounds.

## Files and privacy

- Use UTF-8 SRT or WebVTT files with cues ordered by start time. Each track supports up to 2 MiB and 2,500 cues, with a limit of 8,000 UTF-16 code units per cue.
- The browser processes captions and media locally. IndexedDB keeps the current review and one previous round for the site. Attached media stays in the tab and is excluded from exports.
- A JSON backup includes both caption tracks, evidence and notes. Save a backup before clearing browser storage or switching devices. For sensitive material, run the app locally on a dedicated port to isolate storage from other sites on the same domain.

## Run locally

Use Node.js 24 or newer and npm.

```sh
git clone https://github.com/AbdulBa4i/CaptionDesk.git
cd CaptionDesk
npm ci
npm run build
npm run preview -- --port 4178 --strictPort
```

Open [CaptionDesk locally](http://127.0.0.1:4178/). For development, use `npm run dev`.

## Testing

```sh
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

The TypeScript tests cover parsing, alignment, review state and exports. Playwright exercises the review workflow in a browser, including backup recovery, media playback, keyboard navigation and accessibility checks.

## Project credits

[Abdul Bari Siddiqia](https://github.com/AbdulBa4i) adapted [Cueproof](https://github.com/ZephyrusZorro/cueproof) for this edition. Changes include the CaptionDesk interface branding, backup filenames, browser test labels and documentation. The original caption comparison and review engine remains under the [MIT license](LICENSE).

The frontend uses TypeScript, Vite and [jsdiff](https://github.com/kpdecker/jsdiff). See [third-party notices](public/third-party-notices.txt) for library and font licenses.
