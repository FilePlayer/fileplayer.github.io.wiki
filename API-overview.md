An overview of the **API** written [here](https://github.com/FilePlayer/fileplayer.github.io/tree/master/api).

``` javascript
document: {
	fullscreen:       function( elem ),
	toggleFullscreen: function( elem, b ),
	exitFullscreen:   function(),
	isFullscreen:     function()
}

window.api: {
	files: {
		add: function( files )
	},
	playlist: {
		push:        function( files ),
		pushAndPlay: function( files )
		select:      function( nodeFile ),
		prev:        function(),
		next:        function(),
		autoplay:    function( mode )
	}
	keyboard: {
		shortcut: function( keys, fn )
	},
	subtitles: {
		newTrack: function( file ),
		isEnable: function(),
		enable:   function(),
		disable:  function(),
		toggle:   function( b ),
		select:   function( track ),
		findCue:  function(),
		delay:    function( sec )
	},
	audio: {},
	video: {
		unLoad:       function(),
		load:         function( url ),
		play:         function(),
		pause:        function(),
		isPlaying:    function(),
		isStopped:    function(),
		playToggle:   function( b ),
		stop:         function(),
		duration:     function(),
		currentTime:  function( sec ),
		volume:       function( vol ),
		mute:         function(),
		unMute:       function(),
		isMuted:      function(),
		muteToggle:   function( b ),
		playbackRate: function( rate ),
		opacity:      function( o )
	},
	thumbnail: {
		cache: {
			init:     function( size ),
			newImage: function( sec, img ),
			getImage: function( sec, tolerance )
		},
		canvas: {
			drawFromImg:   function( img ),
			drawFromVideo: function()
		}
	}
}
```
