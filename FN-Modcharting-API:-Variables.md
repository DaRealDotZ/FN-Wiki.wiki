# FN Modcharting API: Variables

These variables are only used in the modchart functions.

## Character Variables
* `p1 : Character` - The opponent character.
* `p2 : Character` - The player character.
* `dad : Character` - The dad character.
* `bf : Character` - The BF character.

***

## Note/Strum Variables
* `playerNoteOffsets : table/dictionary` - Contains Vector2 values which tells the player receptor offset..
* `opponentNoteOffsets : table/dictionary` - Contains Vector2 values, which tells the opponent receptor offset.  
* `leftStrums : table/array` - Contains the receptors that are on the left side.
* `rightStrums : table/array` - Contains the receptors that are on the right side.
* `dadStrums : table/array` - Contains the opponent receptors.
* `playerStrums : table/array` - Contains the player receptors.
* `allReceptors : table/array` - Contains opponent and player receptors.
* `noteGroup : string` - Returns what note-group the song is currently using.

***

## Miscellaneous Variables
* `flipMode : boolean` - A boolean that is based on whether the song is playing on the Dad side.



Modcharting API (UPDATED ON 07/03/2023)
	
	These variables are only used in the modchart functions:
	
	flipMode : boolean
		A bool which tells if it's playing Dad side.
	playerObjects : table/Dictionary
		Contains Character objects.
		Dad, BF
		Sometimes it will contain Dad2 on certain songs.
	playSound : function (<value> : Sound|Id,<Volume> : number)
		A function which plays sounds. (duh)
	camControls : table/Dictionary
		Handles the camera behaviour.
			|| CONTENTS ||		
			zoom : number
				Sets the game UI/camera zoom, depending by BehaviourType.
				This value is useless if BehaviourType is set to "Separate".
			BehaviourType : string (All,HUD,Camera,Separate)
				Changes how the zoom should work.
			hudZoom : number
				Sets the game UI zoom.
				Only effective if BehaviourType is set to "Separate".
			camZoom : number
				Sets the camera zoom.
				Only effective if BehaviourType is set to "Separate".
			camOffset : CFrame
				Camera offset.
			zooming : boolean
				Tells if the camera is zooming or not.
			zoomDisabled : boolean
				Toggles whenever the zoom should slowly tween back to their original value.
				Useful if you want to make a consistent zoom mechanic.
			follow : vector3
				This setting is used to change the following position of the camera with the character.
			camerashiftmultiplier : number
				Use this to multiply the size of the camerashift
			disablecamerashift : boolean
				Use this to disable the camera shift feature until it's re-enabled again
			defaultzoom : number
				Sets the default Camera/HUD zoom to the number given by the modchart.
				(This uses the lerp feature).
			defaulthudzoom : number
				Sets the default HUD zoom to the number given by the modchart.
				(This uses the lerp feature).
			defaultcamzoom : number
				Sets the default Camera zoom to the number given by the modchart.
				(This uses the lerp feature).
			CameraFPS : number
				Sets the camera FPS. // Higher Framerate = Fast Camera Movement
				(This uses the lerp feature).
			StayOnCenter : boolean
				Forces the camera to stay in center of the spot.
			DisableLerp : boolean
				Legacy usage of zoomDisabled but disables the camera position changing and zooming features and keeps the camera static.
				(Not recommended to use due to it removing alot of the camera's features).
	internalSettings : table/Dictionary
		Settings where you can toggle certain behaviours.
			|| CONTENTS ||
			autoSize : number
				Only used to determine sprite's size at start up.
				It's not recommended to edit this value.
			notesRotateWithReceptors : boolean
				This sets the notes to copy the receptors rotation.
			notesShareTransparencyWithReceptors : boolean
				This sets the notes to copy the receptors transparency. (Alpha variable for clarification)
			disableNowPlaying : boolean
				This disables the "Now Playing" frame from playing on the start function (used to have custom now playing frames for different songs)
				(THIS WILL ONLY WORK IF YOU DISABLE IT BEFORE THE START FUNCTION GETS CALLED whoever Start,preStart,init,preInit will work for it!)
				By default its set to false, which enables the now playing frame on the start up function
			OpponentNoteDrain : boolean|number
				This toggles whenever the NPC should drain the players health, if given value is a number.
				By default its set to False, which does nothing.
			useDuoSkins : boolean
				Determines if the engine should use separate Note skins for each side.
				Not recommended to edit, although it's only used once at start up.
			useBPMSyncing : booleans
				Toggles if the engine should use the BPM syncing.
				This is added beacuse certain modcharts breaks if this is used.
				We don't know why as well.
			currentNoteSkinChange : table|nil
				This variable is used to change the note skin as soon they spawn.
				Contains the XML, ImageLabel and a boolean in order to work.
				Not recommended to edit.
			showOnlyStrums : boolean
				Unused.
			NoteSpawnTransparency : number
				This variable is used to change the notes transparency as soon they spawn.
				Must range from 0 to 1.
			isCutscene : boolean
				Currently unused.
			ForceNoSplash : boolean
				Disables the note splashes for when the player/bot is hitting a note.
				(Also works with the bot).
			ForceNoBotplay : boolean
				Disables the botplay feature until the boolean is turned into false
			DrainTreshold : number
				When the health drain will stop after hitting the treshold.
				(Can only be used with OpponentNoteDrain turned on)
				0.06 = default
			ForceDeathOnLowHP : boolean
				Still being worked on.
	CheckingVariables : table/Dictionary
		Settings where you can check for certain gameplay visuals
			|| CONTENTS ||
			mapAvailable : boolean
				Tells if the stage is currently using a custom map.
	gameUI : Instance/ScreenGui
		Game user interface.
		If you want to add sprites to the UI, it's recommended to add them via gameUI.realGameUI.Notes
	gameHandler : table/Dictionary
		The engine module.
		changeIcon : (string, boolean) // string = Icon Name & boolean {true = bf, false = dad}
	unspawnedNotes : table/Array
		An array which contains unspawned notes.
		It's ordered by strumTime.
	noteLanes : table/Array
		An array that contains lanes with your current rendering notes. (can be BF or Dad, only one of them)
		I.E susNotesLanes[1][2]
			Should access the first lane of notes and the second rendering note.
	susNoteLanes : table/Array
		An array that contains lanes with your current rendering hold notes. (can be BF or Dad, only one of them)
		I.E susNotesLanes[1][2]
			Should access the first lane of hold notes and the second rendering note.
	noteGroup : string
		A string which tells what noteGroup is the song currently using.
	playerRates : table
		Contains the ratings of the local player.
			look into GameHandler to see the available rates.
	
	// FUNCTIONS // 
	
	changeScrollSpeed(isMult,numb) -- hi!! toon here :]

	-- some help for using this function:

	-- if you want to use a speed multiplier, make isMult true, and then the scroll speed will 
	-- be the song's regular speed
	-- or the player's forced scroll speed multiplied by numb!

	-- if you want to change it to a set number instead, make isMult false and then the scroll speed
	-- will be numb multiplied by the player's speed, note that if it's set it won't work if the player has
	-- force speed on!
	
	Kill()	-- Kills the player even if death enabled is off
	
	ChangeNoteSkin(name,boolSide)	-- Changes the player's noteskin to the given name
	
	// END OF THE FUNCTIONS TAB //
	
--]]