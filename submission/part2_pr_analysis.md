# Part 2: Pull Request Analysis

**Repository:** beetbox/beets (https://github.com/beetbox/beets)

I picked beets because its almost fully Python and the PRs have clear descriptions which made it easier to understand what was going on.

---

## PR 1: Playlist Plugin

**Link:** https://github.com/beetbox/beets/pull/3145

### What problem does it solve?
Beets had no way to use .m3u playlist files as a filter. So if you had a playlist saved on your computer you couldn't tell beets "show me songs from this playlist". This PR adds a new plugin that lets you do exactly that using a `playlist:` query like `beet ls playlist:mylist`.

### What files were changed?
- `beetsplug/playlist.py` — new file, the actual plugin code
- `docs/plugins/playlist.rst` — new documentation for the plugin
- `CHANGES.rst` — changelog updated

### How does it solve the problem?
The plugin adds a new query type called `PlaylistQuery`. When you type `playlist:something`, it figures out the file path of the .m3u file. Then it reads the file line by line, skips comment lines (lines starting with `#`), and collects all the music file paths. After that it builds a SQL query like `path IN (...)` to match those paths against tracks in the beets database. This is fast because the matching happens inside SQLite directly.

### What parts of the system are affected?
Only the new playlist plugin is added. Nothing existing is changed so current users are not affected at all. Performance could be an issue for very large playlists but thats a minor thing.

---

## PR 2: Web Readonly Mode

**Link:** https://github.com/beetbox/beets/pull/3877

### What problem does it solve?
The beets web plugin runs a local HTTP server. The problem was anyone on the same network could send a DELETE or PATCH request and delete or edit tracks in your library with no restriction. This PR adds a `readonly` option that blocks those operations by default.

### What files were changed?
- `beetsplug/web/__init__.py` — main change, added the readonly check to route handlers
- `test/test_web.py` — new tests for readonly and non-readonly behavior
- `docs/plugins/web.rst` — docs updated to explain the new option
- `CHANGES.rst` — changelog updated

### How does it solve the problem?
When the plugin starts it reads the `readonly` value from the config file and stores it in Flask's app config. Then at the top of the DELETE and PATCH route handlers there is a simple check — if readonly is true, return a 405 error immediately without touching the database. GET requests are not affected. If someone wants write access they can set `readonly: false` in their config file.

One interesting thing — the first version of this PR had a bug where the config value was being read but never actually stored in Flask's app config. The reviewer caught it and the author fixed it before merging.

### What parts of the system are affected?
Only the web plugin is affected. This is a breaking change for users who were using DELETE or PATCH — they will need to add `readonly: false` to their config. Everyone else is unaffected.

---

*I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflects my personal understanding and has been written in my own words.*

*Plus i would like add that i used AI tools to understand some concepts in this work*