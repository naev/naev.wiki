# Pre-work
* Ensure translations are up to date. (`meson compile naev-pot`, commit, push, let Weblate do its thing.)
* Communication: have the CHANGELOG ready, have a blarg post staged in naev-website:upcoming.
* Commit an update to meson.build which bumps the project version.

# Tagging

```bash
git tag v0.9.0-beta.1
git push origin v0.9.0-beta.1
```

Nervously watch https://github.com/naev/naev/actions/workflows/naev_prerelease.yml (alpha/beta) or https://github.com/naev/naev/actions/workflows/naev_release.yml (final release).

Bad things happen. To redo a tag:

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

If you have the power, visit [the steam builds page](https://partner.steamgames.com/apps/builds/598530) and update the appropriate branch to the newly pushed build. Workflows aren't allowed to touch the app branches, so this step is manual.

Steam announcements can be added through the [landing page](https://partner.steamgames.com/apps/landing/598530): Community & Moderation, Post/Manage Events & Announcements, and clone/edit the last one. You should be able to paste HTML from the website.

Itch announcements can be added through the client as well: Edit game, Devlog, Write a new post.

# Rejoice
It's time to celebrate with pineapple pizza, Naev's official party food.