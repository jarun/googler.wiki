![YouTube from googler](https://i.imgur.com/vulQVW8.png)

All you need to look up and stream videos on your desktop with `googler` is a media player capable of streaming videos e.g. `mpv`.

### Steps

Create an alias:

    // for Google Videos (any source)
    alias v='googler -V --url-handler mpv $argv'
    // for site-specific videos (e.g. YouTube)
    alias yv='googler -w youtube.com --url-handler mpv $argv'

Look up YouTube for videos:

    yv fullmetal alchemist all openings

Open the search result index to stream the video in `mpv`. Magic!