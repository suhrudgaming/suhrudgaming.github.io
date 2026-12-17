# Suhrud Gaming — developer website

Static site served by GitHub Pages: the developer home page, the AksharPat
game page, its privacy policy, and `app-ads.txt` for AdMob.

```
index.html              developer home
style.css               shared styles (no external fonts or scripts)
app-ads.txt             AdMob seller file — must be at the site ROOT
aksharpat/index.html    game page + support contact
aksharpat/privacy.html  privacy policy (Play Console + AdMob consent message)
aksharpat/icon.png      game icon
.nojekyll               serve files as is, no Jekyll build
```

**Source of truth:** these pages are edited in the game repo,
`ap-flutter/docs/site/`, and copied here. Change them there first, so the
policy stays next to the code it describes.

**Repo name matters.** AdMob reads `app-ads.txt` only from the root of the
website listed on Google Play. This repo lives in the `suhrudgaming` GitHub
organization and must be named `suhrudgaming.github.io`, so the site is served
at `https://suhrudgaming.github.io/`. Under any other name it is served from a
sub-path and AdMob cannot find the file.
