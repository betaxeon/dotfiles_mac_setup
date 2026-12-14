---
name: publishing-match-videos
description: Uploads finished PanPitch match videos to the Sydney Football Archive YouTube channel as Unlisted, and coordinates 4K render queues that publish each match as it finishes. Use for "upload the games", render-and-publish requests, 4K render result pings and single-match upload assignments. Excludes render-only jobs; for sharing existing links with parents, use share-match-videos-with-parents.
---

# Publish match videos

The project lives in `~/ScooerPanPitch`. Finished videos are `outputs/crops/pp-src-NNNN-full-match-bar.mp4`: 3840×2160 with the progress bar and goal markers. A game with only `-full-match.mp4` has no bar yet; skip it and say so.

Use **Upload one match** for each game, whether Gary asks directly or a coordinator assigns it. A thread assigned one match never delegates again. **Render and publish a queue** applies only in Amp.

## Upload one match

1. **Verify the video.** Use this run's final `outputs/crops/<id>-full-match-bar.mp4`, never a temporary, clean or earlier file. When a render log exists, inspect the stage log, probe 3840×2160, source frame count and duration, check audio and sync, verify enhancement #4 in the work directory's filter graph, and inspect the bar and markers in the video. Compare kickoffs and goals with `data/research/goal-truth.json` and confirmed scores; partial labels are not a full count. Hold failures or unresolved discrepancies; never hand-fix an output.
2. **Get the match details.** Round, opponent and score come from project memory or `goal-truth.json`. Ask Gary for anything missing rather than inventing a score.
3. **Make the shortcut.** In `~/<event> (<team>)/`, create one absolute symlink per game named after the match, pointing at the real file:

   ```
   mkdir -p "$HOME/Pulse Cup 2026 (Sydney Strikers)"
   ln -sfn /Users/zhhgao/ScooerPanPitch/outputs/crops/pp-src-0011-full-match-bar.mp4 "$HOME/Pulse Cup 2026 (Sydney Strikers)/R2 Sydney Strikers 6-2 TFA.mp4"
   ```

   Name pattern: `R<round> <Team> <us>-<them> <Opponent>.mp4`, `SF ...` for semi final, `GF ...` for grand final. Use `/Users/zhhgao/...` targets, never a VM or container path. Move obsolete links aside; never copy, move or delete the originals. Open the link with ffprobe and confirm it resolves to this final video.
4. **Upload.** In signed-in YouTube Studio, confirm the channel is **Sydney Football Archive**, not Gary's personal channel GG / @ggzhhgao. Check for an existing upload of this run before attaching anything. Use a separate tab and leave other transfers alone. Title like `Pulse Cup 2026 · Round 2 · Sydney Strikers 6–2 TFA` (`Semi Final`, `Grand Final` for finals) and match the channel's description style. Choose **No, it's not made for kids** and save as **Unlisted**. Leave prior uploads unchanged.
   - If the agent cannot attach local files (for example in the Claude desktop app), open the upload dialog and ask Gary to drag the files in from the shortcut folder. Request only the missing action.
5. **Report.** Verify the saved visibility and video URL, then report the URL and actual processing state, or exactly why the match is held. Never retry an uncertain upload without checking Studio first. When working directly with Gary, offer to run share-match-videos-with-parents afterwards.

## Render and publish a queue (Amp)

Keep rendering independent of uploads: the coordinator dispatches one fresh thread per successful video.

**Start the queue.** Use the games Gary selected, in order. A request to set up a skill or render alone does not authorize uploading. Check `outputs/_runs/` and running processes first and never launch a duplicate. `scripts/render_4k_queue.py` knows specific recordings: check its `names`, `prepare` and `clean_source` before using it for a new event or rerun, and check each ID has its inputs and there is disk space for archived versions. Give Gary one Terminal block, with the **current coordinator** thread ID and the requested IDs:

```bash
cd ~/ScooerPanPitch && UPLOAD_THREAD='<coordinator-thread-id>' bash scripts/notify_run.sh --label youtube-4k ~/.venvs/panpitch/bin/python -u scripts/render_4k_queue.py 0010 0011
```

The script shows a live dashboard and pings the coordinator after each game, so add no separate watcher or timer. Keep the Mac runner and signed-in browser available.

**Dispatch a render result.** Check the recording ID, exit code and paths against `results.txt` beside the game's log, or `outputs/rerender-done.txt` after the final game. A failed or unpublished result gets a failure report, never a substitute video. For a success, check the run directory plus ID against previous handoffs and follow an existing thread instead of creating another. Otherwise immediately `create_thread` on runner `gary-mac` in this checkout for that one match, passing its ID, exact log, work directory (log path without `.log`), video, confirmed match details, Gary's upload authorization and any exceptions, and asking it to follow **Upload one match** and reply with a link or blocker. Don't pass the parent transcript. Record the child thread ID beside the log and keep processing later pings. On the last ping, reconcile results against handoffs and report missing, pending and held games separately.
