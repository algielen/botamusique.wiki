## Local music storage

Local music must be inside the configured music folder. Existing regular files
are indexed, but symbolic links, Windows junctions/reparse points, hard links,
and absolute-path library entries are rejected.

Uploads receive generated filenames. Their original names become library titles;
play and list commands search those titles rather than storage paths. Duplicate
titles produce a selection list. Select an existing folder label when uploading,
or enter a new single folder name; the app chooses its storage directory.
Empty folders are retained when deleting their music.

Back up both the music and settings databases alongside uploaded files to preserve
their display titles and folder labels. Rescan the library after upgrading to
remove unsupported linked or absolute-path entries.

## Discovering and playing music

Use `!listfolder` to discover safe folders, including empty ones. Registered upload
folders appear under their friendly labels; other folders use relative names.
The root appears as `(root) (.)`. Use `!file .` to add all indexed local music,
including music in subfolders, or `!file Jazz` to add a listed folder and its descendants.

`!listfolder [pattern]` optionally filters public names with a case-sensitive regular
expression. Results are sorted, root first, and limited to 50 matches. Narrow the
pattern if results are omitted. Folder numbers are informational; they do not change
or populate the `!sl` song shortlist.

`!file <title or keyword>` selects music by title. Duplicate or partial title matches
produce a shortlist for `!sl`. `!listfile [pattern]` and `!filematch <pattern>` also
match titles rather than storage paths. Use exact folder names without a trailing `/`.

Uploads require the web interface and `upload_enabled = True`. Select an existing
folder label or enter a new single name, not an absolute or nested filesystem path.
Generated storage filenames and directory names are internal identifiers; preserve
the databases when migrating or restoring a library.
