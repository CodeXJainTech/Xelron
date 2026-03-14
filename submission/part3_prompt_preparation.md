# Part 3: Prompt Preparation Document

**PR chosen:** #3877 — Web Readonly Mode
**Link:** https://github.com/beetbox/beets/pull/3877
**Repository:** beetbox/beets

---

## 3.1.1 Repository Context

Beets is a command line tool written in Python that helps people organize their music collection. The main thing it does is look at your music files and fix the metadata - things like artist name, album title, track number - by fetching correct info from MusicBrainz which is a big open music database. After fixing the tags it can also rename and move your files into a clean folder structure.

The people who use beets are mostly tech savvy music fans who are comfortable with the terminal and want full control over how their music library is organized.

Beets works through a plugin system. The core is small and most features are optional plugins you enable in a config file. One of those plugins is the `web` plugin which starts a small local HTTP server so you can browse your music library from a browser. This is the plugin that this PR changes.

---

## 3.1.2 Pull Request Description

The web plugin runs a local Flask server. Before this PR it accepted all HTTP methods including DELETE and PATCH with no restrictions. This meant anyone on the same network could delete songs from your library or change track metadata just by sending an HTTP request.

This PR adds a `readonly` config option to fix that. When readonly is true (the default now) the server blocks DELETE and PATCH requests and returns a 405 error. GET requests still work fine. If someone actually needs write access they set `readonly: false` in their config file.

**Old behavior:** DELETE and PATCH always worked, no protection.
**New behavior:** DELETE and PATCH are blocked by default, user has to opt in to enable them.

This is a breaking change — existing users who used DELETE or PATCH need to update their config. But the maintainer agreed that defaulting to safe is the right call.

There was also a bug in the first version where the config value was read but never stored into Flask's app config, so the setting would have been ignored in real use. It was caught in review and fixed.

---

## 3.1.3 Acceptance Criteria

- When readonly is not set in config (default), DELETE `/item/<id>` should return 405 and the item should still exist in the database.

- When readonly is not set in config (default), PATCH `/item/<id>` should return 405 and item data should be unchanged.

- When readonly is not set in config, DELETE and PATCH on `/album/<id>` should also return 405 - not just item endpoints.

- When `readonly: false` is set, DELETE `/item/<id>` should succeed and remove the item.

- When `readonly: false` is set, PATCH `/item/<id>` should succeed and update the item's fields.

- GET requests should work normally regardless of the readonly setting.

- If the `readonly` key is missing from config file completely, it should default to true without throwing any error.

- The readonly value should be read from the beets config file and actually stored in Flask's app config so it works in real usage not just in tests.

---

## 3.1.4 Edge Cases

**1. readonly key missing from config**
The user might not have the `web:` section in their config at all. The code should not crash in this case and should just default to readonly true. Worth testing separately from the case where `readonly: true` is written explicitly.

**2. Test state leaking between tests**
Flask's app config is shared across the app instance. If one test sets `app.config['READONLY'] = False` and the next test doesn't reset it, tests start affecting each other. Each test should set its own readonly state explicitly.

**3. Album endpoints forgotten**
The web plugin has delete and patch endpoints for both items and albums. A partial fix might guard only item endpoints and forget album endpoints. Both need to be protected and both need to be tested.

**4. Wrong value type in config**
Someone might write `readonly: "true"` as a string or `readonly: 1` as a number. The beets config system should handle this but its worth checking that invalid values fail clearly rather than doing something unexpected silently.

---

## 3.1.5 Initial Prompt

You are working on the beets project (https://github.com/beetbox/beets). Beets is a Python command line music library manager. It has a `web` plugin that starts a local Flask HTTP server for browsing the music library. The server also has endpoints that can delete or update tracks and albums in the library.

Your task is to implement the changes from PR #3877. This adds a `readonly` config option to the web plugin that blocks write operations by default.

**What to implement:**

1. In `beetsplug/web/__init__.py` add a `readonly` config key with default value `True`. Read it using `self.config['readonly'].get(bool)` and store it in `app.config['READONLY']` during plugin setup. Do this once at startup, not inside request handlers.

2. Add a guard at the top of these four route handlers — delete item, patch item, delete album, patch album. If `app.config['READONLY']` is True, return a 405 response immediately without touching the database.

3. Write tests in `test/test_web.py` covering:
   - DELETE and PATCH on item endpoints return 405 when readonly is True
   - DELETE and PATCH on item endpoints work when readonly is False
   - DELETE and PATCH on album endpoints return 405 when readonly is True
   - GET requests work in both modes
   - Make sure each test sets its own readonly state so tests don't affect each other

4. Update `docs/plugins/web.rst` to explain the new readonly option and how to disable it.

**Things to be careful about:**
- Both album and item endpoints need to be guarded, not just one
- Missing readonly key in config should default to True without errors
- Use 405 as the status code, not 403
- Read the existing code in `beetsplug/web/__init__.py` first before writing anything

---


*I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflects my personal understanding and has been written in my own words.*

*Plus i would like add that i used AI tools to understand some concepts in this work*