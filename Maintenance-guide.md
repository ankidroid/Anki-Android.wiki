## Workflows

### 🌐 Sync Translations

- Wait at least _30 minutes_ before triggering a re-sync, due to Crowdin limits.

## Localization Administration
Updating the main strings from Git to Crowdin is a pretty delicate thing. Uploading an empty string.xml for instance would delete all translations. And uploading changed strings delete as well all translations. This is the desired behavior in most cases, but when just some English typos are corrected this shouldn't destroy all translations.

In this case, it's necessary to:

  1. rebuild a download package at first (option "r" in script [currently broken])
  1. download all translations (update-translations.py)
  1. upload the changed strings
  1. reupload the translations (option "t" and language "all").

## CI

Ensure there are no failures in the [unit test workflow](https://github.com/ankidroid/Anki-Android/actions/workflows/tests_unit.yml?query=event%3Aschedule)  (scheduled daily).

## Dependabot

Monitor dependabot PRs that come in against the `dependency-updates` branch.

The flow for dependency updates is a circle 

- dependabot makes PRs to [the `dependency-updates` branch](https://github.com/ankidroid/Anki-Android/tree/dependency-updates)
- if they pass CI and look good, a maintainer will merge them to the dependency branch
- periodically a maintainer will [make a PR](https://github.com/ankidroid/Anki-Android/pulls?q=is%3Apr+dependency+updates) to the main development branch from the `dependency-updates` branch (now with a few dependency updates, most likely)
- if the PR to the main development branch passes, typically it will be squash-merged to main development branch
- the maintainer will take a local clone of the `dependency-updates` branch, rebase it to the main development branch
- the locally up-to-date dependency updates branch will be force-pushed back to the github `dependency-updates` branch
- the cycle repeats: dependabot makes PRs to the `dependency-updates` branch, etc

If dependabot needs configuration changes (to ignore a dependency or a version), the configuration should be done in the [`.github/dependabot.yaml`](https://github.com/ankidroid/Anki-Android/blob/main/.github/dependabot.yml) file, not via any UI interaction. The difference is that the YAML config is reviewable text while the UI modifies some opaque database and thus is not manageable or reviewable.

## ACRA

### Deobfuscating stack traces

1. Download and extract `z-proguard-mappings.tar.gz` from the relevant build in [Releases](https://github.com/ankidroid/Anki-Android/releases)
2. Run `retrace`
    * macOS command: `pbpaste | "${ANDROID_SDK_ROOT}/cmdline-tools/latest/bin/retrace" "/Users/davidallison/Downloads/proguard-ad-2-23-a6/build/outputs/mapping/fullRelease/mapping.txt" | sed "1d" | pbcopy`
