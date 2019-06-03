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