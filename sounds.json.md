All sound commands that the bot will respond to are loaded in the sounds.json file located in "./sounds" (relative to the bot's root directory)

# Example file
```json
{
    "command": {
        "random": false,
        "category": "battle",
        "tracks": [
            {
                "path": "pathToSong.mp3",
                "loop": 0
            }
        ]
    },
    "command2": {
        "random": false,
        "category": "ambience",
        "tracks": [
            {
                "path": "pathToSong2.mp3",
                "loop": -1
            }, 
            {
                "path": "pathToSong3.mp3",
                "loop": 2
            }
        ]
    },
    "command3": {
        "random": true,
        "category": "barfight",
        "tracks": [
            {
                "path": "pathToSong2.mp3",
                "loop": 1
            }, 
            {
                "path": "pathToSong3.mp3",
                "loop": 2
            }
        ]
    }
}
```