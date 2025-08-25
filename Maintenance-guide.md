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


