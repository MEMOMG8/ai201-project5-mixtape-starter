# Mixtape Bug Hunt — Submission

## Commit History

![git log --oneline on bugfix/mixtape showing one commit per bug fix](git-log-screenshot.png)

## AI Usage

I used Claude (via Claude Code) as a pair-programming tool throughout this project, directing its focus at each step and reviewing everything it produced before it went into the codebase or this document.

**Codebase orientation (Milestone 1):** I directed Claude through the codebase file by file - `routes/songs.py`, then `services/notification_service.py`, then `models.py`, then `services/playlist_service.py`, then the remaining files - using the "file summary" prompting pattern (explain what a module is responsible for and what each function does) before moving to the next one. I used its explanations to build out the Codebase Map in `submission.md`, reviewing and adjusting the wording as I went rather than transcribing verbatim. During this read-through, Claude flagged two things worth noting before any bug was confirmed: `rate_song()` missing a `create_notification()` call that its sibling function `add_to_playlist()` has (this turned out to be Issue #4), and `get_playlist_songs()` returning `songs[:-1]` instead of `songs` (Issue #5). I recorded both as observations, not confirmed bugs, until I reproduced them myself in Milestone 2.

**Reproduction and debugging (Milestones 2-3):** This is where I had to push back on Claude's analysis twice rather than accept its first read. For Issue #3 (search duplicates), its initial read of the code assumed a missing `.distinct()` on a join would cause duplicate results - a reasonable read that matched the repo's own seed data comments and test docstrings. I had it actually run the search against the live seeded DB, exhaustively test single-letter queries, and run `tests/test_search.py` directly, and the bug didn't reproduce: this SQLAlchemy version auto-deduplicates fan-out joins on full ORM entities, which the code (and the test comments) assumed didn't happen. I made the same call on Issue #2 (Friends Listening Now): I had Claude test the exact 24-hour cutoff at multiple boundary points (23:59/24:01) and check raw SQLite storage for timezone issues, and no discrete code defect held up. Rather than forcing a fix onto code that wasn't actually broken, I decided to document the negative finding and move on with #1, #4, and #5 as my three.

For the three bugs I did confirm, I had Claude isolate `update_listening_streak()` directly in a Python shell to simulate a Sunday (the sandbox's real clock was a Monday, and the bug is day-of-week dependent) rather than wait for an actual Sunday, and verify each fix with direct DB queries and curl requests before/after. I also had it run the existing pytest suite after every fix to check for regressions, which is how I found the repo already had tests (`test_playlist_returns_all_songs`, `test_streak_increments_on_sunday`) written with comments describing the exact bugs I'd found - solid confirmation my fixes were correct.

**Where I verified/overrode it directly:** every fix diff, every RCA entry, and the final choice of which 3 bugs to commit to were reviewed by me before anything was written to the file or committed. I made the call to swap Issue #3 out for Issue #2 (and then, after #2 also failed to reproduce, to keep #1/#4/#5 as the final three) rather than accepting the first hypothesis offered.

## Codebase Map
1. File roles
routes/songs.py - song-related HTTP routes (search, get detail, rate, listen). Each route just validates input, calls a service function, and maps the result/exception to a JSON response.

service/notification_service.py - creates/reads Notification rows, and also (a bit oddly) owns rate_songs, which persists Rating records.

models.py - defines the 7 SQLAlchemy models (User, Tag, Song, ListeningEvent, Rating, Playlist, Notification) and 3 association tables (friendships, song_tags, playlist_entries). Every model has a to_dict() used for JSON serialization in the routes.

app.py - Flask app factory. Creates the app, configures the DB URI (DATABASE_URL env var, falls back to local SQLite), initializes the shared db instance every model/service imports, registers the four blueprints (songs, playlists, users, feed) under their URL prefixes, and calls db.create_all().

services/streak_service.py - record_listening_event() logs a ListeningEvent and calls update_listening_streak(), which increments the user's streak on consecutive-day listens and resets it to 1 on a gap.

services/feed_service.py - get_friends_listening_now() returns friends' most recent song within a rolling 24-hour window, deduped to one entry per friend. get_activity_feed() is not time-filtered - just the last N events from friends.

services/search_service.py - search_songs() queries Song by title/artist (case-insensitive), outerjoined against the song_tags association table so tags can be attached to results.

routes/playlists.py, routes/users.py, routes/feed.py - same thin pattern as routes/songs.py: parse input, call one service function, map the result or a ValueError to a JSON response and status code.

seed_data.py - wipes and rebuilds the DB with 5 users (with friendships), 25 songs split into 0-tag/1-tag/3+-tag groups, a mix of recent (10-20 min old) and older (2-58 hrs old) listening events, preset last_listened_at values for streak testing, 3 playlists with position-ordered songs, and one manually-seeded working notification as a reference example.

2. Data Flow
    1. Request comes in: POST /songs/<song_id>/rate with a JSON body.
    2. routes/songs.py's rate() function reads user_id and score out of the JSON body.
    3. If either is missing, it returns a 400 error immediately ("user_id and score are required").
    4. Otherwise it calls notification_service.rate_song(user_id, song_id, int(score)).
    5. Inside rate_song(): it checks score is between 1 and 5 (raises ValueError if not), checks the song exists (raises ValueError if not found), checks the user exists (raises ValueError if not found).
    6. It looks up whether this user already has a Rating for this song. If yes, it updates the existing row's score. If no, it creates a new Rating row.
    7. It commits the session and returns the Rating object.
    8. Back in the route: on success, it serializes the rating with .to_dict() and returns it with status 201. On ValueError, it returns the error message with status 400.

3. Observation

State is a comparison: add_to_playlist(), defined in the same notification_service.py file, has the same overall shape as rate_song() - validate inputs exist,then persist a change - but it ends with one extra step rate_song() doesn't have:a call to create_notification() that tells the song's original sharer (song.shared_by) that their song was added to a playlist. rate_song() never calls create_notification() anywhere, even though the module's own docstring says notificaitons should fire "when friends interact with a users's shared song." 

4. Data model notes

playlist_entries (the Playlist<->Song join table) is not a plain join table - it carries extra columns: position (explicit ordering), added_by, and added_at. So a song's place in a playlist is a stored value, not derived from insertion order or row id. Anything about playlist ordering will hinge on this position column.

Rating has a UniqueConstraint("user_id", "song_id") - this is why rate_song() (in notification_service.py) has to check for an existing rating and update it rather than always inserting a new one.

5. Observation - services/playlist_service.py

get_playlist_songs() builds the songs list via a query that joins Song to playlist_entries, filters to the given playlist, and orders ascending by position - so the ordering logic itself looks correct. But the return statement does `songs[:-1]` instead of `songs`, a Python slice that drops the last element of any list. Every call to this function will omit whatever song is in the last position of the playlist, regardless of playlist length. Noted as an observation, not yet confirmed against the issue list.

6. Observation - services/streak_service.py

update_listening_streak()'s increment branch reads `elif days_since_last == 1 and today.weekday() != 6:` - weekday() == 6 means Sunday. So on a Sunday, even when the user listened on consecutive days (days_since_last == 1), that extra weekday check is False, the condition falls through to the else branch, and the streak resets to 1 instead of incrementing. Not yet confirmed by reproduction, but lines up with Issue #1's description.

7. Observation - services/search_service.py

search_songs() queries Song outerjoined against the song_tags association table, but never calls .distinct() and doesn't select only Song columns distinctly. A song joined against a table with multiple matching tag rows will come back as one result row per tag row - so a song with 3 tags could appear 3 times in the results. seed_data.py deliberately builds a "3+ tags" group of songs and comments that it exposes Issue #3, which matches.

## Root Cause Analyses

### Issue #5: The last song in a playlist never shows up
- How I reproduced it: Queried the seeded DB directly to confirm "Late Night Vibes" has 7 songs in `playlist_entries` at positions 1-7. Then hit `GET /playlists/<id>/songs` and got back only 6 songs - cut off after position 6 ("Golden Hour"), missing position 7 ("Free Throws"). Confirmed this happens for every playlist regardless of size, not just this one.
- How I found the root cause: Traced `routes/playlists.py`'s `get_songs()` to `playlist_service.get_playlist_songs()`. The query itself (join `Song` to `playlist_entries`, filter by playlist, order ascending by `position`) builds the songs list correctly and in the right order. The return line, though, does `[song.to_dict() for song in songs[:-1]]` instead of `songs`. That `[:-1]` slice is the exact moment I was confident - a plain Python slice that unconditionally drops the last element of any list, unrelated to the query logic above it.
- The root cause: `get_playlist_songs()` correctly queries and orders all songs in the playlist, but its return statement slices off the last element (`songs[:-1]`) before converting to dicts. This has nothing to do with playlist size or position values - it always drops whichever song ends up last after sorting, on every call, for every playlist.
- My fix and side-effect check: Changed `songs[:-1]` to `songs` in `services/playlist_service.py`. Re-ran the request against "Late Night Vibes" and confirmed all 7 songs now come back in the correct order, including "Free Throws" at the end. Ran the full test suite (`pytest tests/`) - `tests/test_playlists.py::test_playlist_returns_all_songs` (which asserts `len(songs) == 5` and has a comment "Bug causes this to return 4") and `test_playlist_returns_songs_in_order` both now pass, along with `test_empty_playlist_returns_empty_list` (empty-playlist edge case still returns `[]` correctly, since slicing an empty list was never the issue). No other tests were affected.

### Issue #4: I got notified when a friend added my song to a playlist but not when they rated it
- How I reproduced it: Recorded nova's notification count via `GET /users/<nova_id>/notifications` (count=1, the seeded playlist-add notification). Had a different user (kenji, not the song's sharer) rate nova's song "Still Waters" via `POST /songs/<song_id>/rate`. The rating was created successfully (score saved, 201 response). Re-checked nova's notifications afterward - still count=1, no new entry. Confirmed the rating pipeline works but never produces a notification.
- How I found the root cause: This lead actually came from the codebase-orientation phase, before any bug-specific investigation - reading `notification_service.py` for the codebase map, `rate_song()` and `add_to_playlist()` sit in the same file with the same validate-then-persist shape. `add_to_playlist()` ends with a guarded call to `create_notification()` (only fires if `song.shared_by != added_by_user_id`, to avoid self-notifying); `rate_song()` has no equivalent call anywhere in its body, and no other function in the file calls `create_notification` on `rate_song`'s behalf. The module's own docstring ("Notifications are generated when friends interact with a user's shared songs") describes exactly the behavior `rate_song` doesn't implement. Reproduction above confirmed this wasn't just a doc inconsistency - the notification genuinely never fires.
- The root cause: `rate_song()` in `services/notification_service.py` persists the `Rating` (insert or update) and returns, but never calls `create_notification()`. This isn't a broken conditional or a typo - the notification step is architecturally absent from this function, even though the sibling function `add_to_playlist()` in the same file implements the identical "notify the original sharer" pattern for a different kind of interaction.
- My fix and side-effect check: Added a block after the `db.session.commit()` in `rate_song()`, mirroring `add_to_playlist()`'s pattern exactly: if `song.shared_by != user_id`, call `create_notification(user_id=song.shared_by, notification_type="song_rated", body=f"{rater.username} rated your song '{song.title}' {score}/5.")`. Verified: (1) kenji rating nova's song now produces a `song_rated` notification for nova with the expected body text; (2) nova rating her own song does not create a self-notification (count stayed the same), matching the guard behavior already established by `add_to_playlist`. Ran the full test suite - no regressions (the only failure is the still-unfixed Issue #1 streak test).

### Issue #1: My listening streak keeps resetting
- How I reproduced it: The sandbox's clock was mid-week (a Monday), so I couldn't trigger this via a live HTTP request on an actual Sunday. Instead I isolated `update_listening_streak()` directly in a Python shell (per the assignment's suggested execution-tracing strategy): set a test user's `listening_streak=4` and `last_listened_at` to a Saturday, then called `update_listening_streak(user, sunday)` with `sunday` one calendar day after that Saturday - a legitimate consecutive-day listen. Expected the streak to increment to 5; instead it reset to 1.
- How I found the root cause: Read `services/streak_service.py`'s `update_listening_streak()`. The increment branch reads `elif days_since_last == 1 and today.weekday() != 6:`. I confirmed via a quick check that Python's `datetime.weekday()` returns 6 for Sunday. So the branch requires both "exactly one day since last listen" AND "today is not Sunday" to increment - meaning on any Sunday, even a genuinely consecutive-day listen fails that second condition, falls through to the `else`, and resets the streak to 1. The isolated reproduction above confirmed this exact behavior with real values before I changed anything.
- The root cause: The streak-increment condition in `update_listening_streak()` has an extra, incorrect clause - `today.weekday() != 6` - that excludes Sundays from ever being treated as a valid consecutive-day increment, regardless of how many days actually passed. Since `weekday()` returns 6 specifically for Sunday, this clause silently forces every Sunday update into the "reset to 1" branch instead of the "increment" branch, even when `days_since_last == 1` correctly indicates the user listened on consecutive days.
- My fix and side-effect check: Removed the `and today.weekday() != 6` clause, leaving `elif days_since_last == 1:` as the sole condition for incrementing. Re-ran the isolated Saturday-then-Sunday reproduction and confirmed the streak now correctly increments (4 -> 5) instead of resetting. Ran the full test suite: all 13 tests pass, including `tests/test_streaks.py::test_streak_increments_on_sunday` (previously failing) and, critically, the other streak tests that establish the boundaries this fix must not break - `test_streak_starts_at_1_for_new_user`, `test_streak_increments_on_consecutive_day`, `test_streak_does_not_double_count_same_day`, and `test_streak_resets_after_skipped_day` (a genuine skipped day still resets to 1, Sunday or not) all still pass.