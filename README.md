# TP Browser website

The website for TP Browser, live at https://tpbrowser.github.io

App updates are published in [kornchapattonpoon/tp-browser-updates](https://github.com/kornchapattonpoon/tp-browser-updates).

`download/` has the newest installer for each system, and `download/latest.json` their versions and SHA-256s. The Windows installer is kept in two parts (`TP-Browser-Windows-Setup.part1` and `.part2`) because GitHub only takes files under 100 MB; the page downloads both, checks the joined file against `windows.sha256` and saves it as `TP-Browser-Setup.exe`.
