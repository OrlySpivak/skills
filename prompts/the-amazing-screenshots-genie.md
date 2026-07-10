Create a scheduled Cowork skill called "Desktop Screenshot & Screen Recording Organizer" that runs daily and does the following:

[CONTEXT — fill in before using: I work at ___ (company/role), and the kinds of screenshots I typically take are things like ___ (e.g. product UI, Slack chats, dashboards, code, emails). Organize my folders around these categories: ___]

1. Scan ~/Desktop (top level only, not subfolders) for image files (.png, .jpg, .jpeg, .gif, .webp, .heic, .tiff, .bmp) and video files (.mov, .mp4, .avi, .mkv, .webm) — especially anything named "Screenshot …" or "Screen Recording …".

2. For each file found, look at it to understand what it shows, then rename it to a short descriptive kebab-case name (e.g. slack-standup-thread.png) and move it into a categorized subfolder.

3. Use this folder structure (adjust based on the context above):
   - Screenshots/[Category-1]/
   - Screenshots/[Category-2]/
   - Screenshots/[Category-3]/
   - Screen Recordings/ (same category subfolders, mirrored)

   If a file doesn't fit an existing category, create a new sensibly-named subfolder in both Screenshots/ and Screen Recordings/.

4. Rules: never touch files already inside Screenshots/ or Screen Recordings/; move (don't copy) files; never delete anything; if two files look like near-duplicates, keep both but flag it.

5. Output a short summary of what was moved (old name → new location), or "No new screenshots or screen recordings found" if nothing changed.

Schedule this to run once a day.
