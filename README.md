# Sukoon

A calm YouTube player that only shows the channels you choose. No Shorts, no home feed, no outside recommendations.

- With a YouTube Data API key (Settings), each chosen channel opens like on YouTube: Home sections, Videos, Live, Shorts, Podcasts, Playlists. The channel's featured "other channels" are added automatically.
- Without a key it falls back to a simple player of the channel's latest videos.
- Community posts are not available in the official API, so the Posts tab only explains that.
- The API key is stored only in the browser, never in this repo.
- "Baad mein" (watch later): tap the bookmark on any video to save it; the list plays in order and "Dekh li" removes a video. Saved only on that device.
- Watch history: every video you play is remembered with how far you got (red bar on thumbnails), resumes where you left off, grouped by day, searchable. Saved only on that device.
- On phones the menu sits at the bottom like an app.
- Changing the channel list needs a typed pledge plus a 10-second wait.
- Channel list is saved in the browser; use Export/Import to move it between devices.

Live: https://varunrocks93.github.io/sukoon-focus/

## Android app

`android/` holds a small WebView app that opens only this site. Links that try to open youtube.com (the logo, "Watch on YouTube") are blocked inside the app.

- The signing key is not in this repo. Keep your own copy safe: an update only installs over the old app if it is signed with the same key.
- The YouTube API key has to be entered once inside the app (Settings), same as in a browser.
