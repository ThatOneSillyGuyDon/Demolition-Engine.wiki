# Opponent/CPU Note Skins

All characters have a note skin now (Pixel Skins coming soon)

This is currently run under mayo78’s CPU Skin code, if you plan to give your mod’s character a note skin of their own, it’s simple:

### Under `Note.hx`, look for this code shown below:

```haxe
                switch(char.toLowerCase())
		{
			case 'dad':
				skin = 'Skins/DADNOTE_assets';
				antialias = true; //same as before
			case 'gf' | 'gf-opponent' | 'gf-car' | 'gf-christmas':
				skin = 'Skins/gfNOTE_assets';
				antialias = true;
			case 'mom' | 'mom-car':
				skin = 'Skins/MOMNOTE_assets';
				antialias = true;
			case 'parents-christmas':
				skin = 'Skins/ParentsNOTE_assets';
				antialias = true;
			case 'pico' | 'pico-player':
				skin = 'Skins/picoNOTE_assets';
				antialias = true;
			case 'monster' | 'monster-christmas':
				skin = 'Skins/LemonboiNOTE_assets';
				antialias = true;
			case 'spooky':
				skin = 'Skins/SpookyNOTE_assets';
				antialias = true;
			case 'bf-pixel-opponent':
				skin = 'Skins/pixelBF-notes';
			        antialias = false;
		}
```

Under the pixel bf skin code, you can copy and paste the skin code and modify it to the name of your character json file and image (character name MUST be all lowercase if there are any caps)

For Example:

```haxe
case ‘captain’:
        skin = ‘Skins/CaptainNotes’;
        antialias = true;
```

### Save it, and then go to `StrumNote.hx`, it should pretty much look the same as in Note.hx

in case you need to see how it looks like again for whatever reason, here is how it looks like in the file:

```haxe
		switch(char)
		{
			case 'dad':
				skin = 'Skins/DADNOTE_assets';
				doAntialiasing = true; //same as before
			case 'gf' | 'gf-opponent' | 'gf-car' | 'gf-christmas':
				skin = 'Skins/gfNOTE_assets';
				doAntialiasing = true;
			case 'mom' | 'mom-car':
				skin = 'Skins/MOMNOTE_assets';
				doAntialiasing = true;
			case 'parents-christmas':
				skin = 'Skins/ParentsNOTE_assets';
				doAntialiasing = true;
			case 'pico' | 'pico-player':
				skin = 'Skins/picoNOTE_assets';
				doAntialiasing = true;
			case 'monster' | 'monster-christmas':
				skin = 'Skins/LemonboiNOTE_assets';
				doAntialiasing = true;
			case 'spooky':
				skin = 'Skins/SpookyNOTE_assets';
				doAntialiasing = true;
			case 'bf-pixel-opponent':
				skin = 'Skins/pixelBF-notes';
				doAntialiasing = false;
			default:
				if(PlayState.SONG.arrowSkin != null && PlayState.SONG.arrowSkin.length > 1) skin = PlayState.SONG.arrowSkin;
		}
```
You pretty much do the same thing here, so, here’s the example again:

```haxe
case ‘captain’
        skin = ‘Skins/CaptainNotes’;
        doAntialiasing = false;
```
NOTE: you do not need to worry about lowercasing everything here, but, it is case sensitive

After that, compile your game, and your character should have the note skin you want it to have!

(The note skin will appear on the corresponding character, regardless of the song)

### If you’re lazy, or don’t have a powerful enough PC to do this, there’s always a Lua option for this:

```lua
function onCreatePost()
 	if dadName == 'dad' then --replace the name for your character name
 		for i=0,4,1 do
 		setPropertyFromGroup('opponentStrums', i, 'texture', 'Skins/DADNOTE_assets') --replace this with your note skin
 		end
 		for i = 0, getProperty('unspawnNotes.length')-1 do
 			if not getPropertyFromGroup('unspawnNotes', i, 'mustPress') then
 				setPropertyFromGroup('unspawnNotes', i, 'texture', 'epicUI/DADNOTE_assets'); --same thing as the first one
 			end
 		end
 	end
 end
```

### -Player Note Skins Currently Being Worked On-