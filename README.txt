Outlaw TV website
=================

This folder is the whole download website for Outlaw TV. Upload everything in it,
keeping the folders as they are, to any web host that serves plain files.

  index.html        the page
  assets/           screenshots and icons
  downloads/        OutlawTV.apk and the FFmpeg source files

Putting it online (pick one)
----------------------------
GitHub Pages (free):
  1. Create a public repository on github.com, for example "outlaw-tv".
  2. Add file > Upload files, and drag in everything from this folder
     (index.html, .nojekyll, assets, downloads). Commit.
  3. Settings > Pages > Build and deployment: Deploy from a branch.
     Pick the branch the files are on ("main", or "gh-pages" if they're
     there) and the folder "/ (root)". Save.
  4. After a minute the site is at https://YOUR-NAME.github.io/outlaw-tv/

Netlify, Cloudflare Pages or your own web host: upload the folder as a static site.

Check it
--------
Open the site and select Download APK: OutlawTV.apk (about 6 MB) should download.
Once the site is online, step 3 of "Install on your Fire TV" shows the exact link
to type into Downloader, with a Copy button.

Releasing an update
-------------------
1. Build the new APK with the same signing key (see the project README).
2. Replace downloads/OutlawTV.apk with it. Keep the file name, so links don't change.
3. In index.html, update the version, size, release month and the file's SHA-256
   (search for "1.2.0", "MB", "December 2026" and "SHA-256").
4. If FFmpeg was rebuilt, replace the two FFmpeg files in downloads/ too.

Keep the FFmpeg files next to the APK: the LGPL licence asks for FFmpeg's source
code to be offered from the same place as the app.
