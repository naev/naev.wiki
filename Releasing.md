# Pre-work
* Ensure translations are up to date. (`meson compile naev-pot`, commit, push, let Weblate do its thing.)
* Ahead of a major release: log into [Weblate](https://hosted.weblate.org/projects/naev/), navigate to "Manage"/"Post Announcement" in the (lower) menu bar, and give the translators advance notice.
* Communication: have the CHANGELOG ready, have a blarg post staged in naev-website:upcoming. Update content/downloads.md as well.
* Make sure that the update (`dat/events/updater.lua`) triggers on the correct versions and update script as necessary.
* Commit an update to meson.build which bumps the project version.
* In case of a stable release, push an update to `org.naev.naev.metainfo.xml`.

# Tagging

```bash
git tag v0.9.0-beta.1
git push origin v0.9.0-beta.1
```

Watch the workflow run:
* [![Pre-Release](https://github.com/naev/naev/actions/workflows/naev_prerelease.yml/badge.svg)](https://github.com/naev/naev/actions/workflows/naev_prerelease.yml) (beta release)
* [![Release](https://github.com/naev/naev/actions/workflows/naev_release.yml/badge.svg)](https://github.com/naev/naev/actions/workflows/naev_release.yml) (stable release)

## If bad things happen

### To redo a release:
1. Delete the created release on [the Github releases page](https://github.com/naev/naev/releases)
2. Retag the release
     ```bash
     # Delete local tag (if you have it)
     git tag -d v0.9.0-beta.1
     # Push deletion
     git push origin :refs/tags/v0.9.0-beta.1
     # Retag locally
     git tag v0.9.0-beta.1
     # Push tag
     git push origin v0.9.0-beta.1
     ```

# Website
Merge naev-website:upcoming to main and push. The website should update.

# App Stores

### Stable releases only: 

1. Visit [the SteamWorks builds page](https://partner.steamgames.com/apps/builds/59853).
2. Create a new app branch with the name of the previous version (e.g. '0.8.2').
   - Take note of the build number that is currently on the default branch. 
3. Update the default branch to the newly pushed build. 
   - Workflows aren't allowed to touch the default branch, so this step is manual.
4. Update the previous version's app branch with the old release build.

#### Update Steam Soundtrack
1. Visit [the SteamWorks builds page](https://partner.steamgames.com/apps/landing/1411430).
2. Update the default branch to the newly pushed build. 
   - Workflows aren't allowed to touch the default branch, so this step is manual.

### Steam announcements:
1. Visit [the SteamWorks landing page](https://partner.steamgames.com/apps/landing/598530)
2. Navigate to `Community & Moderation`, `Post/Manage Events & Announcements`, and clone/edit the appropriate template in the `Drafts (hidden, unpublished)` section.
   - Follow the instructions in the template.
   - You should be able to import HTML from the website.
3. Ensure you link the announcement with the current build that is being announced
   - The `beta` branch for pre-release announcements
   - The `default` branch for stable release announcements.

### Itch announcements: 
1. Visit [the itch.io devlog page](https://itch.io/dashboard/game/749525/devlog).
   - Can be done through the Itch client as well.
2. Write a new post.
3. Make sure the right files are attached to the devlog post
   - This should be the release artefacts for Linux, macOS and Windows (and the soundtrack for stable releases.)

### Discord announcements
1. Send an announcement in the [#announcements](https://discord.com/channels/661743268505190400/780636444788129852) channel letting people know a new release is available.

### Branching after major releases
(FIXME: writing this down too long after last time we did this, may have forgotten a few things.)
As soon as any post-release commits besides bug fixes gets pushed, "main" will no longer refer to the latest release series.
This means it's time to push a named branch (such as "0.9.x") based off the released version, to be used for bug fixes.
To ensure Weblate translation updates are backported when compatible, sign in and [create a new component](https://hosted.weblate.org/create/component/?project=832) named like "naev-0.9.x". Configure it like the closest sibling project, and it will properly associate with the new git branch and keep the translation branches as synced as possible.
We'll eventually want to close the Weblate projects for branches we're done updating -- Weblate traffic can get pretty noisy when we double it, let alone triple it.

# Rejoice
It's time to celebrate with pineapple pizza, Naev's official party food.