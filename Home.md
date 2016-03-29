# Welcome to the __*FilePlayer*__ 's wiki!

### :information_source: What is *FilePlayer* ?

__*FilePlayer*__ is currently another great demo of what is possible to do in **HTML5**.

__*How to start?*__  
- Drag'n'drop one or more files in the visualisation area.  
Or
- Open a dialog box by :  
  *  using Ctrl+O shortcut
  *  clicking the "Folder" button
  *  clicking the "Play" button if the playlist is empty  
Then select one or more files and click "Open".  

__*Enjoy!*__ ;)

__*File formats accepted :*__  
- Audio : `mp3`, `ogg`, `wav`, `weba`
- Video : `mp4`, `ogm`, `webm`
- Subtitles : `srt`, `vtt`

###Controls###
####Playback controls (bottom-left)####
From left to right :
	- Folder button (or Ctrl+O) : add the selected file(s) in the playlist and play it right away.
	  If the playlist is not empty, the new added file(s) will be placed next to the current file.
	- Stop button : stop the playback. The last file played is still selected in the playlist.
	- Previous button (or 'p' key) : play the previous media in the playlist
	- Play/Pause button (or "Space" key) : Play or pause the media.
          If the playlist is empty, the Play button works the same as the Folder button.
	- Next button (or 'n' key) : play the next media in the playlist

Volume control :
        - Click to mute/un-mute the sound
          The icon is not the same if the sound is muted, low or high.
        - To choose the right volume you can :
              * Slide or click on the short red slider
              * Use the mouse/pad scroll.
        - The percentage volume is displayed on top left of the window during few seconds after you modified it.


     

### :computer: The technologies used

This project use **a lot of different technologies** :
* [**CSS3**](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS3) (with [**_Sass_**](http://sass-lang.com/))
* [**File**](https://developer.mozilla.org/en-US/docs/Web/API/File)
    * [**`<input type="file" multiple/>`**](https://developer.mozilla.org/en-US/docs/Using_files_from_web_applications)
    * [**Drag and drop API**](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
* [**Fullscreen**](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API)
* [**HTML5**](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)
    * [**`<canvas>`**](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas)
    * [**`<video>`**](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)
* [**JavaScript**](https://developer.mozilla.org/en-US/docs/Web/JavaScript) (with [**_UglifyJS_**](https://github.com/mishoo/UglifyJS2))
* [**WebAudio**](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
* [**WebGL**](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) (with [**_three.js_**](http://threejs.org/))

### :wrench: How to contribute ?

Currently, the project is still in an active rush development. But **any contribution is welcome**! :)  
You can start by [**opening an issue**](https://github.com/FilePlayer/fileplayer.github.io/issues) to propose a new idea and we will keep the [**todolist**](https://github.com/FilePlayer/fileplayer.github.io/wiki/Todolist) synced.  
See the [_**How to build**_](https://github.com/FilePlayer/fileplayer.github.io/wiki/How-to-build) page to learn how to build _FilePlayer_ on your personnal localhost.