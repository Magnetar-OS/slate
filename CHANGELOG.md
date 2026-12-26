# Changelog

All notable user-facing changes to Slate. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.5.10] - 2026-12-26

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `ea55b48`).
- Built with Rust 1.101.0, now the minimum supported version (was 1.100.1).
- Built on zbus 6.9, cosmic-pim 8.0.2 and cosmic-ext-widgets 1.3.5.

## [1.5.9] - 2026-12-22

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `19129b6`).
- Built on cosmic-pim 8, jiff 1.1.1 (as libcosmic's calendar now is),
  zbus 6.8 and cosmic-ext-widgets 1.3.4.

## [1.5.8] - 2026-11-28

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `009fb9d`).
- Built with Rust 1.100.1, now the minimum supported version (was 1.100.0).
- Built on cosmic-pim 7 and jiff 1.0.3.

## [1.5.7] - 2026-11-20

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `be7937d`).
- Built with Rust 1.100.0, now the minimum supported version (was 1.99.1).
- Built on cosmic-pim 6, jiff 1.0 (as libcosmic's calendar now is),
  zbus 6.5 and notify-rust 4.19.

## [1.5.6] - 2026-11-07

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `dd108aa`).
- Built on zbus 6 and cosmic-pim 5, as libcosmic now is, and on jiff 0.2.39.
  Replies still reach an Envelope from before Scheduling2.

## [1.5.5] - 2026-11-01

### Changed

- Built on cosmic-pim 4.1.1 and the latest releases of its other dependencies:
  tokio 1.54, jiff 0.2.38 and rust-embed 8.13.

## [1.5.4] - 2026-11-01

### Fixed

- Saving an event no longer overwrites a version a sync pulled while the
  editor was open, which the next push then replaced on the server with the
  stale edit. The save is refused instead: the editor stays open and says
  so, your version is kept beside the event's file, and saving again
  replaces the other version on purpose.

### Changed

- Built on cosmic-pim 4.1.

## [1.5.3] - 2026-11-01

### Fixed

- In the week and day views, the scrollbar no longer covers the right edge
  of the last day's events, and the all-day band's columns line up with the
  day headers and the hour grid.
- The header title stays on one line. A week or agenda range that spans two
  months is written "26 Oct – 1 Nov 2026"; spelt out, it wrapped onto a
  second line in the header.
- Search results keep clear of the scrollbar.
- The attendee list's add and remove buttons have tooltips.
- The event editor and the settings page no longer nest a scrollable inside
  the drawer's own, which could never scroll.
- With more calendars than the sidebar rail can show, its scrollbar sits
  beside the calendars instead of over them (cosmic-ext-widgets 1.3.1).

## [1.5.2] - 2026-11-01

### Fixed

- The view switcher in the header bar sizes each tab to its label, so the
  active tab no longer reads "Mont" at Spacious density or in a language
  with longer names.
- The header bar's buttons dim with the window controls when the window is
  not focused.

### Changed

- Built on cosmic-ext-widgets 1.3.0, whose `header_button` replaces Slate's
  own copy of it.

## [1.5.1] - 2026-11-01

### Changed

- Built on cosmic-pim 4 (rusqlite 0.41).

## [1.5.0] - 2026-11-01

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `95236a9`).
- The calendar opened from the panel applet or the launcher runs as its own
  unit of the user's systemd session, through libcosmic's new launcher.

## [1.4.0] - 2026-10-21

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `430f3d4`) with
  Rust 1.99.1.
- Escape pressed in a text field now does what Escape does elsewhere in the
  window — closes quick add, closes the side drawer with the event or
  task editor in it, or clears the search. It used to only take the focus out
  of the field, so it took a second press.

## [1.3.0] - 2026-10-13

### Added

- Add account opens the desktop's Accounts window, which takes an address and
  works out the rest; the account it adds brings mail and contacts to Envelope
  and Circle too. The server form stays, as Add a server, for a CalDAV server
  typed in by its address, and opens by itself where the Accounts window is
  not installed.
- An account added in another application — the Accounts window, Envelope,
  Circle — appears on the Accounts page within a couple of seconds, without a
  restart, and its calendars are fetched at once.
- The attendee field completes from the address book — Circle's contacts —
  from two letters of a name or an address. A pick invites the person under
  their name; somebody already invited is not offered again. The book is
  read again each time a new attendee is begun, so a contact added
  meanwhile is offered.
- An account GNOME Online Accounts keeps has a Manage in Accounts button
  instead of Remove: it opens the Accounts window, where it is removed.
  Removed here, it was linked again from GNOME Online Accounts. Without the
  Accounts window installed, Slate says where the account is kept.

### Fixed

- Add a server signs in to the server before it saves the account. A wrong
  password used to be saved as typed and fail later as a sync error; now the
  form stays open and says the server did not accept it. A server with
  address books but no calendars is accepted too.
- `cal standup` in the COSMIC launcher finds the standup. It never had: the
  launcher plugin was installed under `/usr/share`, where pop-launcher does
  not look, and its manifest was written in a form pop-launcher refuses to
  read. The plugin is now installed under `/usr/lib/pop-launcher/plugins` — or
  `~/.local/share` for a per-user install — with its program linked in beside
  it, and the manifest is one pop-launcher loads.

### Changed

- Built against cosmic-pim 3.2.0 and libcosmic `a6ac45c`. An account made
  from a provider manifest (Google, Fastmail, …) now finds its address books
  as well as its calendars. A calendar server that refuses the password is
  reported as refusing it, not as a server that could not be reached.
- The Accounts page shows where such an account's calendars are. cosmic-pim
  3 stores it without an address of its own, and its row showed only the
  login followed by a dangling separator.

## [1.2.3] - 2026-10-03

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `5a8bd94`).

## [1.2.2] - 2026-09-30

### Changed

- Built against cosmic-pim 2.2.

### Fixed

- A reminder set whole days before an event ("1 day before") fires at the
  event's time of day again when a clock change falls in between: 09:00 the
  day before a 09:00 event, not 08:00 or 10:00. 1.2.1 counted those days as
  exact 24-hour spans. A reminder set in hours ("24 hours before") is still
  exact. For an event with a time zone, the days are counted in that zone.
- An imported event or a new invitation is written and queued for upload
  in one step, under the calendar's lock, like every other change. Its new
  file used to be queued in a second step, and an import of only new
  events took no lock at all.

## [1.2.1] - 2026-09-30

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `6af8b70`).
- Built against cosmic-pim 2.1 and the current COSMIC libraries (libcosmic
  `6af8b70`).

### Fixed

- Reminders another app set relative to the end of an event, or at a fixed
  time, now fire, and the event editor lists them. They were ignored, so an
  event whose only reminder was one of those looked as if it had none and
  got the calendar's default reminder instead.
- A reminder an hour or two before an event just after the clocks go forward
  fires. Reminders are now worked out in real time rather than on the wall
  clock, where that one landed in the skipped hour and never fired. A
  reminder whole days ahead of an event across a clock change now comes an
  hour earlier or later on the wall clock than before.
- A change saved while a sync was running can no longer be overwritten by
  the server's copy. The change and its place in the upload queue are now
  made as one step, where a sync could land between the two, find the
  change not yet queued and replace it. Moving an event between two synced
  calendars is one such step for both of them.
- Changing how often a series from another app repeats keeps the rest of its
  rule as that app wrote it: the first day of the week and the spelling of
  its end date. The whole rule used to be rewritten from the editor's
  fields, which dropped the one and could move the other by a day.
- Adding, changing or removing a reminder on an event that already exists is
  saved. The editor accepted the change and the save dropped it.
- Moving a repeating event to another calendar takes its changed occurrences
  with it. They were deleted.
- A calendar subscription whose feed comes back cut short, or suddenly empty,
  no longer loses its events: a truncated or oversized feed is refused, and an
  empty one is fetched again before it is believed.
- An invitation or cancellation mailed by someone other than the meeting's
  organizer is refused with a message. Envelope now tells Slate who each
  message was from; until now only an invitation that named no organizer
  could be refused.
- An invitation sent to one of an account's aliases is recognised and
  answered as that alias, and the reply is mailed from it. It was turned away
  as not addressed to the account.

## [1.2.0] - 2026-09-29

### Added

- Rename, recolour and delete calendars kept on this computer, in Settings.
- Reminders in the event editor: add them from presets, from the start of the
  event up to a week before, or remove them.
- Snooze on reminder notifications: the reminder comes back ten minutes
  later, even if the app or the daemon restarted in between.

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `03d7dcb`).
- Built against cosmic-ext-widgets 1.0.1: the nav rail no longer widens to the full row, and a sidebar created hidden slides in the first time it is shown.
- The invitation dialog shows its date as the rest of the app does ("Tue 4
  August 09:00") rather than as an ISO date.
- Removing an account asks first: it removes the account from every Magnetar
  app and forgets its password.
- Built against cosmic-pim 2 (without its mail stack, which Slate does not use): sync state is now written under a lock shared by every process, so a sync pass can no longer lose a change queued by the app or another suite app.
- Sync results are worded in the interface language, and say when an account's address books could not be reached instead of reporting the account as up to date.

### Fixed

- The main window responds to the mouse again when maximised (libcosmic
  `03d7dcb`).
- Editing an invitation you received no longer bumps its `SEQUENCE`, so the
  organizer's later updates and cancellations are applied instead of being
  dropped as out of date.
- Saving an event without touching its repeat settings keeps its recurrence
  rule exactly as written; a rule from another client could previously gain
  or lose its last occurrence.
- Changing *all events* of a series: deleted occurrences stay deleted when the
  time moves, and switching the series to or from all-day now takes effect
  instead of writing a 24-hour timed block or an invalid all-day end.
- The panel applet lists the week in order: an all-day event later in the week
  no longer appears above today's meetings under a repeated date heading.
- The launcher plugin answers only queries that start with `cal `. It had no
  routing pattern, so it searched the calendar on every keystroke typed into
  the launcher and mixed events into unrelated results.
- Reminders keep firing while the window is open after the background daemon
  stops, and are not shown twice when the daemon starts after the window.
- A reminder is no longer shown a second time when the daemon restarts (an
  upgrade, a new login) or hands over to the open window within minutes of
  its trigger.
- Reminders set more than a day ahead of their event ("2 days before",
  "1 week before") now fire; they were never shown. A reminder for a later
  day says which day.
- The Join button on a reminder notification finds the meeting link in the
  event's description or its conference property, where invitations usually
  put it, not only in the location.
- The summary of reminders missed during a suspend no longer comes up empty
  when a clock tick lands before the resume signal.
- After a timezone change (travel, automatic time zone) reminders fire on time
  and "today" is right without restarting the app, the panel applet or the
  daemon.
- "Sync now", adding an account and feed refreshes go through the background
  daemon while it runs, instead of starting a second sync pass beside it
  that could lose queued changes; reminders no longer wait on a sync pass.
- A link whose host only contains a meeting service's name, such as
  `zoom.us.example.net`, no longer gets a Join button.
- Deleting one changed occurrence of a repeating event no longer deletes the
  whole series from the CalDAV server, and deleting one of several tasks
  stored together no longer deletes the others there.
- Moving an event to another calendar removes it from the old calendar's
  server, instead of leaving a copy there that the next sync brought back as a
  duplicate.
- When a saved change cannot be queued for upload to its server, Slate says
  so instead of reporting success.
- An invitation that could not be answered (no writable calendar, no address
  for the account) stays in the queue to retry, and the same invitation
  delivered twice is asked about once; a newer revision replaces the older
  one.
- Declining an invitation you had accepted before removes it from the
  calendar, instead of leaving it there marked accepted.
- Adding or removing an account no longer undoes the calendar bindings a sync
  recorded since the app started.
- Export asks which calendar to save, instead of always exporting the first
  one on disk.
- Editing an event whose time is floating or in UTC keeps it that way, instead
  of pinning it to the local time zone.
- Undo and redo refuse, with a message, when the event has changed since
  (for example by a sync) instead of overwriting that change, and say when
  only part of a change could be restored.
- If saving a "this and following" edit fails after the series was split, the
  split still reaches the server and can be undone.
- In-app search finds words in an event's description, not only in its title
  and location.
- The secondary time zone column is right in a week where either zone changes
  to or from summer time.
- Quick add gives an event without an end time its calendar's default length,
  as the editor does, instead of always an hour.
- Events imported into a synced calendar are uploaded to its server.
- A repeating event that "ends on" a date ends on that day in its own time zone; the end was measured in UTC, so series could run a day long or stop a day early, and an all-day series got an invalid end.
- An all-day event on the day the clocks go back no longer spills into the next day.
- Deleting one instance of an accepted meeting, or everything from one instance on, no longer changes its revision number, so the organizer's later updates still apply.
- Moving every event of a series to a new time takes its individually changed occurrences along, instead of leaving each one at the old time beside the moved series.
- An invitation or cancellation that was not sent by the meeting's organizer is refused with a message, instead of being added to the calendar or cancelling a meeting.
- A sync conflict between an edit and a deletion says which side deleted the event, and its two buttons say what they will do (put it back, or delete it too), instead of offering "Keep mine / Take server's" for an event one side no longer has.

## [1.1.0] - 2026-09-22

### Changed

- Rebuilt against the current COSMIC libraries (libcosmic `03c8f93`).

### Fixed

- Menus are laid out like Envelope's: a divider is a thin rule instead of a
  full-height empty row, and the menu is wide enough that labels are not cut
  off and shortcuts have room beside them.

## [1.0.1] - 2026-09-16

### Added

- Attendees on events, with availability. An event now carries who is invited
  and who called it; the editor lists them, adds and removes them, and — where
  the calendar's server answers RFC 6638 free/busy — says who is free during
  the slot. A server that declines to answer is reported as "would not say",
  never as free.

- A year view: twelve mini months with each day tinted by how busy it is, for
  the "when am I free in March" question the other views answer badly. `Ctrl+5`;
  the task list moves to `Ctrl+6`.
- Per-calendar defaults. A calendar can set its own reminder lead time and its
  own length for new events, overriding the app-wide settings; both are in
  Settings, under the calendar's name.
- A missed-reminder summary. Reminders whose moment passed while the machine
  slept are still not replayed one by one, but on resume you now get a single
  "N reminders passed while this machine was asleep" instead of silence.

- A collapsible sidebar. The header now carries the standard COSMIC nav-bar
  toggle, mirrored by View → Sidebar and `Ctrl+B`. It was previously always
  open, and vanished with no way back when the window was narrowed.
- The sidebar has three widths, and slides between them. Each press of the
  toggle takes it a step narrower — full, then a rail of calendar swatches
  with names in tooltips and a press to show or hide each, then gone — and
  from gone back to full. The slide is 200 ms and reverses mid-way if you
  change your mind; libcosmic's own nav bar snaps. Narrowing the window still
  hides the sidebar and widening it brings it back at the width you left it.
- Editing "this and following" occurrences of a repeating event. Saving a
  change now offers all three scopes the delete side already had: this
  occurrence, this and everything after it, or the whole series. Choosing "this
  and following" splits the series — the earlier occurrences keep the original,
  a successor carries the change — preserving the total number of occurrences
  and re-homing any already-modified instances past the split.
- Per-event time zones. An event keeps the `TZID` it was written with and is
  shown in it rather than flattened to yours, and its start and end can sit in
  different zones — which is what a flight is. Settings adds an optional second
  hour column in the week and day views showing another zone beside your own.
- Drag to move, resize, and create events in the week and day views, with a
  preview of where the event will land and snapping to 5, 10, or 15 minutes
  (Settings). Dragging one occurrence of a repeating event asks the same scope
  question saving does. Working hours are now the unshaded band of the day, and
  the week number appears in the grid's corner when week numbers are on.
- An agenda view: the next month of events as one flat, scannable list, grouped
  by day. `Ctrl+4`; the task list moves to `Ctrl+5`.
- Search across every calendar with `Ctrl+F` — titles and locations, six months
  back and a year ahead, nearest first, one row per event. Choosing a result
  jumps to its date and opens it.
- Undo and redo (`Ctrl+Z`, `Ctrl+Shift+Z`) for changes made in Slate, including
  a series split as a single step. Imports, sync, and conflict resolutions are
  deliberately not undoable.
- Quick add (`Ctrl+Shift+N`): type "lunch with Maria Thu 13:00 at Kolonaki" and
  see exactly how it was understood before it is added. English and Greek,
  weekday names, `today`/`tomorrow`, numeric dates, time ranges, and a location
  after "at".
- Calendar subscriptions. Add a feed by URL (`https:` or `webcal:`) under
  Accounts; it refreshes on its own schedule, in the app and in the background
  daemon, and is marked read-only everywhere so it cannot be edited by mistake.
- Meeting links (Meet, Zoom, Teams, Jitsi, BigBlueButton) found in an event's
  location or description get a Join button in the editor, and a Join action on
  the reminder notification.
- Sync conflicts are listed on the Accounts page with what each side calls the
  event, and can be resolved without leaving Slate.

- Invitations. An invitation arriving in Envelope now appears in Slate: a
  dialog shows who invites you, to what, when, and whether the slot is free,
  with Accept / Maybe / Decline. Accepting stores the event and your answer;
  the reply is queued in Envelope's outbox, or — when Envelope is not
  running — you're asked to reply from your mail client. Cancellations from
  the organizer update the calendar on their own, scoped to one occurrence
  or the whole series exactly as sent.
- Per-field conflict resolution. When a sync conflict carries enough history,
  the Accounts page now lists exactly which fields both sides changed and
  lets you pick a side per field — everything undisputed keeps both edits.
  Conflicts whose edits don't overlap offer a one-click "Merge both".
  Keep-mine / take-server's remain for everything else.
- Birthdays from the suite's address book appear as all-day entries in every
  view, with the age when the card states a year. On by default; toggle in
  Settings. Nothing is written to any calendar — they follow the address
  book live.

- Keyboard shortcuts, shown beside their menu entries: `Ctrl+N` new event,
  `Ctrl+1`–`Ctrl+4` views, `Ctrl+T` today, `Ctrl+←`/`Ctrl+→` paging,
  `Ctrl+I`/`Ctrl+E` import/export, `Ctrl+R` sync, `Ctrl+,` settings. Escape
  closes the editor and other side panels.
- Import, Export, Sync now, and the Tasks view are reachable from the menu bar,
  which is now split into File and View.
- `--today` and `--new-event` command-line flags, backing the desktop entry's
  actions.
- Recurring events modified by another calendar client are now honoured: a
  `RECURRENCE-ID` override displays in place of the instance it replaces,
  opens in the editor as itself, and can be deleted individually to restore
  the series' own instance. Reminders follow the override's own alarms.
- Occurrence-scoped editing. Saving a change to a repeating event asks whether
  it applies to this occurrence (an override) or the whole series; deleting
  asks for this occurrence, this and following, or the whole series. Opening
  an occurrence now shows that occurrence's own dates rather than the series'
  first ones.

- Events no longer lose what Slate does not display. Saving an event used to
  drop every property this app does not model — its attendees, its organizer,
  `STATUS`, `TRANSP`, `CLASS`, `PRIORITY`, `URL`, `CATEGORIES` and any `X-`
  property — so editing an invitation quietly discarded the invitation. All of
  it now survives a round trip, including parameters on the attendee lines.
- The sidebar scrolls. On a short window the calendar list sat below the
  bottom edge, taking every visibility toggle and the "new calendar" button
  with it.

### Fixed

- Saving a task no longer deletes the other tasks stored in the same file,
  and editing an event keeps the parameters on the properties it does show —
  a title's `LANGUAGE`, and the like. Both were substrate-side; both were
  reachable from ordinary use here, the first by ticking a checkbox on a task
  another program had written alongside others.
- Dragging an event in the week or day view did nothing: the release that ends
  a drag was being swallowed before it reached the code that commits the move.
- Events in the week and day views could not be reached with the keyboard, and
  neither could agenda rows, search results, or days in the year view. All are
  focusable again, and Enter opens them.
- The new-event, previous, next, and cancel buttons in the header and sidebar
  are icon-only and had no accessible name; each now carries one.

### Changed

- The app, applet, daemon and launcher plugin present as **Slate**.
- A second launch now hands its arguments to the running window — a `.ics`
  from a file manager, a date from the applet or launcher — instead of opening
  a second copy.
- The panel applet and launcher plugin are translated, follow settings changes
  instantly, and open the app detached with focus handed over properly.
- Reminder notifications use the same localised wording from the app and the
  background daemon.

### Fixed

- Editing a recurring event no longer risks deleting modified instances that
  another client had saved into the same file.
- The reminder daemon's systemd sandbox no longer blocks the sync engine's
  own writes (contacts, accounts, cache index).
- Keyboard shortcuts work on non-Latin keyboard layouts.

[Unreleased]: https://github.com/Magnetar-OS/slate/compare/v1.5.10...HEAD
[1.5.10]: https://github.com/Magnetar-OS/slate/compare/v1.5.9...v1.5.10
[1.5.9]: https://github.com/Magnetar-OS/slate/compare/v1.5.8...v1.5.9
[1.5.8]: https://github.com/Magnetar-OS/slate/compare/v1.5.7...v1.5.8
[1.5.7]: https://github.com/Magnetar-OS/slate/compare/v1.5.6...v1.5.7
[1.5.6]: https://github.com/Magnetar-OS/slate/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/Magnetar-OS/slate/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/Magnetar-OS/slate/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/Magnetar-OS/slate/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/Magnetar-OS/slate/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/Magnetar-OS/slate/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/Magnetar-OS/slate/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Magnetar-OS/slate/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Magnetar-OS/slate/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/Magnetar-OS/slate/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/Magnetar-OS/slate/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/Magnetar-OS/slate/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/Magnetar-OS/slate/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Magnetar-OS/slate/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/Magnetar-OS/slate/releases/tag/v1.0.1
