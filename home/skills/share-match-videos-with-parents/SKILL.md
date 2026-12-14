---
name: "share-match-videos-with-parents"
description: "Find the latest unlisted match videos on the Sydney Football Archive YouTube channel and draft a message with their links for the team's parents."
---

# Share match videos with parents

Use when Gary asks to "find the unlisted videos", "publish" or "share the games with parents".

## 1. Open the right channel (built-in browser)

- Load the built-in-browser skill, then open `https://studio.youtube.com/channel/UCOHmeP4jzZb8ckD9Yn0IU6Q/videos/upload` (Sydney Football Archive, @SydneyFootballArchive).
- The browser is also signed in to Gary's personal channel **GG / @ggzhhgao** (UCBF1npcz2X6wEWKNhUo2uSg). That is the WRONG one. If Studio shows that channel, returns 403/"Oops", or lists old non-football videos: go to youtube.com, click the avatar (top right) > **Switch account** > **Sydney Football Archive**, then reopen the Studio URL above.

## 2. List the videos

Read the rows with JavaScript instead of screenshots (wait about 3 s after load):

```js
await new Promise(r => setTimeout(r, 3000));
JSON.stringify([...document.querySelectorAll('ytcp-video-row')].map(r => {
  const href = r.querySelector('a[href*="/video/"]')?.href || '';
  return { id: (href.split('/video/')[1] || '').split('/')[0], text: r.innerText.split('\n').join(' | ') };
}), null, 1)
```

- Take the newest **Unlisted** videos (usually the weekend's matches). Also include rows still **Uploading** or with visibility **Pending**: in the message, mark those as still uploading (ask Gary roughly how long, or use his estimate), and remind Gary to set them to Unlisted when the upload finishes, or the link won't open.
- Link format: `https://www.youtube.com/watch?v=<id>`.
- Do not show dates anywhere: upload dates are not game dates, and dates in titles can be wrong.
- Read-only: do not change titles, visibility or settings unless Gary asks.

## 3. Draft the parents' message

One short plain-text message for the team chat, in English, inside a code block so Gary can use the copy button (a formatted quote pasted into the chat app gives links that can't be clicked). Each link on its own line with nothing in front of it: no emoji, no dates. Use exactly this template; do not add requests or rules for parents (e.g. "don't share the links") that Gary didn't ask for.

```
Hi everyone, the videos from the weekend's games are up. They're unlisted, so only people with the link can watch.

Navy vs <opponent> (still uploading, should be ready in about <N> minutes):
https://www.youtube.com/watch?v=<id>

Navy vs <opponent>:
https://www.youtube.com/watch?v=<id>

Enjoy!
```

Offer a Chinese version if Gary wants one. Put the message in the reply (not a file), then any notes from step 2.