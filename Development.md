# Development

## Development notes

The codebase uses strict and warning-enabled Perl modules and relies on LMS's event-driven networking model. Network operations must remain asynchronous; blocking HTTP calls would stall the LMS server loop.

When changing playback behavior, check at least these transitions on a real LMS installation:

- cold start of a live stream;
- cold start of a VOD;
- VOD seek forward and backward;
- VOD to live without stopping the player first;
- live to VOD;
- standby and resume for live playback;
- standby and resume for VOD playback;
- MPEG-TS and fragmented MP4 playlists;
- muted `.ts` and `.mp4` segments;
- expired or failed Twitch requests.

Live and VOD classification must remain explicit. In particular, live tracks must never inherit the database duration, progress offset or metadata of a previously active VOD.

Changes to account or browsing behavior also need checks for:

- anonymous browsing and playback with no configured OAuth client ID;
- device authorization, reconnecting the same user, rejecting a different user for an existing profile, disconnecting and deleting accounts;
- server defaults, independent player overrides and an explicitly anonymous player;
- concurrent requests and token refresh for different accounts;
- account or session changes while follow lists or later video pages are loading;
- GraphQL metadata with Helix follows, Helix metadata and GraphQL fallback;
- a VOD category arriving after its initial metadata, including after standby;
- Material Skin loading beyond the first 100 videos, later-page playback and returning to the list;
- complete category browsing on a Squeezebox Radio, including more than 200 videos, while Material retains scroll loading when controlling that same player;
- retrying later-page errors without duplicating the first page;
- shared and personal **My channels** lists after account and visibility changes.

Keep playback resolution independent of OAuth: `API.pm` routes playback tokens and Usher playlist resolution to `GraphQL.pm` for every account/provider selection. Metadata and follow requests must use the effective account context from `Config.pm`; cursors and cached list state must not be reused after that context changes. Treat `twitch-oauth.json` and copies of it as credentials and keep its contents out of logs, tests and commits.

### Workspace test suite

The workspace used for this documentation update includes an uncommitted `tests/` tree and an uncommitted `.github/workflows/test.yml`. These are local development additions, not established checks in the committed repository. Review and commit them before relying on them as shared repository or CI infrastructure.

Where those files are available, run the suite from the plugin repository root:

```sh
prove -v tests/*.t
```

The tests simulate LMS services and Twitch responses without credentials or network access. Dependencies include Perl, `Test::More`, `JSON::XS`, `URI`, `Try::Tiny`, `HTTP::Request` and `Template`.

The optional XMLBrowser integration test reads list serialization and range-handling code from an LMS source checkout:

```sh
TWITCH_LMS_SOURCE=/path/to/lms prove -v tests/*.t
```

Without `TWITCH_LMS_SOURCE`, `tests/xmlbrowser.t` skips itself. Simulated checks complement the real LMS, Material Skin and player checks above. The local test workflow runs `prove -v tests/*.t`; the release workflows do not run that suite as a release step.

## Release process

Stable and beta releases use separate, manually triggered GitHub Actions
workflows. Both build `TWITCH.zip` from tracked files with `git archive` and
exclude `.github/`, `repo/`, `tests/` and `.gitattributes` through export attributes.
Both verify that the archive contains `install.xml`, `Plugin.pm`, `Config.pm`,
`PlayerSettings.pm`, `strings.txt` and
`HTML/EN/plugins/twitch/settings/player.html`, check the archived manifest
against the working copy and reject archives containing `.github/` or `repo/`.

`git archive` packages the selected commit, not uncommitted or untracked workspace files. Commit every runtime module and template needed by a feature before running a release. The workflows' required-file checks are a basic packaging check, not a complete dependency check; inspect the listed ZIP contents when adding modules such as `GraphQL.pm`, `Helix.pm`, `OAuth.pm`, `HTTP.pm` or `Settings.pm` and their templates.

The feed version, download URL and SHA-1 checksum must describe the same ZIP. Both workflows use `repo/release.pl` to update those values together. Installing an incomplete ZIP or changing only a feed's version cannot deliver code that was left outside the selected commit.

### Stable releases

`.github/workflows/release.yml` runs only on `main`, using the `production`
environment. The version in `install.xml` is the authoritative stable release
version.

The workflow:

1. reads and validates the numeric, dot-separated version from `install.xml`;
2. skips the remaining publishing steps if that Git tag already exists;
3. builds and validates `TWITCH.zip`, then lists its entries;
4. calculates the ZIP SHA-1 checksum and updates `repo/repo.xml` with the version, checksum and release URL;
5. creates the matching GitHub release at the selected workflow commit and uploads `TWITCH.zip`;
6. commits the changed repository feed and pushes it to `main`.

### Beta releases

`.github/workflows/beta-release.yml` runs only on `develop`, using the `beta`
environment. Its required `beta_version` input supplies the numeric plugin
version for the beta build.

The workflow:

1. validates `beta_version` and constructs the tag `<beta_version>-beta`;
2. fails if that tag already exists;
3. replaces the version in the working copy of `install.xml` with `beta_version`;
4. creates `TWITCH.zip` from the selected commit, replaces its manifest with the updated working copy and validates the archive;
5. calculates the ZIP SHA-1 checksum and updates `repo/beta.xml` with the version, checksum and beta release URL;
6. creates a GitHub pre-release at the selected workflow commit and uploads `TWITCH.zip`;
7. commits the changed beta feed and pushes it to `develop`.

The beta manifest change is included in the archive; the workflow commits only
the beta feed to the repository.

## Wiki maintenance

The documentation lives in the separate `twitchaudio.wiki.git` repository. Edit its root-level Markdown files directly. `Home.md` is the entry point, and `_Sidebar.md` and `_Footer.md` provide navigation. Use GitHub Wiki URLs for links between pages.

For a new local checkout, run this from the plugin repository root, choosing an unused sibling directory:

```sh
git clone https://github.com/bungh0l10/twitchaudio.wiki.git ../twitchaudio.wiki
```

For an existing checkout, inspect its status and update it with `git pull --ff-only` only when its working tree is clean. Keep the wiki checkout separate from plugin release contents.

Edit the Markdown pages in that checkout, preserving existing pages and navigation. Before committing or publishing, review the rendered pages in a Markdown viewer and inspect the patch:

```sh
git -C ../twitchaudio.wiki status --short
git -C ../twitchaudio.wiki diff --check
git -C ../twitchaudio.wiki diff
```

New pages appear in `git status` and should also be opened for review. Verify page names and links against the wiki files and check claims against the current plugin code and release workflows.

After the changes have been reviewed, commit the approved pages locally:

```sh
git -C ../twitchaudio.wiki add -- '*.md'
git -C ../twitchaudio.wiki diff --cached
git -C ../twitchaudio.wiki commit -m "Update wiki for current plugin behavior"
```

Push only after the reviewer has approved publication:

```sh
git -C ../twitchaudio.wiki push
```

That push publishes the wiki independently of a plugin release. Editing or committing the local wiki does not publish it.

---

[Wiki home](https://github.com/bungh0l10/twitchaudio/wiki/Home) · [Architecture](https://github.com/bungh0l10/twitchaudio/wiki/Architecture) · [Configuration](https://github.com/bungh0l10/twitchaudio/wiki/Configuration)
