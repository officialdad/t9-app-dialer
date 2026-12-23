---
description: Release a new version by merging the release-please PR
---

Release a new version. release-please owns `versionName`, `CHANGELOG.md`, the `vX.Y.Z` tag, and the GitHub release, so do not edit or create those by hand:

1. Find the open release PR that release-please maintains on `main`. If there is none, report that no releasable commits have landed and stop
2. Check that `versionCode` in `app/build.gradle.kts` is higher than in the last release tag. release-please does not change it. If it is not higher, increment it by 1 in a separate PR and get that merged first
3. Show the user the proposed version and changelog, and ask for confirmation before merging the release PR
4. After the merge, report that GitHub Actions will build the APK and attach it to the release
5. Rewrite the release notes for end users with `gh release edit <tag> -n <string>`. Highlight only the new features and improvements that matter to them
