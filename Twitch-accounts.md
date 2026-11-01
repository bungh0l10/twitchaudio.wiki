# Twitch accounts

Connecting a Twitch account is optional. Public live audio, public VOD playback, search and **My channels** remain available without signing in. A connected account enables **Followed channels**, **Followed channels – live now** and the option to prefer Twitch's official Helix API for channel and video metadata.

Audio playback always uses the anonymous GraphQL playback-token and HLS path. Account subscriptions are not applied to playback, and signing in does not guarantee ad-free access.

## Open account settings

Open **Settings > Advanced > Twitch** in LMS. In Material Skin, open **Server settings** and select **Twitch** in the advanced settings. **Player settings > Twitch** also provides a link to account management.

The server page can be opened directly at:

```text
http://YOUR-LMS:9000/plugins/twitch/settings/basic.html
```

Replace the hostname and port with those of your LMS installation.

## Set up the OAuth application

The current plugin does not supply its own OAuth application ID. Register a Twitch application in the [Twitch Developer Console](https://dev.twitch.tv/console/apps), select client type **Public**, and copy its **Client ID** into **OAuth client ID** on the Twitch settings page.

Twitch's [application registration instructions](https://dev.twitch.tv/docs/authentication/register-app/) describe the developer-account requirements. This plugin uses the [Device Code Grant Flow](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/#device-code-grant-flow), which supports Public clients without a client secret. It requests only `user:read:follows`.

Use the ID of your registered Public application. The `client_id` used internally for anonymous GraphQL requests is separate and must not be copied into the OAuth field. No client secret, access token or refresh token needs to be pasted into the settings page, and no LMS redirect callback is used by this flow.

All connected accounts on an LMS installation use this one OAuth application ID. Changing it disconnects every account while retaining profiles and player assignments; reconnect them using the new application.

## Connect an account

1. Enter the Public application's OAuth client ID.
2. Select **Add and connect account**.
3. Open **Authorize on Twitch** on a phone or computer. Use the displayed sign-in code if requested.
4. Sign in to the intended Twitch user and approve access to followed channels.
5. Return to LMS and wait for the account card to show **Connected**.
6. Check the account selected under **Defaults for all players**, save any changes and reopen the Twitch menu.

The page refreshes automatically while authorization is pending. Refreshing pauses while you edit the form, so save your changes or reload after finishing. If the code expires or authorization is denied, start the connection again.

## Manage multiple accounts

Repeat **Add and connect account** for each Twitch user. Account cards display the Twitch username, connection status and assigned players. They offer these actions:

| Action | Effect |
| --- | --- |
| Connect to Twitch / Reconnect | Starts device authorization for that profile. An existing profile must reconnect as its original Twitch user. Add another profile to use a different user. |
| Disconnect / cancel sign-in | Removes credentials or cancels pending sign-in while retaining the profile and assignments for later reconnection. |
| Use as server default | Selects this account for players inheriting the server account. |
| Delete account | Removes the profile, credentials and its explicit assignments. Affected players use no account rather than silently switching to another one. |

Deleting or disconnecting an account does not remove shared or player-specific **My channels** lists, and does not unfollow channels on Twitch.

## Choose an account for each player

Under **Defaults for all players**, choose the account, metadata source and visibility of the three channel menus. Under **Player settings > Twitch**, each player can independently choose:

- **Use server default** for the account, a specific account, or **No Twitch account**;
- inherited metadata settings, **GraphQL**, or **Prefer Helix**;
- inherited visibility or explicit show/hide for **My channels**, **Followed channels** and **Followed channels – live now**;
- the shared or a separate personal **My channels** list.

For example, one player can use Alice's account with Helix, another Bob's account with GraphQL metadata and Twitch follows, and a guest player can remain anonymous. Choosing GraphQL for metadata does not disable follows when the selected account is connected.

Without a connected selected account, the settings show GraphQL and disable Helix and followed-channel controls. Selecting a connected account enables them immediately. Previously saved choices are retained while unavailable; saving unrelated settings does not reset them. **My channels** remains configurable without an account.

Reopen menus after changing an account or provider. An already opened VOD or followed-channel continuation belongs to the previous session and must be reopened after an account change.

See [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration) for preference details and [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage) for the difference between local lists and Twitch follows.

## Credential storage and renewal

OAuth access and refresh tokens are stored in `twitch-oauth.json` in the LMS preferences directory, separate from ordinary plugin preferences. On systems supporting POSIX permissions, the plugin creates the file with mode `0600`. The settings overview exposes connection information, not tokens; player preferences store account IDs rather than credentials.

The plugin validates saved connections at startup and hourly and refreshes tokens automatically. Refresh requests are serialized per account to avoid reusing rotating refresh tokens. Revoked or expired authorization may require reconnecting the affected account.

Treat `twitch-oauth.json` and its backups as credentials and limit access to LMS settings to trusted users. If credentials cannot be saved, check that the LMS service user can write to its preferences directory. For other connection problems, see [Troubleshooting](https://github.com/bungh0l10/twitchaudio/wiki/Troubleshooting).

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration) · [Usage](https://github.com/bungh0l10/twitchaudio/wiki/Usage)
