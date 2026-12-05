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

Use `!listdir` to discover safe folders, including empty ones. In the updated source
checkout (unreleased) `!listdir` has aliases `!ld` and `!lsd`, and `!listfolder` keeps
working as an alias; older releases only have `!listfolder` without the behavior below.
Registered upload folders at the top level appear under their friendly labels; other
folders, and all subfolders, use relative names — a subfolder is always shown as
`parent/subfolder`. The root appears as `(root) (.)`. Use `!file .` to add all indexed
local music, including music in subfolders, or `!file Jazz` to add a listed folder and
its descendants.

`!listdir [pattern]` optionally filters the displayed names with a case-sensitive
literal substring (in the unreleased version, regular expressions require
`allow_user_regex = True` in `configuration.ini`; enabled patterns are capped at
512 characters and matched with a 5-second timeout). Results are sorted, root first,
and limited to 50 matches. Narrow
the pattern if results are omitted. When a folder's only content is a single
subfolder, the chain is collapsed to the deeper `parent/subfolder` name. Folder
numbers populate the `!sl` shortlist: `!sl 2` after `!listdir` adds all indexed music
under the second listed folder.

`!list` (or `!ls`) shows folders and files together in two sections with continuous
numbering, so `!sl` works on both; `!listfile [pattern]` (aliases `!lf`, `!lsf`) lists
only files.

`!file <title or keyword>` selects music by title. Duplicate or partial title matches
produce a shortlist for `!sl`. `!listfile [pattern]` and `!filematch <pattern>` also
match titles rather than storage paths. Use exact folder names without a trailing `/`.

Uploads require the web interface and `upload_enabled = True`. Select an existing
folder label or enter a new single name, not an absolute or nested filesystem path.
Generated storage filenames and directory names are internal identifiers; preserve
the databases when migrating or restoring a library.
