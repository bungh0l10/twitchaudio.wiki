# Usage

Open **Apps > Twitch**. Depending on the controller, Twitch can also appear in the radio menu. The root menu contains:

- **Enter Twitch channel name or VOD ID**, available with or without an account;
- **My channels**, unless hidden in the settings;
- **Followed channels – live now** and **Followed channels**, when the selected account is connected and those menus are enabled.

Menu labels follow the selected LMS language. Reopen the Twitch menu after changing the selected player, account or settings.

## Search for a channel or VOD

Enter the channel's exact Twitch login, such as `channel_login`. The plugin trims spaces and ignores letter case. Logins must contain 4–25 ASCII letters, digits or underscores. This is a login lookup, not a partial-name search: channel URLs, `@name`, game names and clip links are not accepted.

Direct VOD input accepts:

```text
2828694549
https://www.twitch.tv/videos/2828694549
https://twitch.tv/videos/2828694549
twitch:vod:2828694549
```

An explicit video URL or `twitch:vod:` URI is always treated as a VOD. A digits-only query is checked as a VOD ID first and falls back to a channel lookup when no matching VOD exists. VOD IDs are limited to 1–20 decimal digits.

A channel result contains a playable live entry with the broadcaster's display name, stream title and artwork. **Highlights** and **Archive** appear if the corresponding video category contains entries. A channel can still be browsed while offline; playing its live entry requires an available live stream. If Twitch cannot provide a reliable status, the plugin distinguishes **Status unknown** from **Offline**.

Search input is validated before requests are made. Unsupported URLs, schemes and other input are rejected.

## My channels: local saved lists

Use the channel's context menu to select **Add to my channels** or **Remove from my channels**. Saved-channel rows open the channel; their context action removes the entry. On a followed-channel row, the same action adds or removes the channel in the local list. These actions do not follow or unfollow anyone on Twitch.

The shared list belongs to the LMS server and works without signing in. Entries store normalized channel logins, are deduplicated and are sorted alphabetically by login, while rows display Twitch names and profile artwork when available. Opening a saved channel refreshes its live entry and available VOD categories. If some channel information cannot be loaded, the saved login remains in the list.

Under **Player settings > Twitch**, choose a separate channel list for the selected player. Enabling it for the first time copies the shared list once. Further additions or removals affect only the active list. Switching back to the shared list preserves the personal list, including an empty list, and never overwrites the shared list.

Personal lists belong to player IDs, not browsers, controllers, Twitch accounts or synchronization groups. Renaming a player does not change its list. A personal menu is labeled **My channels · Player name**. Commands sent without a player use the shared list. Hiding a menu or disconnecting/deleting a Twitch account does not erase saved channels.

## Twitch followed channels

First [connect an account](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts), then select it for the server or current player:

- **Followed channels** lists channels followed by that Twitch user, including offline channels.
- **Followed channels – live now** lists followed channels currently broadcasting.

Each request returns up to 100 channels. Open **More channels** when offered to continue. These menus use the selected account's Helix connection even if GraphQL is selected for public metadata. They are read-only views of Twitch follows; the plugin's Add/Remove actions manage **My channels** separately.

If sign-in expires or the selected account changes, reconnect or select the intended account and reopen the menu. An empty live-only list does not mean the account follows nobody.

## Browse highlights and past broadcasts

The first channel lookup checks whether either video category has content. Open **Highlights** or **Archive** to browse the videos with titles, thumbnails and durations.

With **Prefer Helix** and a connected selected account, videos are fetched in pages of up to 100:

- **Material Skin** appends additional windows as you scroll, keeping one list. Loaded videos are cached to preserve navigation and playback indices.
- **Direct browsing on a Squeezebox Radio** loads the selected category completely before opening it, giving the knob a stable total and complete list. Large categories can take longer to open. Material still uses loading on scroll when controlling the same Radio.

Other controllers use LMS's list-range requests. The special complete-list behavior applies to the Radio's own SqueezePlay interface.

With **GraphQL** selected, or without a connected account, each category is limited to the first 100 videos. Public metadata and the first VOD page fall back to GraphQL if Helix fails, so that limit can also apply after a first-page error. Later Helix page failures keep the already loaded entries and display a retry message. Refresh the list to retry; the plugin does not silently replace a later page with GraphQL's first page.

After an account or provider change, reopen the category to start a list for the new context. Playback availability is still determined separately by Twitch's anonymous audio-only path; a listed video is not a promise that restricted content can be played.

## Material Skin and controller actions

When Material Skin exposes its custom-action API, Twitch registers **Open on Twitch**, **Add to my channels** and **Remove from my channels** for supported items. Open on Twitch opens live channels or individual VODs in a browser. Highlight and archive category rows do not have that action.

Search results offer Add or Remove according to their saved state. A saved channel's live child is open-only; remove it through the parent channel row's context menu. Add and Remove are also standard SlimBrowse context actions, keeping them available on other compatible controllers and skins. These actions share the same validated, idempotent LMS commands.

Material integration is optional and does not modify its shared `actions.json`. Available buttons and layout depend on the controller and its support for the relevant APIs.

Service-impact messages shown for channel and VOD lookups offer **Open Twitch status** in their standard context menu. This opens [Twitch's status page](https://status.twitch.com/); the message itself does not confirm that Twitch has declared an outage.

## Logical playback URLs

The plugin uses these LMS URLs:

```text
twitch:live:<channel-login>
twitch:vod:<numeric-video-id>
```

They identify Twitch content, not temporary media files. Search context actions also use `twitch:live-unsaved:` and `twitch:live-saved:` aliases; the protocol handler normalizes them for playback. No clip URL or manual video-quality selection is implemented.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) · [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration) · [Playback](https://github.com/bungh0l10/twitchaudio/wiki/Playback)
