Please be noted that the names of commands and the symbol before commands (`!` by default) are all customizable in the `configuration.ini` file. 

## Examples

### See Current Playlist
Use `!queue`(`!q`):
```
To music: !q
(Private) botamusique: Items on the playlist:
1 (File) Vitamin String Quartet - Boulevard of Broken Dreams
2 (File) Vitamin String Quartet - Windows
3 (File) Vitamin String Quartet - My All
```

### Discover folders and add local music

In 8.10.0 and later, folder listing is `!listdir` (aliases `!ld`, `!lsd`);
`!listfolder` keeps working as an alias. Earlier releases only have `!listfolder`
without the behavior described below.

Use `!listdir` to see available folders, or `!listdir Jazz` to filter their
public names. Root is shown as `(root) (.)`.

By default, the optional `[pattern]` of `!list`, `!listdir`,
`!listfile`, and `!filematch` is matched as a literal, case-sensitive substring,
not as a regular expression. Set `allow_user_regex = True` in the `[bot]` section
of `configuration.ini` to restore regex patterns (for example `!listdir ^Jazz`).
When enabled, patterns are limited to 512 characters and matched with a 5-second
timeout so a pathological pattern cannot freeze the bot.
Subfolders are always shown as `parent/subfolder`. When a folder's only content is
a single subfolder, the chain is collapsed, so a `Marty Robbins` folder containing
only `Gunfighter Ballads And Trail Songs  Vols. 1 & 2` is listed as
`Marty Robbins/Gunfighter Ballads And Trail Songs  Vols. 1 & 2`. Up to 50 matches
are shown; narrow the pattern when entries are omitted.

```text
!listdir
!file Jazz
!file .
```

`!file Jazz` adds the indexed music in that folder and its subfolders. Use the exact
listed label or relative folder name without a trailing slash. `!file .` adds all
indexed local music. Folder numbers also work with `!sl`: after `!listdir`, `!sl 2`
adds all indexed music under the second listed folder.

For individual songs, `!file Yellow` matches a title, first exactly and then by
keyword. Multiple matches produce a song shortlist; use `!sl 4` to select its fourth
entry. `!listfile [pattern]` (aliases `!lf`, `!lsf`) lists files, optionally matching
a case-sensitive regex against their titles. `!filematch <pattern>` adds all matching
titles. `!list` (or `!ls`) shows folders and files together in two sections with
continuous numbering, so `!sl` works on both.

Use the full command names when abbreviating: `!li` is ambiguous between `!list`,
`!listdir`, and `!listfile`. See [Local music storage](Local-music-storage) for
upload, backup, and upgrade details.

### Add Music from URLs
```
To music: !url https://www.youtube.com/watch?v=nvrGOkaXI_I
(Private) botamusique_test: Added https://www.youtube.com/watch?v=nvrGOkaXI_I.

To music: !q
(Private) botamusique: Items on the playlist:
1 ...
2 (File) Vitamin String Quartet - Shallow
```
URLs are processed with yt-dlp, including YouTube and SoundCloud. Site support depends on the installed yt-dlp version. URL bans are canonicalized and apply to cached items, radio streams, playlist entries, thumbnails, and secondary stream URLs. Numeric IP variants are normalized, and explicit bans compare resolved hostname aliases when scheme, port, path, and query match; alias resolution is best-effort and does not enable private-network filtering. Private-network destination blocking is opt-in (`url_block_private_networks = True`) to preserve self-hosted streams; use `url_allowed_networks` for trusted CIDRs. yt-dlp and ffmpeg still require a filtering proxy for a hard egress boundary.

Some content is DRM-protected (e.g. certain SoundCloud tracks or YouTube rentals). The bot cannot download those; it replies that the item is DRM-protected and removes it from the library.

#### Live streams (YouTube, Twitch, ...)

Live broadcasts are detected **automatically** when the URL is added — no separate command is needed. Instead of downloading the media first (a live broadcast never finishes downloading), the bot resolves the direct stream URL with yt-dlp and lets ffmpeg play the stream live, the same way radio stations work.

```
To music: !url https://www.twitch.tv/somechannel
(Private) botamusique: Added [LIVE] Some Channel (live) ...
```

Behavior and limitations of live items:

- Live items are marked with a `[LIVE]` badge in chat and shown as type `Live` in the web interface. A live stream has no duration, so the web progress bar cannot track a position in it (same limitation as radio streams).
- The `max_track_duration` limit does not apply to live streams (they have no duration).
- Seeking is not possible on a live stream; `!play {index} {position}` and the web playhead are ignored for live items.
- Pausing a live stream and resuming rejoins at the live edge (a live broadcast cannot be paused).
- Stream URLs expire (e.g. YouTube's after ~6 hours). If ffmpeg dies mid-broadcast, the bot automatically re-resolves the stream URL and reconnects (up to 5 consecutive quick failures before giving up).
- When the broadcast ends, the item is removed from the playlist with a "not live anymore" message. If you add the same URL again after the broadcast ended, it is treated as a regular video (the recording) and downloaded normally.
- Upcoming streams (premieres that have not started yet) are rejected with a "has not started yet" message.

#### Streaming regular videos instead of downloading (opt-in)

By default, URL items are fully downloaded before playback starts (the historical, stable behavior). Three `[bot]` configuration options control the newer streaming behavior:

- `stream_urls = True` — play URLs as a direct stream (resolved with yt-dlp, played by ffmpeg) instead of downloading first. Playback starts within a few seconds (metadata resolution + stream connect) instead of waiting for the whole download. Seeking works (input seeking), and if the stream connection dies mid-playback, the bot re-resolves the URL and resumes from the current position. Default `False`.
- **Pipe-mode fallback** — direct streaming hands raw media URLs to ffmpeg, which bypasses yt-dlp's handling of source-specific behavior (e.g. YouTube PO tokens). When no direct URL is fetchable, or direct streaming fails repeatedly mid-playback, the bot automatically falls back to **yt-dlp pipe mode**: yt-dlp fetches the media itself (solving tokens/challenges) and pipes it into ffmpeg. A mid-playback resume in pipe mode decodes from the start and discards up to the current position (late resumes use the background cache file instead). If YouTube changes break direct streaming, updating yt-dlp is the fix — the bot deliberately does not track YouTube's behavior itself.
- **Original language preferred** — when a video has multiple audio tracks (e.g. YouTube auto-dub, which exposes every dubbed language as a separate track), the bot prefers the video's original-language track over dubbed ones, for streaming, pipe mode and downloads alike.
- `stream_urls_cache = True` — with `stream_urls`, also download the media to `tmp_folder` in the background while streaming, so replays use the local cache (this matches the classic download-then-cache behavior). The cache size is governed by the existing `tmp_folder_max_size` option. Default `True`. **Live broadcasts (YouTube live, Twitch, ...) are never cached**, even when this option is enabled — caching a live edge would be meaningless.
- `audio_bitrate` — target audio bitrate in bits/s used to pick the audio quality: the bot selects the lowest available quality at or above this bitrate, for streaming **and** for normal downloads. `0` (default) auto-detects the audio bitrate of the connected Mumble server (its Opus encoder bitrate); set a value to override. When no bitrate is known, the legacy `bestaudio/best` selection is kept. This typically reduces download size a lot (e.g. ~5 MB instead of ~31 MB for a 10-minute video) with no audible loss over Mumble.

Sometimes, Youtube would update its player. In this case, downloads will fail and you need to update yt-dlp, or ask an administrator to run `!update`. This updates and reloads yt-dlp; updating the bot itself requires reinstalling the release, updating the source checkout, or replacing the container.

### Add Youtube Playlist
Use `!playlist {playlist_url}`.

### Add Radio
Use `!radio {radio}`.

Radio description and ICY metadata probes are optional and bounded: JSON responses
are capped at 64 KiB per endpoint, the ICY interval at 1 MiB, and metadata at
64 KiB. Malformed headers, JSON, truncation, and non-UTF-8 titles are ignored
instead of terminating playback or playlist validation.

### Manage Music by Tagging
Tagging feature allows you to attach a tag to some files and add them to the playlist all at once. This can be done intuitively with the help of the [web interface](https://github.com/algielen/botamusique/wiki/Web-interface-walk-through).

Adding tags to a song on the playlist:
```
To music: !q
(Private) botamusique: Items on the playlist:
1 (File) Vitamin String Quartet - Boulevard of Broken Dreams
2 (File) Vitamin String Quartet - Windows
3 (File) Vitamin String Quartet - My All

To music: !addtag 2 NewTag
(Private) botamusique: Added tags NewTag to Vitamin String Quartet - Windows.

To music: !addtag * NewTag
(Private) botamusique: Added tags NewTag to songs on the playlist.
```

Now you can try `!q` to see that _NewTag_ has been appended to songs.

Play all songs with tag _NewTag_:
```
To music: !tag NewTag
(Channel) botamusique_test: Multiple items added:
Vitamin String Quartet - Boulevard of Broken Dreams (NewTag)
Vitamin String Quartet - Windows (NewTag)
Vitamin String Quartet - My All (NewTag)
```

### I don't want songs to be removed from the playlist after playing!
You can switch the playback mode to `repeat` or `random` by
> <b>!<u>m</u>ode </b> [{mode}] - get or set the playback mode, {mode} should be one of <i>one-shot</i> (remove
item once played), <i>repeat</i> (looping through the playlist), <i>random</i> (randomize the playlist),
<i>autoplay</i> (randomly grab something from the music library).

## Commands

Defaults shown below can be customized in `[commands]`. Partial names work only when unambiguous.

<b>Control</b>
<ul>
<li> <b>!<u>w</u>eb</b> - get the URL of the web interface, if enabled. </li>
<li> <b>!play </b> (or <b>!p</b>) [{num}] [{start_from}] - resume from pausing / start to play (the num-th song is num if given) </li>
<li> <b>!<u>pa</u>use </b> - pause </li>
<li> <b>!<u>st</u>op </b> - stop playing </li>
<li> <b>!<u>sk</u>ip </b> (or <b>!next</b>) - jump to the next song </li>
<li> <b>!<u>la</u>st </b> - jump to the last song </li>
<li> <b>!<u>v</u>olume </b> {volume} - get or change the volume (from 0 to 100) </li>
<li> <b>!<u>m</u>ode </b> [{mode}] - get or set the playback mode, {mode} should be one of <i>one-shot</i> (remove
item once played), <i>repeat</i> (looping through the playlist), <i>random</i> (randomize the playlist),
<i>autoplay</i> (randomly grab something from the music library).</li>
<li> <b>!duck </b> on/off - enable or disable ducking function </li>
<li> <b>!duckv </b> {volume} - set the volume of the bot when ducking is activated </li>
<li> <b>!<u>duckt</u>hres </b> - set the threshold of volume to activate ducking (3000 by default) </li>
<li> <b>!<u>o</u>ust </b> - stop playing and go to default channel </li>
</ul>
<b>Playlist</b>
<ul>
<li> <b>!<u>n</u>ow </b> (or <b>!np</b>) - display the current song </li>
<li> <b>!<u>q</u>ueue </b> - display items in the playlist </li>
<li> <b>!<u>t</u>ag </b> {tags} - add all items with tags {tags}, tags separated by ",". </li>
<li> <b>!file </b>(or <b>!f</b>) {title/folder/keyword} - add music by title, title keyword, or an enumerated folder label. </li>
<li> <b>!<u>filem</u>atch </b>(or <b>!fm</b>) {pattern} - add all files that match regex {pattern} </li>
<li> <b>!<u>ur</u>l </b> {url} - add Youtube or SoundCloud music </li>
<li> <b>!<u>playl</u>ist </b> {url} [{offset}] - add all items in a Youtube or SoundCloud playlist, and start with the {offset}-th item </li>
<li> <b>!<u>rad</u>io </b> {url} - append a radio {url} to the playlist </li>
<li> <b>!<u>rbq</u>uery </b> {keyword} - query https://www.radio-browser.info for a radio station </li>
<li> <b>!<u>rbp</u>lay </b> {id} - play a radio station with {id} (eg. !rbplay 96746) </li>
<li> <b>!<u>ys</u>earch </b> {keywords} - query youtube. Use <i>!ysearch -n</i> to turn the page. </li>
<li> <b>!<u>yp</u>lay </b> {keywords} - add the first search result of {keywords} into the playlist.</li>
<li> <b>!<u>sh</u>ortlist </b> (or <b>!sl</b>) {indexes/*} - add {indexes}-th item (or all items if * is given) on the shortlist. </li>
<li> <b>!rm </b> {num} - remove the num-th song on the playlist </li>
<li> <b>!<u>rep</u>eat </b> [{num}] - repeat current song {num} (1 by default) times, up to 100 and within `max_track_playlist`.</li>
<li> <b>!<u>ran</u>dom </b> - randomize the playlist.</li>
</ul>
<b>Music Library</b>
<ul>
<li> <b>!<u>se</u>arch </b> {keywords} - find item with {keywords} in the music library, keywords separated by space.</li>
<li> <b>!<u>list</u></b> (or <b>!ls</b>) [{pattern}] - display available folders and files, optionally filtered by regex. </li>
<li> <b>!<u>listdir</u></b> (or <b>!ld</b>, <b>!lsd</b>) [{pattern}] - display available folders (single-subfolder chains collapsed), optionally filtered by regex. </li>
<li> <b>!<u>li</u>stfile </b> (or <b>!lf</b>, <b>!lsf</b>) [{pattern}] - display list of available files (whose titles match the regex pattern if {pattern} is given) </li>
<li> <b>!<u>addt</u>ag </b> [{index}] {tags} - add {tags} to {index}-th(current song if {index} is omitted) item on the playlist, tags separated by ",". </li>
<li> <b>!<u>addt</u>ag </b> * {tags} - add {tags} to all items on the playlist. </li>
<li> <b>!<u>un</u>tag </b> [{index/*}] {tags}/* - remove {tags}/all tags from {index}-th(current song if {index} is omitted) item on the playlist. </li>
<li> <b>!<u>fin</u>dtagged </b> (or <b>!ft</b>) {tags} - find item with {tags} in the music library. </li>
<li> <b>!<u>del</u>ete </b> {index} - delete {index}-th item on the shortlist from the music library (administrators only). </li>
</ul>
<b>Other</b>
<ul>
<li> <b>!<u>j</u>oinme {token} </b> - join your own channel with {token}.</li>
<li> <b>!me</b> (or <b>!id</b>) - show your own stable Mumble identity privately (new in 8.14.0).</li>
<li> <b>!<u>password</u> {password} </b> - change your web password (registered Mumble users only); this also revokes existing tokens.</li>
</ul>

The identity command accepts no target user and requires the full `me` or `id` alias. Its private response includes the stable `id:`/`cert:` key, display name, registration status and user ID, certificate hash, account type, and effective admin status. Use the stable key in `[bot] admin`; the temporary Mumble session ID is not included.

### Administrative commands
<ul>
<li><b>!maxvolume</b> {volume} - set the maximum volume.</li>
<li><b>!urlwhitelist</b> {url} - whitelist a URL.</li>
<li><b>!urlwhitelistlist</b> - list whitelisted URLs.</li>
<li><b>!urlunwhitelist</b> {url} - remove a URL from the whitelist.</li>
<li><b>!<u>k</u>ill </b> - kill the bot</li>
<li><b>!update </b> - update the bot</li>
<li><b>!userban </b> {user}  - ban a user by stable identity or an unambiguous connected display name; names without a stable identity are rejected</li>
<li><b>!userunban </b> {user}  - unban a user by the same identity rules</li>
<li><b>!urlbanlist </b>  - list banned url</li>
<li><b>!urlban </b> [{url}]  - ban {url} (or current item's url by default) and remove this url from the library.</li>
<li><b>!urlunban </b> {url}  - unban {url}</li>
<li><b>!rescan </b>  - rebuild local music file cache immediately (administrators only). Automatic lookup-miss refreshes and web rescan requests are coalesced to one full rescan per 30 seconds.</li>
<li><b>!dropdatabase</b> - clear the entire database, you will lose all settings and music library.</li>
</ul>


Password-mode web account administration: `!webuseradd <name>`, `!webuserdel <name>`, and `!webuserlist`. Users set their password privately with `!password <password>`.

Additional commands: `!clear` empties the playlist and `!version` reports the running version.
