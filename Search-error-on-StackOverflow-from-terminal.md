<p align="center">
<a href="https://asciinema.org/a/212368"><img src="https://asciinema.org/a/212368.png" alt="Asciicast" width="734"/></a>
</p>

It's handy to look up an error string on StackOverflow from your terminal without having to leave it. `googler` can be set up to do that.

Create an alias to look up StackOverflow and open the first result (option `-j`), e.g., on Fish shell:

    alias so='googler -j -w stackoverflow.com (xsel)'
When you encounter an error, _select it with mouse_ and fire `so` on the terminal.

If you want to search the results in `googler` and cherry-pick them, remove the `-j` option.