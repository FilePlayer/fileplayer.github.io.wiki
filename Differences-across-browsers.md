# List of the differences across _**Chrome**_, _**Firefox**_, _**IE**_, _**Edge**_

If you discover a bug who are not listed here, feel free to [open an issue](https://github.com/FilePlayer/fileplayer.github.io/issues) :)

* On **`Firefox`** there is a crash by moving the slider position (see the [bug report](https://bugzilla.mozilla.org/show_bug.cgi?id=1249540)).
* On **`Firefox`** the 360video doesn't work yet, but it's already work on **`FirefoxDeveloperEdition`**.
* On **`Firefox`** the shortcut `Ctrl+O` can't trigger `inputFile.click()` (for security purpose).
* On **`Firefox/IE`** the `File API` can't read a folder, only a list of files.
* On **`Edge`** the `Drag and drop API` isn't ready yet.
* On **`IE`** there is no `AudioContext API`, so no audio visualisation at all.
* On **`IE`** there is no support for `WAV` and `OGG` files.
