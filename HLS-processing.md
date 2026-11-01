# HLS processing

## HLS playlist parser
`HLS/Playlist.pm` is a state-free media-playlist parser. It resolves relative segment and initialization URLs against the playlist URL and interprets the tags needed by the stream coordinator:

- `EXT-X-MEDIA-SEQUENCE`
- `EXT-X-PLAYLIST-TYPE`
- `EXT-X-TARGETDURATION`
- `EXT-X-MAP`
- `EXT-X-DISCONTINUITY`
- `EXTINF`
- `EXT-X-ENDLIST`
- `EXT-X-TWITCH-ELAPSED-SECS`
- `EXT-X-TWITCH-TOTAL-SECS`

Each parsed segment contains its sequence number, absolute URL, duration, calculated timeline position, initialization URL, container hint, discontinuity flag and muted-state flag.

An `EVENT` playlist with a known Twitch total duration is considered seekable. It is considered complete once the final known segment reaches the advertised total duration, even if Twitch does not append `EXT-X-ENDLIST`. A normal playlist with `EXT-X-ENDLIST` is also complete and seekable.

## HLS session coordinator

`HLS/Session.pm` owns network requests and stream state. It:

- reloads media playlists shortly before their target duration expires;
- deduplicates segments by playlist epoch and media sequence;
- skips the deduplication hash for complete VOD playlists, which cannot
  produce overlapping reload windows;
- bounds live-stream deduplication history to the current playlist window plus ten preceding media sequences;
- detects a media-sequence restart and resets extractor state;
- resets MPEG-TS and fragmented MP4 extraction state at HLS discontinuities and reloads MP4 initialization data;
- starts near the live edge by retaining the smallest suffix of the initial
  playlist which covers the live buffer target, subject to
  `live_initial_segments` (eight segments by default, configurable from 1–10);
- holds the first live audio bytes until `live_start_buffer_seconds` (eight
  seconds by default) is present as fully downloaded, ordered AAC, providing
  a startup jitter buffer;
- downloads up to three media segments concurrently and extracts them in
  playlist order;
- targets a configurable live-audio buffer (thirteen seconds by default) and
  thirty seconds for VODs,
  independently of the number of concurrent requests;
- bounds the VOD download window to thirty seconds ahead of the player
  position, so a fast-reading transcoder cannot download the entire VOD ahead
  of playback;
- downloads fragmented MP4 initialization segments when `EXT-X-MAP` changes;
- retries playlist, initialization and media-segment failures after three seconds;
- renews the Twitch playback token and signed live media-playlist URL after an
  HTTP authorization failure, then restarts close to the current live edge;
- reads the exact AAC profile and sample rate from the first ADTS frame;
- supplies data through non-blocking reads to the LMS protocol adapter.

Playlist and segment HTTP requests use a twenty-second timeout. While a request
is pending and no audio is available, the adapter reports `EINTR` on every
supported LMS version. The stream handle is a proxy filled by asynchronous HTTP
callbacks rather than a socket which becomes readable itself. In particular,
using `EWOULDBLOCK` here would make LMS 9.2 wait in `select()` for the proxy or
an empty transcoding pipe and could leave playback stuck after a startup delay,
retry or buffer underrun. `EINTR` keeps LMS's safe periodic retry path active;
an empty string remains reserved for a genuine end of stream.

When an asynchronously downloaded segment has been converted to ordered AAC,
the session also schedules a coalesced LMS source wakeup. This lets LMS drain
new audio immediately instead of waiting up to the next periodic `EINTR` retry.
The wakeup runs on the LMS event loop, handles synchronized players through the
normal source callback path and is cancelled when the stream closes. `EINTR`
remains the fallback if no readable callback is registered or a wakeup is lost.
For live playback, these wakeups begin draining audio only after the startup
jitter buffer reaches `live_start_buffer_seconds` (eight seconds by default).
The effective startup target is capped at `live_buffer_seconds`. Downloads
continue concurrently towards `live_buffer_seconds` (thirteen seconds by
default). A live playlist which ends before reaching the startup target is
released immediately once it is complete, so a short broadcast cannot wait
forever. VOD playback is not subject to this live startup gate.

## Supported HLS media containers

### MPEG-TS with AAC

`HLS/Extractor/MPEGTSAAC.pm` reads 188-byte MPEG transport stream packets. It parses the program association table to locate the program map table, then finds the elementary stream declared as MPEG-4 AAC (`stream_type` `0x0f`).

For the selected audio PID, the extractor:

- removes transport packet and adaptation-field headers;
- removes PES headers at payload-unit boundaries;
- checks continuity counters for diagnostic logging;
- reassembles AAC payload across packet and segment boundaries;
- validates ADTS synchronization and frame lengths;
- emits complete ADTS frames only.

The AAC PID is cached after discovery. Continuity tracking is retained across
ordinary segment boundaries and reset together with the extractor at an HLS
discontinuity or playlist-sequence restart.

### Fragmented MP4 with AAC

`HLS/Extractor/MP4AAC.pm` supports fragmented MP4 playlists that provide an initialization segment through `EXT-X-MAP`.

The initialization parser locates the audio track in `moov/trak/mdia`, obtains its track ID, reads AAC `AudioSpecificConfig` from `esds`, and reads default sample sizes from `mvex/trex` when present.

For each media fragment, the extractor processes `moof/traf/tfhd/trun`, resolves sample locations and sizes, extracts AAC access units from the associated media data, and generates an ADTS header for every sample. The result is therefore the same ADTS-AAC stream format used by the MPEG-TS path.

An MP4-looking segment without `EXT-X-MAP` is rejected because the AAC codec configuration required to construct ADTS headers is unavailable.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Architecture](https://github.com/bungh0l10/twitchaudio/wiki/Architecture) · [Playback](https://github.com/bungh0l10/twitchaudio/wiki/Playback)
