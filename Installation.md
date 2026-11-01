# Installation

## Requirements

- **Lyrion Music Server 9.2 or newer**, as declared in `install.xml` for plugin version `0.0.4`.
- A Squeezebox-compatible player able to play AAC through LMS, or a suitable LMS transcoding configuration.
- Internet access from the LMS host to Twitch GraphQL, Usher and CDN endpoints. Optional sign-in and Helix metadata also need Twitch's OAuth and official API endpoints.
- The Perl runtime and modules used by LMS, including its asynchronous HTTP, cache, JSON and URI support.

A Twitch account is optional. Search, public live audio and available public VODs work anonymously. [Connecting an account](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) adds Twitch follows and the choice to prefer Helix for metadata.

## Stable installation

Add this repository URL under **Settings > Plugins > Additional Repositories**:

```text
https://raw.githubusercontent.com/bungh0l10/twitchaudio/main/repo/repo.xml
```

Select **Twitch**, apply the change and restart LMS. Open **Apps > Twitch**. Depending on the controller, Twitch can also appear in the radio menu.

Material Skin is optional. In Material, use **Server settings** to reach plugin installation and **Twitch** in the advanced server settings for account setup.

## Beta releases

Test builds have a separate feed:

```text
https://raw.githubusercontent.com/bungh0l10/twitchaudio/develop/repo/beta.xml
```

Beta builds are published as GitHub pre-releases from `develop`, with a numeric plugin version and a corresponding `<version>-beta` release tag. The beta feed is updated separately from the stable feed; it does not necessarily contain a newer version than the latest stable release. Use it when testing a particular beta build.

## Manual installation and updates

Download the complete `TWITCH.zip` from the intended [GitHub release](https://github.com/bungh0l10/twitchaudio/releases) and install it in the LMS plugin directory as `Twitch`. The location of that directory depends on the LMS installation.

The package must include these modules together:

```text
install.xml
Plugin.pm
Config.pm
Settings.pm
PlayerSettings.pm
API.pm
GraphQL.pm
Helix.pm
OAuth.pm
HTTP.pm
ProtocolHandler.pm
HLSStream.pm
strings.txt
HLS/
HTML/
```

Keep the complete `HLS/` and `HTML/` directory trees, including `HTML/EN/plugins/twitch/settings/basic.html`, `player.html` and `common.html`. Copying only `Plugin.pm` or an old subset of modules can leave account settings or playback unavailable.

Restart LMS after replacing the package, then reopen the Twitch menu. Existing shared and personal channel lists are retained. Older single-account credentials migrate automatically to the multi-account store when present.

If a published build behaves differently from a source checkout, check the installed package and version first. Release workflows archive committed source files; local uncommitted changes are not included.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Twitch accounts](https://github.com/bungh0l10/twitchaudio/wiki/Twitch-accounts) · [Troubleshooting](https://github.com/bungh0l10/twitchaudio/wiki/Troubleshooting)
