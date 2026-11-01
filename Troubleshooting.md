# Troubleshooting

Start by checking the installed plugin version, LMS version and complete package. The current source manifest is `0.0.4` and requires **LMS 9.2 or newer**. See [Installation](https://github.com/bungh0l10/twitchaudio/wiki/Installation) for installation and update steps.

## Account settings are missing

Open **Settings > Advanced > Twitch**, or select **Twitch** in Material Skin's advanced **Server settings**. The player's Twitch settings also link to account management. A direct URL is:

```text
http://YOUR-LMS:9000/plugins/twitch/settings/basic.html
```

Use your LMS host and port. If the page is missing after an update, verify that the complete package includes `Settings.pm`, `OAuth.pm`, `Helix.pm`, `GraphQL.pm`, `HTTP.pm` and the updated `Config.pm`, `API.pm`, `Plugin.pm` and `ProtocolHandler.pm`, plus all settings templates. Restart LMS after installing it. Mixing old and new modules is not a supported update method.

Source changes that were never committed are not included in release archives. A repository feed's version, download URL and SHA-1 must describe the same ZIP; generate them together through the release workflow.

## Sign-in fails or remains pending

- Check that **OAuth client ID** belongs to your registered **Public** Twitch application. The anonymous GraphQL client ID is a separate value. The plugin does not accept a client secret.
- Open the activation link, authorize the intended Twitch user and return to LMS. Pending authorization refreshes the page automatically; editing a form field pauses that refresh.
- If the device code expires or authorization is denied, connect again.
- Reconnecting an existing profile requires its original Twitch user. Use **Add and connect account** for another user.
- If LMS cannot save credentials, check write permissions for the LMS service user in its preferences directory, which contains `twitch-oauth.json`.
- Check connectivity to Twitch's OAuth endpoints. Anonymous playback can remain available when authentication is temporarily unavailable.

Changing the OAuth client ID disconnects every account. Revoked or expired credentials may also require reconnecting. See [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts).

## Follow menus are missing or show the wrong account

A connected account must be selected for the current player, either directly or through the server default. **No Twitch account** explicitly disables account use for that player. Check the effective account shown on its settings page, then check each menu's visibility and reopen Twitch.

Helix and follow controls are unavailable without a connected selected account, even if a different account card shows Connected. GraphQL metadata can be selected while follows remain available through Helix. The local **My channels** list is independent of follows.

If **Followed channels – live now** is empty, compare with **Followed channels**. Open **More channels** for additional pages. Reopen lists after changing accounts or reconnecting.

## A VOD list ends at 100, stops loading or opens slowly

Anonymous GraphQL lists are limited to 100 videos per category. To load additional available videos, select a connected account and **Prefer Helix**. A first-page Helix failure can fall back to the limited GraphQL list.

Material loads more videos while scrolling. Direct browsing on the Squeezebox Radio instead waits for the entire category, so large categories can take longer to open. This behavior depends on the browsing interface, not simply on which player Material controls.

A later-page error leaves loaded entries in place and adds a retry message. Refresh to retry. After an account/provider change, reopen the category. See [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage).

## A search finds no result

Use the exact Twitch login, not a display name containing spaces, a channel URL or `@name`. To open a video, use its numeric VOD ID or `https://www.twitch.tv/videos/ID`. Clip links and category searches are unsupported. A missing or deleted VOD differs from a Twitch request failure; an API error may display a service-impact message with a context action to open [Twitch status](https://status.twitch.com/).

## Playback or metadata problems

- Signing in affects metadata and follows; playback remains anonymous. It does not unlock subscriber-only videos or apply account subscriptions to playback.
- Twitch must advertise a usable `audio_only` rendition. If it is missing or unavailable, the plugin reports a playback error rather than selecting a video rendition.
- Live playback normally buffers eight seconds of ordered audio before starting and targets thirteen seconds afterwards. Some initial delay is expected; see [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration).
- Live streams have no duration or seeking. VOD seeking requires a known duration and aligns to an AAC frame near the requested position.
- Standby resume uses a temporary per-player/VOD cache, normally one hour. It is not an account-wide or permanent bookmark.
- Live metadata normally refreshes at five-minute intervals; failed refreshes can retry after 30 seconds. Game/category information depends on Twitch's response. VOD category information may arrive after the title and artwork.
- For blank artwork or missing format details, compare another controller and check the log. The plugin supplies broadcaster/title/category/artwork metadata, AAC type and detected sample rate; each skin controls presentation.

## Logging

Select the LMS log category `plugin.twitch`. Its default level is **ERROR**.

- **INFO** includes stream lifecycle events, seeks, live prebuffer readiness and Twitch-muted sections.
- **DEBUG** includes playlist processing, resolved URLs, segment/container statistics, AAC PID discovery, continuity changes and stored resume positions.
- **ERROR** includes failed Twitch requests, invalid GraphQL/JSON responses, missing playback data, invalid playlists, unsupported MP4 initialization data and failed playlist or segment requests.

Debug playlist URLs and failed Usher request URLs can contain temporary playback credentials such as `sig`/`token` or `nauthsig`/`nauth`. Remove credential values and signed URLs before sharing logs. Do not publish `twitch-oauth.json` or its backups.

When reporting a problem, include the plugin and LMS versions, player/controller, metadata provider, whether an account is connected, the affected channel/VOD, reproduction steps and the relevant sanitized log excerpt. Never include OAuth tokens or a client secret.

## Limitations

- Twitch's anonymous GraphQL schema, persisted hashes and playback-token/HLS conventions can change. Selecting Helix for metadata does not remove the GraphQL playback dependency.
- The plugin extracts AAC from audio-only HLS. It performs no codec transcoding itself; LMS may transcode for the player.
- MPEG-TS support expects AAC stream type `0x0f`. Fragmented MP4 needs `EXT-X-MAP` and a supported AAC configuration.
- Encrypted HLS and DRM-protected media are unsupported. Alternate audio groups, byte-range media and low-latency HLS partial segments are not explicitly implemented.
- Seeking is not guaranteed to be sample-accurate. Twitch-muted sections are skipped without recovering the removed audio.
- Temporary signed playback URLs and Twitch availability still govern playback. Live HTTP 401/403 failures trigger playback-URL renewal and restart near the current live edge; this cannot make inaccessible content playable.
- Clips, Twitch follow/unfollow management and manual stream-quality selection are not implemented.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) · [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage) · [Playback](https://github.com/bungh0l10/twitchaudio/wiki/Playback)
