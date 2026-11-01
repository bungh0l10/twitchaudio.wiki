# Twitch Audio wiki

Twitch Audio brings audio-only Twitch live streams and VODs to Lyrion Music Server (LMS) and Squeezebox-compatible players. Public playback works without a Twitch account. An optional account connection adds followed channels and metadata from Twitch's official Helix API.

This documentation describes the current plugin source with manifest version **0.0.4**, requiring **LMS 9.2 or newer**.

## Get started

Add this URL under **Settings > Plugins > Additional Repositories**, install **Twitch** and restart LMS:

```text
https://raw.githubusercontent.com/bungh0l10/twitchaudio/main/repo/repo.xml
```

Open **Apps > Twitch** and search for a channel's login name or a Twitch VOD URL. To browse Twitch follows, connect an account under **Settings > Advanced > Twitch**; see [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts).

## Features

- Play live audio or open VODs by ID or Twitch video URL.
- Browse channel highlights and past broadcasts. Helix loads additional VOD pages; anonymous GraphQL lists contain up to 100 videos per category.
- Browse **Followed channels** and **Followed channels – live now**, with **More channels** for additional results.
- Connect several Twitch accounts and choose a server default or a different account for each player, including anonymous use.
- Select GraphQL or prefer Helix for metadata, and control menu visibility independently for each player.
- Maintain shared or player-specific **My channels** lists independently of Twitch follows.
- Display broadcaster names, titles, artwork and game/category metadata when available, plus the detected AAC sample rate.
- Seek within VODs and retain the playback position across standby through a temporary per-player cache. Live streams remain non-seekable.
- Extract AAC from MPEG-TS and fragmented MP4 audio-only HLS segments. Twitch-muted segments are skipped.

Signing in does not change the anonymous audio playback path, unlock subscriber-only content or guarantee ad-free playback. Clips are not supported.

## Documentation

| Page | Contents |
| --- | --- |
| [Installation](https://github.com/bungh0l10/twitchaudio/wiki/Installation) | Requirements, stable releases, beta builds and complete-package updates |
| [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) | Optional sign-in, Public application setup, multiple accounts and credential storage |
| [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage) | Search, saved channels, follows, VOD lists and Material Skin actions |
| [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration) | Server defaults, player overrides and advanced buffer preferences |
| [Playback](https://github.com/bungh0l10/twitchaudio/wiki/Playback) | Live streams, VOD seeking, standby resume, metadata and muted sections |
| [Troubleshooting](https://github.com/bungh0l10/twitchaudio/wiki/Troubleshooting) | Account and browsing problems, playback checks, logging and limitations |
| [Architecture](https://github.com/bungh0l10/twitchaudio/wiki/Architecture) | Providers, account context, playback pipeline, modules and endpoints |
| [HLS processing](https://github.com/bungh0l10/twitchaudio/wiki/HLS-processing) | Playlists, buffering and AAC extraction from TS and fragmented MP4 |
| [Development](https://github.com/bungh0l10/twitchaudio/wiki/Development) | Validation, stable/beta releases and maintenance of this separate wiki repository |
| [Legal notice](https://github.com/bungh0l10/twitchaudio/wiki/Legal-notice) | Project independence and the existing legal notice |

---

[Installation](https://github.com/bungh0l10/twitchaudio/wiki/Installation) · [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) · [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage)
