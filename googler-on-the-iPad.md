This is more of a curiosity than an actual productive activity, but sure enough, you can do it on iOS in general.

Download the [Pythonista 3](https://itunes.apple.com/us/app/pythonista-3/id1085978097?mt=8) app (paid, but worth every penny for scripting nerds like me), then install the [StaSh](https://github.com/ywangd/stash) shell (follow the official instructions). While Pythonista can run googler directly, StaSh gives you something resembling a full POSIX shell, complete with clones of pip, wget, etc., and it supports ANSI escape sequences.

Launch the StaSh shell, and download googler:

```console
$ wget https://raw.githubusercontent.com/jarun/googler/master/googler -o googler.py
```

(We name the script `googler.py` so that Pythonista does syntax highlighting; it is not necessary.)

You can now run googler with `python3 googler.py` (`./googler.py` has encoding issues for whatever reason):

```
$ python3 googler.py ...
```

![Screenshot of googler in StaSh](https://user-images.githubusercontent.com/4149852/48368656-5f12ba80-e682-11e8-92ea-260ab1712da8.png)

Opening links works too:

![Screenshot of link opened in in-app browser](https://user-images.githubusercontent.com/4149852/48368672-676af580-e682-11e8-9b57-7a4350d309e1.png)

Screenshots taken on the gorgeous 2018 12.9’’ iPad Pro.