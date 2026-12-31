# Changelog

Every change to Flare, generated from the commit history (`tools/changelog.py`). Versions before the repository existed were imported from their GitHub release notes.

## 1.18.0 — 2026-12-31

### Features
- **settings**: Hue ambient Reaction (calm/normal/fast: sample interval and blend) and Colour (natural/vivid); AirPlay picture settings written to the receiver engine (Picture size auto/1080p/720p, Frame rate cap 60/50/30, HEVC auto/on/off — the phone's encoder bitrate levers); Search runs only when the keyboard's Search key is pressed, off the main thread, and keeps the keyboard open while typing (user: 'closing after I type 4 chars'); 1.17.92
- **diagnostics**: the report carries what the provider answers right now (account facts, categories with the radio split, channels with guide ids and catch-up, per-category counts, catalogue counts, raw sample entries and info calls, each timed; address, login and image hosts stripped); tools/provider_snapshot.py does the same from the Mac; the AirPlay row no longer promises photos; 1.17.90
- **airplay**: the receiver is now the UxPlay engine from jqssun/android-airplay-server (GPL-3), built as the airplay-engine module: its C library (FairPlay, pairing, AAC-ELD/ALAC audio via oboe, mirroring), JNI bridge and Kotlin service/renderer, unchanged apart from the launcher hook and the local-network constant. Flare starts it as its foreground service under the TV's own name and hosts its surface in AirPlayActivity. Flare's hand-written AirPlay server, mirroring and FairPlay JNI removed. Photos from the phone are not shown by this engine. Verified the phone's whole session exchange (pairing, FairPlay, /info with displays, SETUP, volume, RECORD, stream SETUPs) against the emulator; 1.17.86
- **guide**: favourite channels always head the guide's channel order (stable, within any filter) and move up at once when favoured from the player; 1.17.76
- **player**: Flare's own software audio decoder — media3's ffmpeg extension (Java vendored, ffmpeg 6.0 LGPL built with Google's script for armv7/arm64/x86_64) sits behind the stick's decoders and takes the formats the firmware lacks (MP2, DTS, TrueHD, older Dolby); every player uses it; verified: an MP2 TS decodes via ffmpeg while AAC still uses the platform decoder; 1.17.72
- **player**: the Audio menu shows what a channel's sound actually is (language · codec · layout · rate) and lists every track with that, so a silent TV can be diagnosed; a decoder the TV lacks is said on screen; FlareAudio logs the track and the decoder; 1.17.71
- **airplay**: screen mirroring (private build, user's decision on FairPlay): FairPlay key unwrap after UxPlay's playfair and an AAC-ELD decoder (fdk-aac) as native code under app/src/main/cpp (NDK 27); RTSP SETUP/RECORD/FLUSH/TEARDOWN on the AirPlay port; the H.264 stream decrypted (continuous AES-CTR) and decoded in hardware to a surface; AAC-ELD audio over UDP decrypted per packet and played; 1.17.70
- **airplay**: Flare as an AirPlay receiver — videos sent from an iPhone play full screen with the phone as the remote (play/pause/scrub, playback-info, 'stopped' over /reverse on BACK), photos full screen; Bonjour _airplay/_raop, raw-socket HTTP server on 7000, setting + README; mirroring not taken (FairPlay); 1.17.68
- **hue**: assign the lights by hand: after the room is picked, each light is listed and OK moves it round whole picture, left, right, above, off (several at once, no renaming), with the entertainment positions as a suggestion; lights set to off take no part; 1.17.66
- **hue**: Philips Hue ambient light — bridge found and linked in Settings, room or zone chosen, lights mapped to screen zones from a Hue entertainment area (else the whole picture), the picture sampled ~6 Hz while a film or live TV plays and each light set to its zone's colour and the picture's brightness with a dim-glow floor, lights restored when playback ends; pairing travels with the household; tools/mock_hue.py for tests. Settings: Motion and Sound split (user: 'I want the motion but not the sound'); 1.17.63
- **sync**: the household lists its TVs by Fire TV name and model (merged on every pull, newest first, this one marked); Sync now and Join say what happened and the row says why when a sync fails (never silent); a sync in flight is awaited rather than shrugged off; Diagnostics shows the household line; 1.17.61
- **vod**: Play from the start against the whole library on the device: a title_norm column (the name without its year, added in place, backfilled once off the main thread) so listings match with or without the year on either side; copies of one film across categories count as one film; a bare trailing year in a listing is read as a year; Home keeps focus across its minute rebuild; 1.17.58
- **home**: cinematic Home redesigned: the live picture in the hero (last channel watched, muted, what is on, how far in, what follows), On now shelf with logos, progress lines and what is next, continue watching with artwork and progress, starting soon with minutes; never a flat block without artwork; 1.17.53
- **sync**: household sync service live on hnc02 (Mongo), baked in for every build; 1.17.48
- **sync**: Sync across my TVs — household code, sealed blob (PBKDF2 + AES-GCM) to Flare's sync service, push on change, pull at the loading phase, merge by time (prefs per key, resume per show, lists whole); service address from the syncUrl build property, hidden until set; 1.17.47
- **settings**: Previous versions picker — the last twenty betas from the release; newer installs in place, older saves settings as a pairing code, downloads the APK to Downloads and uninstalls; publish.py keeps the history; 1.17.45
- **data**: the library on the device — films, series and listings in SQLite (indexed, full-text search), synced in batches every six hours behind a loading phase before the guide (progress, 25 s budget, OK skips, pauses while playing); Search, Play-from-the-start and the home read the index; 1.17.44
- **guide**: Play from the start — a broadcast that is a film in the library is offered whole: asked once on tuning in part-way, first in the programme and channel menus; VodMatcher (title+year, or exact title with runtime for remakes); mock EPG gets a film title; 1.17.40
- **detail**: trailers play inside Flare (YouTube IFrame player in a WebView served from the app's own https origin); OK pauses, BACK stops; a box that cannot play it hands over to the YouTube app by package, never a chooser; 1.17.39
- **home**: cinematic Home tab, opt-in (Settings -> Experience): hero with colour wash, continue watching, your team, starting soon, recommended, live on favourites; optional TMDB backdrops and ratings; clearAccount logs its caller; 1.17.38
- **ui**: Sound and motion, opt-in (Settings -> Experience): soft navigation ticks, select/back chimes, panels glide in, screens fade, focus springs; five generated sounds; 1.17.37
- **sports**: a followed team's kick-off is announced 15 minutes before it starts as well as at kick-off (checked every three minutes); 1.17.36
- **player,guide**: the Guide's preview plays the same recorded window as full screen (one recorder shared through Timeshift), so going back to the guide and returning keeps the stream and its buffer; the player resumes where it left off; 1.17.33
- **diagnostics**: Share locks the full report under a six-letter code read with tools/report.py; crashes are written when they happen and sent on the next start; the report gains settings, storage, recent recorder/player errors and sent crash codes; tools/report.py + venv; 1.17.32
- **player**: a scheduled recording stops live TV (one connection): the player shows which programme is being recorded and until when, OK offers to cancel the recording and watch; the channel being watched keeps playing through its own recorder; no Guide preview while a recording runs; 1.17.31
- **player**: live pause and rewind on one connection — the channel's recorder is the only stream and the viewer watches its rolling 30-minute window a segment behind live; pause keeps the place up to two hours, a byte cap protects the stick, scheduled recordings of the same channel go through the same recorder, TS channels and separate-audio channels play live; Settings toggle; 1.17.29
- **settings**: an Exit Flare row at the bottom of Settings closes the app, asking first when a recording is being made; 1.17.28
- **settings**: the update prompt is marked beta when it comes from the beta channel; 1.17.27

### Interface
- **diagnostics**: the provider section is headed PROVIDER CONTENT (the probe section already says PROVIDER); the AirPlay row no longer promises photos
- **update**: the update download shows a panel with a progress bar, bytes, total and speed, and a Cancel row (BACK cancels too); the manifest size is the total until the server says; 1.17.87

### Fixes
- **player**: the plan's stream limit — the sign-in's max_connections is read; on a one-stream plan no timeshift recorder or guide-preview recorder is opened (one stream per TV), the guide preview and the home picture never start under the player and the preview stands down after 3 idle minutes; 509 surfaces at once (no silent six-retry back-off) with a status line that counts down three retries and then an error naming the limit; a status line says 'Connecting to your provider…' while tuning and 'retrying (n)' on quiet load retries; the mock answers 509 for MOCK_REFUSE and takes MOCK_MAX_CONNECTIONS; 1.17.91
- **update**: the download logs every tenth of the progress for the TV's logcat; 1.17.89
- **airplay**: the session SETUP always carries a streams array, RECORD answers as UxPlay does, Server AirTunes; /info and /feedback logged so the phone's steps after RECORD are visible; 1.17.85
- **airplay**: the session SETUP answers as UxPlay does (timingPort + eventPort, no combined info): the Apple TV does not honour combinedGetInfoWithControlSetup and the combined info stalled the phone after RECORD; the phone's User-Agent logged; 1.17.84
- **airplay**: the session SETUP answers with the timing port and answers the phone's timing probes, as the Apple TV and UxPlay do; 1.17.83
- **airplay**: the phone waits after RECORD for the receiver's NTP timing probes, which went nowhere — the peer was an IPv6 link-local address stripped of its scope; probes now go to the peer as connected; 1.17.82
- **airplay**: the Bonjour features value must be a plain 32-bit word — the two-word form also hid the TV from the phone; the 64-bit value lives in /info; 1.17.81
- **airplay**: the Bonjour features value is two 32-bit words — a 36-bit hex string made the TV disappear from the phone's AirPlay list; 1.17.80
- **airplay**: mirroring as a 2026 iPhone runs it (control-first): /info is a binary plist with the display and AAC-ELD; SETUP #1 (session) answers with info, #2 audio and #3 video answer with their ports; video key from the descriptor's shk with SHA-512 and the little-endian packet header; volume in dB; RECORD echoes Session; /feedback answers {streams: []}; timing probes to the phone; verified the whole control exchange against the emulator; 1.17.79
- **airplay**: with legacy pairing off a 2026 iPhone sends a 'combined' SETUP with no streams and tears down right after RECORD (seen on the TV); pairing is implemented now, so bit 27 goes back on as on the Apple TV and UxPlay, and a streamless SETUP is answered with the streams this TV offers; 1.17.78
- **airplay**: 'starting airplay crashed the app' — closing the audio socket under a blocked receive threw out of the session loop (uncaught on IO); loops end cleanly, and the visibility check no longer ends a session whose AirPlay screen was already up; 1.17.77
- **airplay**: the phone asks GET_PARAMETER volume between the two SETUPs and waits for the value — answer it (and take its volume changes); RTSP bodies logged; 1.17.75
- **airplay**: a current iPhone sends two SETUPs — keys first, streams second; the first was refused for lacking streams (seen on the user's TV); answer both, keep the session between them; log fp-setup sizes; 1.17.74
- **airplay**: 'Unable to connect' from iPhones: the advertised features had bit 27 (legacy pairing) set, so the phone ran /pair-setup first and got a 404 (confirmed against the TV over the LAN); bit cleared so the phone goes straight to /play, and the legacy pairing itself implemented (X25519 + Ed25519 via BouncyCastle, AES-CTR signatures) for phones that do it anyway; verified with an independent client; 1.17.69
- **sync**: settings never reached the other TVs (a value untouched since the listener existed was exported with no time and so never counted as newer): a setting carries when it changed, else the household's start on the founding TV; watched marks and all other prefs follow; Hue pairing, room and light assignment stay per TV; 'Use this TV's settings on every TV' sends everything from one TV. fix(hue): a room's lights are owned by devices (light -> device -> room) on real bridges — resolve them or 'no lights in this room'; mock models devices; 1.17.67
- **sync**: 'PBKDF2WithHmacSHA256 SecretKeyFactory not available' on older Fire TV sticks (Fire OS 5/6): PBKDF2-HMAC-SHA256 in plain code for the household and pairing keys, byte-for-byte the factory's result (checked against it) so every TV opens the same blob; 1.17.65
- **hue**: pairing worked on no current bridge: the link body is devicetype (singular) — firmware 6.7 refuses the plural with 'devicetypes not available' whatever the button; the bridge is asked once a second for 30 s after OK, over HTTPS first (6.x redirects HTTP and loses the POST body) with the scheme remembered; the connect panel is a short title with the instruction in readable text and says why a link failed; 1.17.64
- **tabs**: walking the tab bar no longer drops into the Guide: a focus event on a tab right after a select, or LEFT/RIGHT along the bar, keeps the tab focused instead of being treated as fallback and restoring the content; 1.17.62
- **catch-up**: panels serve catch-up two ways and Flare only tried one: the archive API (manager.php, tv_archive_api) and the plain timeshift stream (/live/user/pass/id.ext?start&end, tv_archive) are each tried as HLS then TS, the way that works is remembered per provider; Diagnostics shows flagged channels, how far back listings go and the endpoint; mock MOCK_CATCHUP=api|direct|none; 1.17.60
- **guide**: catch-up you can reach: the guide scrolls back through the past as far as the line-up keeps catch-up (capped at two days, never beyond the listings); a channel whose catch-up will not play is said so and loses its icon after a second failure; Play from the start offers films only (65-minute slots or longer, runtime in step); 1.17.59
- **sports**: ConcurrentModificationException in FixturesFeed.clubLogo (crash report HRLDWW, 1.17.55 on AFTSO001): the badge map was a plain HashMap read on the main thread while a load landed on IO; the feed's maps are concurrent now; 1.17.57
- **player**: live tune-in shows the channel's details, not the recorder's: the timeshift bar (behind live, recorded, paused) appears only once the viewer seeks or pauses; the resume position is kept only when genuinely 30 s or more behind live and 'paused' means the viewer chose it, so tune-ins no longer open paused behind live; back to live shows the channel bar again; 1.17.56
- **home**: leaving the app from the Home tab crashed (onDestroyView did not call super); Continue watching now leads the shelves and holds films and episodes alike, episode cards naming the series and episode; resume under a minute shows seconds; 1.17.55
- **guide**: listings never blank while the database has them: cachedEpg serves the database's rows when the half-hour memory has expired (the guide sat on 'no information' once it had, while the zap overlay, which reads loadEpg's result, still showed everything); rows served from the database refresh in the background, at most once a minute per channel; 1.17.54
- **loading**: the household sync (pull then push) also completes before the guide, with its own status line; 1.17.52
- **loading**: the loading phase runs to the end before the guide — no budget, no OK skip; only a provider silent for two minutes lets the guide open on what the box has; 1.17.51
- **perf**: catalogues stream element by element instead of a JSON tree in memory (a 35,000-film list took the Fire stick down: black screen, lag, crashes); batches of 200 with gentle yields once the guide is open; WAL; never holds the guide once films exist; lighter list rows; db schema v2; mock film catalogue scale for stress tests; 1.17.50
- **sync**: the portal sign-in never leaves the TV (pass, user_info, server, user) nor the household's own key or crash reports; merge ignores them too; 1.17.49
- **settings**: the version picker lists beta and stable builds, each labelled, from every release; stable sorts ahead of the same version's beta; 1.17.46
- **publish**: KEEP_BETAS constant
- **perf**: 'Play from the start' and the cinematic home no longer download or parse film catalogues in the background — only films already loaded are searched, so Guide clicks answer at once and playback no longer stutters; 1.17.43
- **settings**: trailers play inside Flare by default again (user: 'I don't want to open in the YouTube app'); 1.17.42
- **settings**: one Subtitles switch (off by default) for live, movies, series and YouTube trailers; trailers open in the YouTube app by default, in-app player opt-in with a hardware layer; 1.17.41
- **recordings**: following a team no longer records its games by itself — only the kick-off toast stays (user: 'it auto records my team? I didn't want it to do that'); 1.17.35
- **recordings**: a followed team that is no longer in the line-up is forgotten and never auto-recorded (orphan ids kept scheduling recordings that blocked live TV); Timeshift logs its hand-overs
- **player**: BACK leaves for the guide as it is, paused or rewound, instead of returning to live first; the window is kept and the place resumed; 'Jump to live' moves to the player's menu; 1.17.34
- **player,guide**: the preview lets go of the window a moment later so the opening player takes the same one over; a hold taken again before a delayed release lands is kept; the bar counts 'behind live' from the live point
- **player**: OK reaches the error panel's button (the live OK handler swallowed it, so Retry and 'Cancel recording and watch' never worked by remote); the Guide's long-press item says Record, not the programme name
- **player**: truly one connection — the player lets go of the old window before it is wiped (a vanished-file error used to start the live stream beside the new recorder) and stale errors are ignored while a recorder starts; the recorder downloads AES-128 keys into the window so the player never asks the provider for anything; 1.17.30
- **player**: the live point is the end of the window as the player sees it (bufferedPosition collapses to the paused position after a seek)
- **publish**: a beta run no longer rewrites the stable local manifest

### Docs
- **readme**: drop the stale 'timeshift off' note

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
