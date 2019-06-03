Custom data can be attached to notes (including bombs), obstacles (also known as walls), and lighting events simply by adding a `_customData` property to the event/note/obstacle object in the difficulty JSON file. For example, adding some custom fields to a note:

    "_notes":[
        {
            "_time":8.0,
            "_lineIndex":2,
            "_lineLayer":0,
            "_type":1,
            "_cutDirection":1,
            "_customData":{
                "foo":3,
                "bar":"Hello, BSMG!"
            }
        },

To get this data from a `NoteData`, `ObstacleData`, or `BeatmapEventData` object in your plugin code, cast it to the appropriate type from the `CustomJSONData.CustomBeatmap` namespace (`CustomNoteData`, `CustomObstacleData`, or `CustomBeatmapEventData`) and access the resulting object's `customData` property.

_Note: The recommended way to create custom events to trigger plugin functionality is with CustomJSONData's [custom events](https://github.com/artemiswkearney/CustomJSONData/wiki/Custom-events) feature. Custom data on lighting events should be used when your plugin does something related to the Beat Saber lighting event the data is placed on (e.g. changing the color of a group of lights or the direction of a ring spin), not to create new event types._