In addition to providing access to the custom data found in `info.dat`, `CustomJSONData.CustomBeatmap.CustomBeatmapData` provides a new array of `CustomEventData` objects. Not to be confused with `CustomBeatmapEventData`s, which are Beat Saber lighting events with custom data added, this is a place for entirely new events added to the game by plugins. These events are stored in difficulty `.dat` files. Here's an example of what a custom event might look like inside a difficulty:

    "_version":"2.0.0",
	"_customEvents":[
	    {
	        "_time":0.0,
	        "_type":"HelloWorld",
	        "_data":{
	            "foo":1.0,
	            "message":"Hello from a custom event!"
	        }
	    }
	]
    "_events":[
    // ...

The bad news: currently there exists no standardized facility for subscribing to these events, nor indeed any system to broadcast them. However, they're available on `CustomBeatmapData`s for your plugin to process, if you wish to do this manually. A plugin dedicated to this task is also in the works.