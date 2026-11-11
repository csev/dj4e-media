dj4e-media/archive
==================

Retired / superseded DJ4E video masters (formerly dj4e-media-old).
Current course media lives in the parent dj4e-media tree (lesson-* folders).

media-util scans of MEDIA_ROOT ignore this archive/ directory completely
(compare scripts, bootstrap-media-yaml, whisper-media inventory).

When a file in dj4e-media is replaced, move the old copy here into the
matching lesson-* folder (create the folder if needed).

Naming
------

Put a four-digit year immediately before the file suffix:

  05-JS-03-Browser-05-Fetch-2023.m4v
  01-01_paw_install_52-2025.m4v

Going forward, that year is the year the file was retired into this
archive. Existing files were labeled with their export / creation year
from container metadata (QuickTime creation_time), with filesystem
dates as fallback.

Some names already carried a content or curriculum year (e.g.
Web-02-HTML-Code-2023-2025.m4v). Keep those; the final -YYYY is still
the archive year.

Layout
------

lesson-*/     Superseded versions of videos that still have a current
              counterpart (or a clear lesson home) in dj4e-media.

YouTube-Pre-2019/
              Early PAW / forms / model walkthroughs (Jan 2019) from the
              old YouTube staging folder. These never had a matching
              file in dj4e-media; kept for history only.

Notes
-----

- Prefer keeping the same basename as the current media file, then
  append -YYYY before the suffix.
- Do not delete from here casually; this is the retirement shelf.
