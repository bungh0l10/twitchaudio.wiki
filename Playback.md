# Playback

## Live-stream behavior

Live streams deliberately use non-seekable semantics:

- no duration is exposed;
- no progress bar should be displayed by LMS skins;
- stale duration and start-offset values inherited from a previously played VOD are explicitly cleared;
- the LMS remote-stream clock is reset when live playback starts;
- the initial playlist begins close to the live edge;
- the playlist continues to reload until playback stops or Twitch ends the stream.

The media type is attached to the LMS song and is also derived from the logical or mapped HLS URL. Unknown streams default to live semantics so an uncertain classification cannot accidentally expose a duration.

## VOD behavior

VODs expose their Twitch total duration to LMS and support time-based seeking. LMS seek requests are translated to a target time in the HLS timeline.

The playlist parser selects the segment containing the requested time. After that segment is extracted, the session counts its valid ADTS frames and uses the requested fraction of the segment's duration to select a frame boundary. Playback starts at a complete ADTS frame close to the requested position. This mapping uses segment timing and frame count and is not guaranteed to be sample-accurate.

The progress offset and LMS remote-stream start time are updated after a seek so skins display the requested position instead of restarting the marker at zero.

### Standby resume

LMS may destroy both the active stream reader and its song instance while a player is in standby. To survive that lifecycle, the plugin stores the VOD playback position in two places:

- as plugin data on the current LMS song;
- in the LMS cache, keyed by the song master's player ID and Twitch VOD ID.

The cached resume entry uses `cache_ttl`, which defaults to one hour. When LMS creates a new stream reader after standby, the position is restored and used as the initial VOD seek time. Explicit user seeks update the same state, including an explicit seek to zero. This is temporary per-player resume state, not a permanent bookmark or an account-wide position shared with Twitch.

The position comes from the player's playback clock, preferably through the
LMS controller's `playingSongElapsed` method, which accounts for the song's
start offset and pause state. If that method is unavailable, the plugin uses
`songElapsedSeconds` plus the start offset. It refreshes the stored position
every three seconds when a positive player position is available and checks
it again when closing the reader, retaining the last known position if
necessary. The same player position advances the VOD download window.

## Metadata and duration handling

Once a segment has been extracted, the plugin reads the AAC profile and sample
rate from its ADTS header. It exposes `aac` as the media `type` and the parsed
rate as `samplerate`; Material Skin infers Twitch as the service from the track
protocol. The AAC profile remains available internally in `twitchAudioInfo`.
For example, a 48 kHz stream can be shown with Twitch as its source, AAC as its
format and 48 kHz as its sample rate. The precise layout and formatting depend
on the Material Skin version.

The plugin does not expose a bit depth, because compressed AAC has no PCM
bit-depth field, or a single bitrate, because Twitch AAC may be variable-bitrate.

The detected audio properties are attached to the active LMS song and cached
under the logical Twitch media identity. This keeps the technical information
available when LMS asks with either the original `twitch:` URL or its resolved
HLS URL, including metadata calls which pass the song object explicitly.
The parsed sample rate is written to both the LMS song and its track objects.
LMS and the controller determine how source information and any transcoded
output information are displayed. The plugin extracts AAC without codec
transcoding; LMS may still transcode for a particular player.

Metadata includes:

- stream or VOD title;
- broadcaster display name as artist, with the channel login as fallback;
- Twitch game/category name as album, when available, for live streams and VODs;
- channel profile image for live streams;
- VOD thumbnail for archived content;
- VOD duration only;
- AAC media type and sample rate read from the media stream, with the parsed
  profile retained internally.

Metadata is stored in LMS's cache for the configured cache lifetime and attached to the song as `wmaMeta`, allowing standard LMS metadata consumers and skins such as Material Skin to display it. Cached live metadata is applied immediately while a background request refreshes it. The first successful refresh of a new live playback synchronizes the title, broadcaster name, category and profile image. Later refreshes update the title, broadcaster name and category while preserving the existing cover. Successful live refreshes are limited by `live_cache_ttl` (five minutes by default); failed refreshes may be retried after 30 seconds. Cached or song-attached values remain available until fresh values replace them. VOD metadata continues to use the longer general cache lifetime.

Public metadata uses the selected player's provider: **Prefer Helix** with a connected account, otherwise GraphQL, with GraphQL fallback on public metadata errors. Helix video responses lack category information, so the plugin fetches that separately through public GraphQL. The title and artwork can be shown first; the category is added later without holding up the initial result.

The metadata also supplies a stable Twitch reference (`extid`) for the channel or video, including after the logical URL has resolved to an internal HLS URL. Temporary signed CDN URLs are not suitable permanent content references.

Choosing a connected account affects metadata and follows only. Playback always requests anonymous GraphQL playback tokens and the advertised `audio_only` HLS rendition; account subscriptions do not unlock restricted content through this plugin, and sign-in does not guarantee ad-free playback.

Metadata resolution is URL-authoritative. The plugin first matches the requested URL to its Twitch media identity instead of blindly using `playingSong`. This prevents artwork, artist or VOD duration from leaking into another item during an asynchronous track transition.

When metadata changes, the plugin emits an LMS `newmetadata` notification. Cached metadata can therefore be restored after standby without waiting for another successful Twitch API request.

## Copyright-muted segments

Twitch identifies some muted VOD segments by names such as:

```text
3-muted.ts
3-muted.mp4
```

The playlist parser marks these segments as muted. The session does not download or decode them; it advances the internal timeline and emits no audio for their duration. Processing such a segment creates the following informational log entry:

```text
Audio for this section has been muted by Twitch because it contains copyrighted content.
```

The plugin does not attempt to recover, replace or bypass audio muted by Twitch.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [HLS processing](https://github.com/bungh0l10/twitchaudio/wiki/HLS-processing) · [Troubleshooting](https://github.com/bungh0l10/twitchaudio/wiki/Troubleshooting)
