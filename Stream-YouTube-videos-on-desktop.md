![YouTube from googler](https://i.imgur.com/vulQVW8.png)

All you need to stream YouTube videos on your desktop with `googler` is a media player capable of streaming videos e.g. `mpv`.

### Procedure

Create an alias:

    alias yv='googler -w youtube.com --url-handler mpv $argv'
    // for Google Videos (any source)
    alias yv='googler -V --url-handler mpv $argv'

Look up YouTube for videos:

    yv fullmetal alchemist all openings

Open the search result index to stream the video in `mpv`. Magic!