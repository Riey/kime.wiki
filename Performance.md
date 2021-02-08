# Performance

I made [engine](https://github.com/Riey/kime-engine-bench) benchmark (between libhangul) and [gtk](https://github.com/Riey/korean-ime-benchmark) immodule benchmark (between uim, fcitx, ibus)

it's not perfect but both versions show kime is several times faster than others

## Why is that fast?

Main reason is kime is really _small_ project compare to other IMEs and only targeted `Korean` which has very simple input mechanism

and thanks to Rust it's easy to make performant code :D