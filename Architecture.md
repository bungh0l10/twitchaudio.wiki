# Architecture

## Playback pipeline

Playback separates Twitch URL resolution, LMS protocol integration, HLS session management and container parsing. Optional account services supply metadata and followed-channel lists alongside this pipeline.

```text
LMS UI item
  -> twitch:live:<login> or twitch:vod:<id>
  -> anonymous Twitch GraphQL playback token
  -> Twitch Usher master playlist
  -> audio_only media playlist
  -> internal twitchhls: URL
  -> HLS playlist/session coordinator
  -> MPEG-TS or fragmented MP4 AAC extraction
  -> continuous ADTS-AAC stream
  -> LMS player
```

### Metadata and browsing

`API.pm` is the provider-facing interface used by menus and playback metadata. It exposes normalized channel and video data, selects the metadata provider for the current player and coordinates video-list pagination. The requests themselves live in `GraphQL.pm`, `Helix.pm` and `HTTP.pm`.

Public metadata uses GraphQL unless **Prefer Helix** is enabled for the effective player context and the selected Twitch account is connected. With Helix selected, channel information, stream information and VOD metadata use the official API. Public metadata requests fall back to GraphQL on Helix errors. Followed-channel lists always require Helix and a connected selected account, even when GraphQL is selected for metadata.

Helix video categories load in pages of up to 100 videos. `API.pm` retains an ordered prefix so LMS numeric item ranges, later-page playback and returning to a list use consistent indices. Material Skin loads more videos as the user scrolls. A request from the Squeezebox Radio interface loads the selected category completely before displaying its total; this choice follows the requesting interface, including when Material controls a Radio.

Video-page cursors carry the channel, category, provider, account and OAuth session identity. A changed account or session requires reopening the list. Only the first Helix video page may fall back to GraphQL; failures on later pages keep the successfully loaded prefix for a retry instead of restarting with unrelated results. Anonymous GraphQL lists contain up to 100 videos per category.

Helix video metadata does not include the video's category. `API.pm` obtains that field from public GraphQL metadata, caches it and shares simultaneous requests. The initial title, owner, duration and artwork can be delivered before this category lookup completes.

### Playback URL resolution

`API.pm` delegates live and VOD playback resolution directly to `GraphQL.pm`, regardless of account or metadata-provider selection. OAuth credentials are not supplied to this path. Connecting an account provides follow lists and optional Helix metadata; it does not change the anonymous playback identity.

Live playback tokens are requested through `streamPlaybackAccessToken`. VOD playback uses Twitch's persisted `PlaybackAccessToken` GraphQL query. JSON boolean variables are encoded as actual JSON booleans rather than numeric values.

The returned playback token and signature are passed to Twitch Usher. The resulting master playlist is scanned for an `audio_only` variant, and that media playlist is handed to the LMS streaming layer. These signed playback tokens are separate from account OAuth access tokens.

GraphQL and Usher requests use `Slim::Networking::SimpleAsyncHTTP` with a ten-second timeout. Helix and OAuth requests use the separate asynchronous transport in `HTTP.pm` with a fifteen-second timeout and redirects disabled.

## Accounts and settings

`OAuth.pm` manages multiple account profiles using the Device Code Flow and the `user:read:follows` permission. It stores all profiles in `twitch-oauth.json` in the LMS preferences directory, outside the plugin preferences. Updates use a temporary file and rename; `File::Temp` creates the file with owner-only permissions on systems supporting POSIX permissions. Account overview responses and player preferences contain no access or refresh tokens.

Each account has its own polling and maintenance timers, session identity and serialized validation/refresh queue. Stored tokens are validated at startup and then hourly. A maintenance timer checks every minute and refreshes expiring tokens; Helix can retry a rejected token once through the same account queue. Session checks reject stale replies after an account changes. Helix rate-limit backoff is maintained separately for each account.

The server selects a default account, metadata provider and visibility for **My channels**, **Followed channels** and **Followed channels – live now**. A player can inherit each choice or override it independently, including an explicit anonymous account choice. `Config.pm` resolves this effective context; API calls receive the player so the chosen account is used throughout browsing and metadata retrieval.

`Settings.pm` manages the server settings and account actions. `PlayerSettings.pm` manages player overrides and the shared/personal channel-list setting. The settings pages expose GraphQL as the effective metadata source when the selected account is unavailable and disable account-dependent controls while preserving saved choices.

Disconnecting a profile removes its credentials and retains its identity and assignments. Deleting it also clears assignments to that profile, including those of offline players, so affected players use no account. Reconnecting an existing profile requires the same Twitch user. Legacy single-account credential files migrate to the multi-account format during initialization.

Shared and player-specific **My channels** lists are LMS preferences, independent of Twitch follows and account credentials. Hiding a menu or removing an account does not delete these lists.

## LMS protocol adaptation

`ProtocolHandler.pm` registers the logical `twitch:` protocol and translates it into an internal `twitchhls:` URL after resolving the Twitch media playlist.

The custom scheme prevents LMS's generic remote playlist scanner from treating the HLS media playlist as an ordinary M3U file containing independently playable tracks. The internal URL carries the logical live or VOD identity as well, so LMS can recreate a song and restore VOD state without depending on a temporary signed-URL cache entry.

If Twitch cannot resolve a live channel or VOD to a playable media playlist,
the protocol handler completes the LMS scan callback with an explicit error.
This prevents LMS from remaining indefinitely in its URL-scanning state.

The handler also maintains a short-lived association between signed Twitch CDN URLs and their logical live or VOD identity for compatibility with URLs created by earlier plugin versions. New internal URLs preserve this association themselves. The private identity marker is removed before an HTTPS playlist request is sent to Twitch.

## Module layout

| Module | Responsibility |
| --- | --- |
| `Plugin.pm` | LMS application and protocol registration, channel/VOD search, saved-channel actions, follow menus and paginated VOD browsing. |
| `Config.pm` | Preference defaults and validation, effective account/provider/menu context, account assignments and saved-channel lists. |
| `Settings.pm` | Server settings page, account connection actions, default selection and account overview. |
| `PlayerSettings.pm` | Player account/provider/menu overrides and shared or personal channel-list selection. |
| `API.pm` | Provider selection and fallback, normalized metadata, context-bound VOD pagination and category enrichment. |
| `GraphQL.pm` | Anonymous public metadata, playback tokens and Usher audio-only master-playlist resolution. |
| `Helix.pm` | Authenticated channel/video metadata, cursor-based video and follow lists, token retry and rate-limit handling. |
| `OAuth.pm` | Device authorization, multiple account sessions, credential persistence, validation and serialized refresh. |
| `HTTP.pm` | Asynchronous JSON/form transport for Helix and OAuth, including OAuth error response bodies. |
| `ProtocolHandler.pm` | Logical `twitch:` protocol, LMS scanning, URL identity mapping and initial metadata. |
| `HLSStream.pm` | LMS non-blocking stream adapter, duration/seek integration, metadata exposure and standby resume. |
| `HLS/URL.pm` | Internal HLS URL construction, logical media identity and request-URL recovery. |
| `HLS/Playlist.pm` | Pure HLS media-playlist parsing and timeline calculations. |
| `HLS/Session.pm` | Playlist reloads, requests, queueing, prefetch, retry logic and extractor coordination. |
| `HLS/Extractor/MPEGTSAAC.pm` | MPEG-TS demultiplexing and ADTS-AAC extraction. |
| `HLS/Extractor/MP4AAC.pm` | Fragmented MP4 parsing and conversion of AAC samples to ADTS frames. |

## Network endpoints

The plugin's playback and account services communicate with:

- `https://gql.twitch.tv/gql` for anonymous channel/VOD metadata and playback tokens;
- `https://api.twitch.tv/helix/` for authenticated metadata and followed-channel lists;
- `https://id.twitch.tv/oauth2/` for device authorization, token refresh, validation and revocation;
- `https://usher.ttvnw.net/` for Twitch live and VOD HLS master playlists;
- Twitch CDN URLs referenced by the selected audio-only media playlist.

The account flow also gives the user a Twitch activation page to open in a browser. OAuth credentials are sent in request headers or form bodies by `HTTP.pm`, rather than in URLs. Response bodies from these requests are not logged because they can contain credentials. Playback-token query parameters belong to the separate anonymous GraphQL/Usher flow. HLS processing runs within LMS; no separate proxy service is required.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [HLS processing](https://github.com/bungh0l10/twitchaudio/wiki/HLS-processing) · [Development](https://github.com/bungh0l10/twitchaudio/wiki/Development)
