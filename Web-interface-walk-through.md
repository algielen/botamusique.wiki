The screenshots below show an older layout; the described controls remain a guide to the interface. See [Authentication](Web-interface-auth-methods) for current access settings.

The web interface comprises two sections: **Playlist** and **Music Library**.

## Playlist section

A screenshot of the Playlist section is shown here:
![Playlist section](https://user-images.githubusercontent.com/2306637/77823470-59fac200-7136-11ea-8feb-77968c2aadcf.png)

As seen from the screenshot, the main body is the playlist the bot is playing, with the song being played marked by a grey background.

- Three controls button in the box "1" can be used to *resume, pause and stop* playing. 

- Buttons in box (2) are playback mode options, from left to right are *one-shot mode, random mode, repeat mode, and auto-play mode*. Their differences are noted in [Playback mode explained](https://github.com/algielen/botamusique/wiki/Playback-mode-explained)

- Buttons in box (3) are volume control buttons. Each of them will increase or decrease the volume by 5.

- Buttons in box (4) can be used to let the bot jump to a song or remove a song from the playlist.

- Clicking button (5) will activate a tag editing window, where you can edit tags for this song.

- Button (6) will empty the playlist, as its name indicates.

## Music Library

The music library consists of two parts. The first part is a browser:
![Music Library Browser](https://user-images.githubusercontent.com/2306637/77824043-89abc900-713a-11ea-9224-47ff1580f8cb.png)
Files listed in the body of the browser are all files that match the criteria set by the filters in the *Filter* section. All of these filters are connected by AND logic.

- **Type Filter (1)** decides the type of items that pass through the filter. You can select multiple types.

- **Directory Filter (2)** only applies to "File" type items. All files under the directory selected will pass through the filter, includes files in all sub-directories under that directory. Please be noted that the root directory that stores all your music files needs to be set in the configuration file.
```
[bot]
music_folder = music_folder/
```

- **Keyword Filter (3)** specifies the keywords items need to have. Both the title or the artist can be used as keywords.

- **Tag Filter (4)** specifies the tags items need to match. Selected tags will be highlighted.

Actions you can do to an item are shown near (5). They are, from left to right,

- **Add this item to the playlist, right below the item being played now**, which means this item becomes the next song to be played.

- **Add this item to the bottom of the playlist**.

- **Download this item**.

- **Remove this item from the library** (administrators only). For local files this deletes the stored file, subject to safe-path checks. Empty folders are retained.

If you move your cursor to the thumbnail (6) of an item, it will become a play button. This button is served as a "preview" function. Once you click, it will add this item below the item being played now on the playlist, and start playing this item immediately.

If more than 10 files match your criteria, the browser will display them in a 10-item-per-page manner. You can switch between pages through pagination in (7).

Button group (8) lists actions that apply to all items that match your criteria, include items on all pages, not just the current page. The "Download All" button will pack all files into a zip file, while "Delete All" (administrators only) will delete all matched items.

The rest of the Music Library is forms used to add items into the music library.
![Forms](https://user-images.githubusercontent.com/2306637/77824296-9fba8900-713c-11ea-8da7-10e735a0313a.png)

- The *Upload File* form allows one to upload files to your music folder. You can select multiple files in the file selection dialog. The `Upload To` input box specifies where to store these files. Select an existing folder label, or enter a new single folder name. The bot chooses a generated storage directory for new labels and generated filenames for uploads; original filenames become display titles. Arbitrary filesystem paths are not accepted. See [Local music storage](Local-music-storage) for backups and migration.

- The *Add URL* and *Add Radio* forms are used to add youtube, SoundCloud links (or other types of links, as long as yt-dlp supports) and radio links. It will be added to the library and the bottom of the playlist. However, you need to refresh the webpage to see them in the library. Radio metadata probes are size-bounded and malformed metadata is ignored. Web rescan requests share a 30-second coalescing window with automatic lookup-miss refreshes; the explicit administrator `!rescan` command remains immediate.

## Change the theme

Currently, the web interface supports two themes: Light and Dark. You can switch between then by clicking the lightbulb button on the bottom right corner.

![Change-the-theme Button](https://user-images.githubusercontent.com/2306637/77824651-39833580-713f-11ea-8508-c33a50427fab.png)
