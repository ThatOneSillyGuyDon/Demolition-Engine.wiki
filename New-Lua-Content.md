# Game Window Movement

yeah, this was made by lemz1, so, you can thank them for this existing code

Example Script:
```lua
function onUpdate()

    songPos = getSongPosition()
    local currentBeat = (songPos/1000)*(bpm/60)
        setProperty('window.x', windowX + math.sin(currentBeat) * 15)--X axis
        setProperty('window.y', windowY + math.cos(currentBeat) * 15)--Y axis
        setProperty('window.width', windowW + math.sin(currentBeat) * 15)--height
        setProperty('window.height', windowH + math.sin(currentBeat) * 15)--height

end
--script by lemz1
```

# Shaders

Yeah, yeah, we get it, you want shaders, so, here they are, to get a better understanding of which shaders are which, I’d go look at the [shaders example](https://github.com/DEMOLITIONDON96/Demolition-Engine/blob/main/docs/shaders_example.lua) here.

Here’s an example with the usage of shaders on the opponent and icon:

```lua
function onCreatePost()
    addEffect1('dad', 0.002);
    addEffect1('iconP2', 0.025);
    addEffect4('dad', 0, true, false, true);
    addEffect4('iconP2', 0.3, true, true, true);
end
```

There is more to come to this page, so, stick around :)