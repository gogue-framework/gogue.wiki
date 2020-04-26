## Scrolling Camera

Last time, we set up a simple map, that was the exact same size as the window our game plays in. There were wall borders all around, so the player could not leave the window. Thats all well and good, if we want to have very small, rather uninteresting, maps. But we don't, we want to have large maps that take time to explore. So, what happens if we set our maps size variable to a size larger than the game window?

You can probably guess, but its a good exercise to do anyways. I'll wait.

The first thing you probably noticed is that if you move your character outside the bounds of the window (which should be possible if map.width and/or map.height is larger than windowWidth and/ windowHeight), it just disappears, and you can no longer see where you are going. Makes it kind of hard to get around. Lets solve this problem by implementing a scrolling camera.

Gogue has a simple, but very functional, scrolling camera built in. It allows us to define a viewport over our game world, and trigger moving it any time the player moves. The player is always centered in this viewport, so they move one space to the right, the viewport will shift what it can see one space to the right. This effectively gives us a camera that is always following the player. So, in our example above, where the player moved outside of the rendered window, once the player moved "off sccreen", the viewport will update over the player, and draw what the player can see within the viewports new location.

Lets look at this in code. The first thing we'll do is define a camera in our var block in main.go:

```go
var (
	.
    .
    .

	// GameMap
	gameMap *gamemap.GameMap
	wallGlyph ui.Glyph
	floorGlyph ui.Glyph

	// Game Camera
	gameCamera *camera.GameCamera
	.
    .
    .
)
```

Next, as usual, we'll instantiate that `gameCamera` in our `init` function:

```
func init() {
	.
	.
	.
	// Initialize the game camera
	gameCamera, _ = camera.NewGameCamera(1, 1, windowWidth, windowHeight)
}
```

We're setting the cameras starting position to (1, 1), but as soon as the game begins, we'll target the players position (which we don't have yet, thus the default). We're also setting the size of the cameras viewport to the same dimensions as the game window. If we had UI elements, like message logs, or stat areas, we could limit this viewport size to just the area where the game map gets rendered (something we'll do in a later article).

The above should all look familiar, as we implemented most of it last time, to make our map generation and rendering work. We've actually had the ability to scroll our camera around the whole time. One last thing, though, lets generate a larger map. I set mine to 100 by 100, and changed the map generation algorithm in our `SetupGameMap` function to use the `GenerateCavern` algorithm (which produces a much more interesting map than the Arena).

If you run the game at this point, you should be able to scroll around the map, and explore to your hearts content. 

Lets chat briefly about how the camera works, and whats going on. When we render the map on each frame, we pass the game camera, as well as the players current position, like so: `gameMap.Render(gameCamera, playerPos.X, playerPos.Y)` (this should look familiar, its the code we added to `GameScreen.Render()`). For performance reasons, as well as the practical reason of not drawing what the player can't see, when we render the map, we only render Tiles that are visible to the cameras viewport. Everything else gets ignored, and not drawn. So, on each frame, we are only ever drawing a small portion of the map immediately around the player. Upon calling `gameMap.Render()`, the first thing we do is move the camera to the players current position. The ensures we are only drawing what need each iteration.

Another interesting thing to note is that the coordinates within the cameras viewport are not the same as the gameMap coordinates. If the player has moved 75 tiles to the right, and 25 down, and we try to get the players position within the cameras viewport, we'll end up with an incorrect location as it maps to the gameMap. This is due to the viewport always being centered over the player as they move. Position (1, 1) within the viewport may actually be position (75, 25) on the gameMap. Both Gogues GameMap and GameCamera do all these conversions for you, so you don't really need to worry about them, but if you every find yourself manually getting the position of the player, remember that that position is relative to the GameMap, not the GameCamera.

## Field of Vision

Exploring around a cave system that you can see is one thing, but it would be much better if the player could only see a small area around them as they moved, as if they are holding a torch, and the light from that torch only extends so far around them. It makes the game much suspenseful, and makes exploration of our cave system much more meaningful. Thankfully, implementing a field of view/vision in Gogue is pretty straight forward.

In our `var` declaration:

```go
var (
    .
    .
    .
	// Player entity
	player int
	playerFOV fov.FieldOfVision
	torchRadius int
)
```

We're defining a `playerFOV`, which is a Gogue `fov.FieldOfVision` object. And we're also defining a torchRadius variable, which will be how many Tiles away from the player can be seen.

Next, in our init, lets instantiate these:

```
func init() {
	.
	.
	.
	// Initialize the players FOV
	playerFOV.InitializeFOV()
	torchRadius = 5
	playerFOV.SetTorchRadius(torchRadius)
}
```

We're just initializing the FOV here, and then setting the torch radius. Gogues FoV algorithm is a 360 degree raycasting approach. In general terms, its casts a ray, in increments, from the player. This ray will travel until it hits a Tile that has its `BlocksSight` property set to true. Once this is encountered, the ray stops, and we move to the next step in a circle around the player. Any Tiles the ray passes through that do have `BlocksSight` set to true are marked as visible to the player. We re-calculate these every time the player moves. 

In addition to the above, once a Tile is marked as visible, it is also marked as explored, which means the player remembers where it is. These Tiles get grayed out as the player moves away from them, but remain visible. This allows for mapping out your surroundings as you move around.

Lets set this FoV calculation to occur in our main game loop:

```
func main() {
	.
	.
	.

	for {
		// First up, clear everything off the screen
		for i := 0; i <= 2; i++ {
			ui.ClearWindow(windowWidth, windowHeight, i)
		}

		// Process the players Field of Vision. This will dictate what they can and cant see each turn.
		playerPosition := ecsController.GetComponent(player, PositionComponent{}.TypeOf()).(PositionComponent)
		playerFOV.SetAllInvisible(gameMap)
		playerFOV.RayCast(playerPosition.X, playerPosition.Y, gameMap)

		.
		.
		.
	}

	ui.CloseConsole()
}
```

A few things are happening here:

First, we get the players position, so the FoV algorithm knows where to raycast from. Next, call `SetAllInvisible`. This sets all Tiles on the map to be not visible by the player, effectively blanking out the map. This will give us a blank slate for figuring out what the player *can* see. If we didn't do this, we would have to keep track of which Tiles the player could see the previous turn, and then check those, and mark the ones they could no longer see as such. Lots of work, making everything invisible each turn is quicker and easier to reason about.

Finally, we call the FoV's raycast method. As described above, this checks which tiles the player can see, and marks them accordingly. Notice we give the FoV raycast method a reference to the gameMap. When we render the map at the end of the loop, these visible Tiles (as well as explored Tiles), will be rendered accordingly. 

Thats it! If you run your game, you should see much less than before, and can start mapping out your surroundings!

![A map! Huzzah!](https://i.imgur.com/rtdPl4V.png)

The code for this part of the tutorial can be found [here](https://github.com/gogue-framework/gogue-rogue-example), tagged as [v1.0.0-tutorial4](https://github.com/gogue-framework/gogue-rogue-example/tree/v1.0.0-tutorial4)