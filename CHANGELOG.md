# Changelog

## 0.1.2-beta.3 — Startup retry handling

- Use the existing Squeezebox server connection directly for server-level
  controls, so setup does not depend on player discovery finishing first.
- Retry per-player setup with Home Assistant's normal backoff when the
  Squeezebox integration has not discovered that player's coordinator yet.

## 0.1.2-beta.2 — Prerelease metadata fix

- Add `@pssc` as the integration code owner.
- Put the minimum Home Assistant version in `hacs.json`, where HACS and the
  Marketplace read it, instead of the Home Assistant integration manifest.

## 0.1.2-beta.1 — Experimental pre-release

- Add a guarded LMS restart control. It requires a separate confirmation and
  waits for the existing LMS connection to go offline and recover.
- Mark the currently playing playlist item as completed. Reopening that item
  stops playback.
- Raise the minimum supported Home Assistant Core version to 2026.9.0 and use
  its current device registry API for player moves.
- Update the compatibility notes and setup documentation for these changes.

This is an experimental pre-release. Features and configuration may change
rapidly, and breaking changes are expected while compatibility is being
validated.

## 0.1.1 — Documentation update

- Clarify installation through the Home Assistant Marketplace on newer Home
  Assistant versions and HACS on older versions. The HACS link also opens the
  Marketplace on Home Assistant 2026.11 and newer.
- Defer catalog submission until the 1.0.0 release.

## 0.1.0 — Experimental pre-release

This is the first experimental release of LMS Plus. Features and configuration
may change rapidly, and breaking changes are expected while compatibility is
being validated.

### Included

- Per-player lossless, bitrate, stream, queue position, and end-of-queue
  information.
- Playlist To-do controls to play, remove, and reorder queued tracks, with
  configurable summaries and descriptions.
- Current-track rating display and control, using Ratings Light with TrackStat
  as a fallback.
- Per-player repeat, shuffle, crossfade, ReplayGain, sleep timer, end-of-track
  sleep, and daily alarm controls.
- Optional server-level player moves and LMS playlist/library scan controls,
  including a guarded library wipe and rebuild action.
- Reuses the existing Home Assistant Squeezebox integration connections and
  player devices.

### Compatibility

- Compatibility target: Home Assistant Core 2025.11.1 with PySqueezebox 0.13.0.
- Development smoke test: Home Assistant Core 2026.11.1 with PySqueezebox
  0.14.0.
- Track ratings require the LMS Ratings Light or TrackStat plugin.
