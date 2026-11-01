# Configuration

## Server settings

Open **Settings > Advanced > Twitch**, or **Server settings > Twitch** in Material Skin's advanced settings. This page manages connected accounts, the OAuth application ID and server defaults. See [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) for the complete sign-in procedure.

**Defaults for all players** sets the Twitch account, whether to prefer Helix for metadata, and the visibility of **My channels**, **Followed channels** and **Followed channels – live now**. All three menus are configured to show by default, but follows appear only with a connected selected account. Search remains available.

Helix is preferred by default when a connected account is selected. Without one, public metadata uses GraphQL. Public metadata requests fall back to GraphQL if Helix fails; failures on later Helix VOD pages are reported for retry instead of restarting at the first page. Follows always require Helix and a connected account, even when GraphQL is selected for public metadata. Audio playback remains anonymous in every configuration.

## Player settings and inheritance

Open **Player settings > Twitch** for the selected player. Account, metadata source and each menu's visibility can inherit the server choice or be overridden independently:

| Setting | Player choices |
| --- | --- |
| Twitch account | Server default, a specific account, or **No Twitch account** |
| Metadata source | Server default, GraphQL, or Prefer Helix |
| My channels | Server default, Show, or Hide |
| Followed channels | Server default, Show, or Hide; requires a connected selected account |
| Followed channels – live now | Server default, Show, or Hide; requires a connected selected account |
| Channel list | Shared server list or a separate list for this player |

Selecting **No Twitch account** keeps a player anonymous even when the server default is connected. Selecting another account does not change its independent metadata or menu choices.

Without a connected selected account, Helix and followed-channel controls are disabled and public metadata is shown as GraphQL. Stored preferences are retained until a connected account becomes available again. Hiding a menu does not delete its data or change Twitch follows. Reopen the Twitch menu after saving changes or selecting another player.

The first activation of a separate channel list copies the shared list once. Later changes affect only the selected list; switching modes preserves both lists, including an empty personal list. See [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage).

## Preference reference

Preferences below belong to the LMS `plugin.twitch` namespace. Use the web settings for account and menu choices. Cache and playback buffer preferences are advanced settings with no dedicated fields in the plugin's web form.

### Server preferences

| Preference | Default | Purpose |
| --- | --- | --- |
| `oauth_client_id` | Empty | Client ID of the registered Public Twitch application used for device authorization. Changing it disconnects all accounts. |
| `oauth_account` | Empty; resolves to no account | Account profile ID selected as the server default, or `none`. Existing credentials may be migrated to a default profile at startup. |
| `helix_metadata` | `1` | Prefer Helix for public channel/video metadata when the selected account is connected. |
| `show_local_channels` | `1` | Show My channels. |
| `show_followed` | `1` | Show Followed channels when an account is connected. |
| `show_followed_live` | `1` | Show Followed channels – live now when an account is connected. |
| `saved_channels` | `[]` | Shared, deduplicated list of normalized channel logins, sorted alphabetically by login. |
| `client_id` | `kimne78kx3ncx6brgo4mv6wki5h1ko` | Client ID for anonymous Twitch GraphQL requests; separate from `oauth_client_id`. |
| `cache_ttl` | `3600` | Cache lifetime in seconds for VOD metadata, media-URL associations, audio information and standby-resume state. Must be a positive integer. |
| `live_cache_ttl` | `300` | Successful live-metadata refresh interval in seconds. Existing values are retained using `cache_ttl`. Must be a positive integer. |
| `live_initial_segments` | `8` | Maximum initial live playlist segments; the smallest suffix covering the live buffer target is selected, subject to this cap. Range: 1–10. |
| `live_start_buffer_seconds` | `8` | Ordered AAC buffered before live output starts. Range: 1–120 seconds; decimals accepted. The effective value is capped at `live_buffer_seconds`. |
| `live_buffer_seconds` | `13` | Target downloaded live-audio buffer after startup. Range: 1–120 seconds; decimals accepted. |

Invalid cache or playback-buffer values fall back to the corresponding defaults. OAuth tokens are stored separately in `twitch-oauth.json`, not in these preferences.

### Player preferences

| Preference | Default | Purpose |
| --- | --- | --- |
| `oauth_account` | `inherit` | Inherit the server account, select a profile ID, or use `none` for anonymous operation. |
| `metadata_source` | `inherit` | `inherit`, `graphql` or `helix`. Effective Helix use requires a connected selected account. |
| `show_local_channels` | `inherit` | `inherit`, `1` or `0`. |
| `show_followed` | `inherit` | `inherit`, `1` or `0`; effective visibility also requires a connected selected account. |
| `show_followed_live` | `inherit` | `inherit`, `1` or `0`; effective visibility also requires a connected selected account. |
| `use_personal_channels` | `0` | Use the shared list (`0`) or a separate player list (`1`). |
| `saved_channels` | Unset until first activation | The separate channel list, initialized once from the shared list. |

Account IDs are internal references; manage profiles through account settings. Disconnecting retains assignments for reconnecting. Deleting a profile clears its assignments, including offline players, without changing saved channel lists.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) · [HLS processing](https://github.com/bungh0l10/twitchaudio/wiki/HLS-processing)
