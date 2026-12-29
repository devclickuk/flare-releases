# Changelog

Every change to Flare, generated from the commit history (`tools/changelog.py`). Versions before the repository existed were imported from their GitHub release notes.

## 1.17.26 — 2026-12-29

### Features
- **settings**: a Beta updates toggle (off by default) takes test builds from a beta pre-release instead of the stable release; About marks a beta build; tools/publish.py --beta publishes the beta channel

## 1.17.25 — 2026-12-29

### Fixes
- **settings**: UP on the first row stays on the row instead of jumping to the Settings icon (the screen's own dock item); BACK still parks on the dock

## 1.17.24 — 2026-12-29

### Fixes
- **sports**: a followed club's card is always a card (a club whose channel has no listings was laid out as a competition tile, so it showed the league artwork with the fixture text clipped away); its badge comes from ESPN only (Wikipedia answered with a photograph); the badge is preferred over the provider's generic league icon; the fixture feed is fetched once per league at a time, a failed day is retried, an empty answer never overwrites the cache and is not latched on the tab; Diagnostics lists each followed club's badge, icon, league, feed size and next game
- **sports**: more club-name aliases so badges and fixtures match provider names like Sheffield Utd, Newcastle, Brighton, West Brom

## 1.17.23 — 2026-12-29

### Fixes
- **player**: the live-format fallback also covers a stream that rendered and then died up to 45 s in (a broken HLS plays from its buffer for a while before the failing segments catch up)

## 1.17.22 — 2026-12-29

### Fixes
- **player**: a live stream that fails before it gets going is retried once in the other format whatever the setting (the fallback used to run only in Auto and only if nothing had rendered), the format that plays is remembered and used first next time; tools/mock: MOCK_BROKEN_HLS

## 1.17.21 — 2026-12-29

### Fixes
- **diagnostics**: a failed stream check prints the exception's own message, the stream host's address and what the player's own stack and HTTP/1.1 get, so a photo of the screen says why; the player shows the underlying error; Fire OS 6 devices use HTTP/1.1; fix(sports): club badges come from ESPN's team list (Wikipedia has no crest for clubs and "Wolves" is the animal); Follow team only offered on club channels; tools/mock: MOCK_SPORT_NOLOGO and MOCK_SPORT_ID_OFFSET

## 1.17.20 — 2026-12-29

### Fixes
- **sports**: a followed club's card shows its next real game from the fixture feed (the listings are only the fallback), with the club badge looked up by name when the channel carries no icon; the feed covers two weeks and the cups, is fetched per league in parallel, and is prefetched for the followed clubs' competitions first

## 1.17.19 — 2026-12-29

### Fixes
- **sports**: BACK closes a competition page again (the page's BACK handler is registered when the page opens and re-armed after a player round trip, instead of losing its turn to the main screen's); the club badge on a My teams card no longer blanks on rebind; fixture feed games on a clubs category are linked to the clubs' channels so OK watches or records them; the feed is prefetched on the Sports tab and cached in memory and on disk

## 1.17.18 — 2026-12-29

### Features
- **sports**: fixtures come from ESPN's public scoreboard as well as the listings, so competitions and clubs with no EPG still show what is coming; a followed team's card shows its next game from the feed

## 1.17.17 — 2026-12-29

### Performance
- **sports**: the shelves, tile lines and every listing arrival are worked out off the main thread, and an empty tab is not re-downloaded on every switch; fix(fixtures): the listings are fetched for the competition's channels and the empty message is centred

## 1.17.16 — 2026-12-29

### Features
- **sports**: Fixtures by day for a competition or a followed team, record a future game from the list, kick-off notice; feat(settings): pair a new Fire TV with a six-character code carrying the account and settings encrypted

## 1.17.15 — 2026-12-29

### Features
- **player**: with nothing showing, UP or DOWN first brings up the bar on the current channel; the bar's synopsis scrolls in place like the guide

## 1.17.14 — 2026-12-29

### Features
- update check on every start; no Apps tab until apps are chosen; the guide highlights the channel playing when you come back; My teams cards show the club badge and the next fixture; search field sits below the header; settings rows no longer zoom on focus; BACK closes a Sports competition page again

## 1.17.13 — 2026-12-29

### Fixes
- **updates**: check on start and on resume every half hour instead of once per 6 hours, and retry after a failed check so the prompt appears when there is an update

## 1.17.12 — 2026-12-29

### Interface
- **search**: all results on one page instead of tabs; the keyboard's Next or Search key runs the search and closes the keyboard

## 1.17.11 — 2026-12-29

### Fixes
- **diagnostics**: the built-in portal address is not shown; only a server the user entered is

## 1.17.10 — 2026-12-29

### Fixes
- **settings**: Use as home screen explains it cannot work on Fire OS 7 and newer instead of offering a Home-button choice Amazon overrides

## 1.17.9 — 2026-12-29

### Interface
- **apps**: Choose apps is a Settings row, not a tile at the end of the Apps grid; the tab shows a hint until apps are chosen

## 1.17.8 — 2026-12-29

### Fixes
- **guide**: channel order works as before (familiar channels first), only the wording changed; Settings row Order channels; ui(movies, series): Category opens in the side panel and sits inline with Sort and Filter

## 1.17.7 — 2026-12-28

### Features
- **settings**: no more channel numbers from a third-party guide; Order channels chooses the provider's order or A to Z

## 1.17.6 — 2026-12-28

### Interface
- category chips no longer run under the Newest and Filter chips; the focus zoom on buttons, chips and posters is smaller so nothing is clipped at the edges

## 1.17.5 — 2026-12-28

### Fixes
- **settings**: the bundled changelog now includes the version being built, not only the tagged ones

## 1.17.4 — 2026-12-28

### Features
- **settings**: a Changelog screen lists every version's changes, bundled with the build so it works offline

## 1.17.3 — 2026-12-28

### Fixes
- **player**: subtitles are off by default on films and series; the choice in the Subtitles menu is remembered

## 1.17.2 — 2026-12-28

### Interface
- **guide**: only the description scrolls, inside a two-line window; the header is taller so the Next line fits

### Fixes
- **player**: live pause and rewind switched off (it needed a second stream the provider refuses); a refused stream is retried instead of failing at once

## 1.17.1 — 2026-12-28

### Interface
- remove the 5 % safe-area margin from every screen; fix(updates): long release notes scroll inside the update panel so Install now is always reachable, and the panel's notes are the commit subjects only

## 1.17.0 — 2026-12-28

### Features
- **series, sports**: Up next at the end of an episode, mark watched, My teams with auto-record, and match lines on the Sports tiles
  - Player: an Up next card (10 s countdown, Play now / Cancel) when an episode ends; Next episode in the panel; the following episode is worked out from the series so a box-set keeps rolling
  - Series page: long-press an episode to mark it watched or unwatched
  - Sports: My teams shelf (long-press a club -> Follow team), each card shows the game on now or the next one; a game is recorded automatically when a followed team plays
  - Sports tiles show what is on now (●) or the next match with its start time, updated in place as EPG arrives
  - Player: BACK while paused on the timeshift window returns to live and the next BACK leaves (isPlaying was false while the edge buffered, so it never exited)

## 1.16.3 — 2026-12-28

### Interface
- **safe area**: every screen keeps a 5 % margin from the frame edge (TV overscan); the player's glass bar and side panels carry the margin themselves, the detail backdrop stays full-bleed

## 1.16.2 — 2026-12-28

### Features
- **series**: full-width episode rows; watched episodes keep a full bar and Play resumes or moves on to the next unseen episode; ui(favourites): movies and series posters match their screens; fix(player): bar stays while paused, remote keys work after a touch start, resume point saved before returning; fix(updates): a manual check says why it could not tell; fix(sports): one load at a time, live tiles append without stealing focus; Diagnostics says Flare; QA sweep tooling and notes

## 1.16.1 — 2026-12-28

### Fixes
- **epg**: an empty answer from the panel is never kept — the guide keeps its listings and asks again; fix(search): Live TV / Movies / Series tabs, searches as you type, programmes across the guide window, record from long-press; ui(dock): tighter tabs with Sports added

## 1.16.0 — 2026-12-28

### Features
- **sports**: Sports tab — live categories grouped by sport and competition with artwork, a Live now shelf, and a competition page of channels (iFollow clubs); keyword classifier with 'Other sports' as the catch-all

## 1.15.2 — 2026-12-28

### Fixes
- **player**: pause no longer dies for the rest of a session — the recorder retries failed requests (same user agent as playback, segments resolved after redirects), drops back to the live stream and restarts if it does give up; Quality list tells apart versions that share a name

## 1.15.1 — 2026-12-28

### Fixes
- **player**: Quality marks the version playing; Aspect ratio is a list (Fit, Stretch, Fill screen, Zoom 110 %, Zoom 120 %) that visibly changes the picture and is remembered

## 1.15.0 — 2026-12-28

### Features
- **recordings**: record programmes from the guide — scheduled while they air from the live stream, listed under Favourites with play and delete; red dot on scheduled cells; pause, rewind and go-live land on the right positions
- **player**: pause, rewind and fast-forward live TV with a 30-minute rolling recording of the channel

## 1.14.2 — 2026-12-28

### Fixes
- **brand**: home-screen icon renders as a grey box on Fire OS 7 — shape background instead of a colour, burst kept inside the adaptive safe zone, xhdpi banner

## 1.14.1 — 2026-12-28

### Features
- **guide**: auto-scrolling synopsis, ruler scrolled with the rows, now line follows the clock, no shared UK prefix in the selector
- **player**: the Quality menu lists just FHD/HD/SD, best first, instead of full channel names

### Fixes
- **settings**: UP goes to the previous row across section boundaries and reaches the tab bar only from the very first row

## 1.14.0 — 2026-12-28

### Features
- **guide**: three-day window with day marks at 6am on the axis and a ruler that follows the scroll

## 1.13.1 — 2026-12-28

### Fixes
- **guide**: BACK goes to the top of the channel list first, then to the channel playing in the preview; on the header it returns to the channel straight away
- **release**: tag before writing the changelog so the release's own commits are included

## 1.13.0 — 2026-12-28

### Features
- **epg**: extra XMLTV listing sources (Freeview UK by default) fill the gaps where the provider has no data
- **guide**: hide or lock a whole category group (UK | …, US | …) with one tick; individual categories behind the last row
- **release**: automatic changelog and release notes from commit messages

## 1.12.2 — 2026-12-28

- Movies and Series: posters about 50% larger (four per row instead of seven).

## 1.12.1 — 2026-12-28

- Guide: choosing a category in the selector now drops straight into the grid on the first channel instead of leaving you on the selector.

## 1.12.0 — 2026-12-28

- Guide rebuilt: focus now sits on channel rows instead of programme cells, so scrolling never stops or jumps back to the top while programme data loads. Fast scrolling keeps every press.
- Preview window is a control: OK returns to that channel. BACK in the guide returns to live TV.
- Apps is a grid of Fire TV's rectangular app banners instead of a sideways row of square icons.

## 1.11.1 — 2026-12-28

- Fixes the over-the-air updater introduced in 1.11.0 (the system's install prompt now opens correctly).
