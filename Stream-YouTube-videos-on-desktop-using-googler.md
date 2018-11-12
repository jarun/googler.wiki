![YouTube from googler](https://i.imgur.com/vulQVW8.png)

All you need to stream YouTube videos on your desktop using `googler` is `mvp`.

Create an alias:

    alias yv='googler -w youtube.com --url-handler mpv $argv'

Look up YouTube using the alias `yv`:

    yv fullmetal alchemist all openings

And use the result number to stream the video in `mpv`. Magic!