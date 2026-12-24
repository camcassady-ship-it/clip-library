# Byrd Baseball: Clip Library (Position Replays)

Static site for William Byrd High School Baseball (Coach Cameron Cassady). It has 132 MLB clips from Baseball Savant, grouped by situation: Double Plays, PFP: Pitcher Fielding Plays (3-1, 1-3, 1-6/1-6-3, 1-5), Slow Rollers, Backhand & Range, Relays & Cutoffs, Outfield Assists, First Base Throws (3-6, 3-2, 3-5), 1B Picks & Stretches (3-1 feeds and long throws), Catcher Throw-Downs (caught stealing 2nd and 3rd), Bunt Defense, Pickoffs & Rundowns, Tag Plays, Infield-In, and Throws Home. The 46 clips from the 2026 postseason carry a "Postseason 2026" badge. Browse by position or play type, then replay each fielder's part of the play.

The home view shows a Watch Now strip and a swipeable shelf for each situation. Filter by position (`P`, `C`, `1B`, `2B`, `SS`, `3B`, `OF`), search, or pick a Situation to switch to a matching-play grid. Tap a thumbnail to open the player: **Full play**, one replay button per position that touches the ball, 1× / 0.5× / 0.25×, Loop, timeline bars, and Prev / Next. A position button seeks within the single clip mp4 and plays only that window.

- `clips.json` holds `categories[] → plays[]`, each with `segments` (`start` and `end` in seconds, plus `confidence`).
- `clips/` holds the H.264 mp4s, 960×540, faststart.
- `posters/` holds the poster frames.
- Links: a situation id (for example `#relays`) filters to that shelf or grid, and a play id (for example `#ps01` or `#dp09`) opens that play. The old `#part1`, `#part2` and `#postseason-2026` links open the top of the page.

The old Part 2 site (clip-library-part-2) redirects here.

To adjust a fielder's start and end times, open `?edit=1` (or the small **Edit segments** link in the footer). Changes stay on that device until they are copied and applied to `clips.json`.
