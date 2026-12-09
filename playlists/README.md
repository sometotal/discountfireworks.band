# Playlists

**Playlists live on the Some Total site:** https://sometotal.com/playlists/
(repo `sometotal/sometotal.github.io`, folder `_playlists/`), and their audio
is in Cloudflare R2 at https://audio.sometotal.com/. Add new ones there, not
here; its README explains how.

All that's left here are small pages that forward the old addresses, so links
people already have keep working:

- `/playlists/<folder>/` forwards to that playlist's Some Total page.
- `/playlists/` lists them, and forwards old `/playlists/#folder` links.

They're plain HTML now (nothing generates them), so edit them by hand if a
playlist's Some Total address ever changes.
