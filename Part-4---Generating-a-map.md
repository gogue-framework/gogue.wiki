## Map Generation

At this point in this tutorial series, if you've been following along, we're at the point where we've created a player entity, and can move it around the screen in response to user input. Thats pretty cool, but we're currently just moving it around a blank black screen. Less cool. Lets change that.

We're going to generate a map for the user to move around in. This involves a couple of things; generating a map, and making sure that the player can't move through walls. With both of those implemented, we'll have an interesting map for the player to move around and explore. Lets dive in.

Lets start by generating a map. Gogue makes this pretty easy, via the `gamemap` package. We'll be utilizing this package heavily during this section, as it does quite a bit for us. It contains facilities for initializing a  2D data structure to store Tiles, a concept we'll go over momentarily. It also contains methods to render a map to our game window, as well as tools to generate random maps in a variety of styles.

Gogue's `gamemap` package uses the notion of a 2D array of Tiles. A Tile is struct that looks like:

```go
type Tile struct {
	Glyph        ui.Glyph
	Blocked      bool
	BlocksSight  bool
	BlocksNoises bool
	Visited      bool
	Explored     bool
	Visible      bool
	X            int
	Y            int
	Noises       map[int]float64
}
```

A Tile represents a single "feature" on a map, whether that be a floor, wall, chasm, cliff face, etc. It has a Glyph, which is what it will be drawn to the screen as, and then it also has a (X, Y) coordinate pair, which represents where it is located on the map. Then, a Tile has a number of other meta data properties that define how it interacts with entities. Blocked, a bool, indicates if an entity can move through the tile or not. A wall would have Blocked set to true, floor, false. BlocksSight indicates if an entity can see through the Tile or not (this will come in handy during the next tutorial, where we implement field of vision). Visited indicates if the player has physically passed over this Tile, Explored indicates if the player has seen the tile, and Visible indicates if the Tile is currently in the players line of vision. Finally, Noises and BlocksNoises indicate if the Tile has any noise associated with it, and if it blocks the spread of noise (noise is an advanced concept that we probably won't get into in this series).

A gamemap is made up of a bunch Tiles of different type. In fact, its a pretty simple structure:

```go
type GameMap struct {
	Width      int
	Height     int
	Tiles      [][]*Tile
	FloorTiles []*Tile
}
```

A map simply consists of a width and height, a 2D array of Tiles, and a list of all Tiles that are floor (we'll see how this makes our lives easier later). What we're going to do is take one of these maps, and fill in a bunch of different Tile types to make a playable game map. Lets implement that.

In our main game file, main.go, we're going to define a couple of things to keep track of our game map, and the Tiles we'll use to fill it out. In our var definition at the top of the file:

```go
var (
	windowHeight int
	windowWidth  int

	mapWidth int
	mapHeight int

	rng *randomnumbergenerator.RNG

	// Global screen manager
	screenManager *screens.ScreenManager

	// Global ECS controller
	ecsController *ecs.Controller

	// GameMap
	gameMap *gamemap.GameMap
	wallGlyph ui.Glyph
	floorGlyph ui.Glyph

	// Game Camera
	gameCamera *camera.GameCamera
)
```

We've added a mapWidth and mapHeight variable to keep track of how big our map will be. This can be larger than the window size, but for that we'll need a scrolling camera to follow the player. We'll briefly introduce the camera concept in this section, but for an in depth look at how they work, the next section will fully implement that concept.

We've also added a random number generator, which we'll use for deciding where the player should start. Next, we define our actual gameMap object, followed by a wallGlyph and a floorGlyph. We'll be referencing these wall and floor glyphs a lot, so its easier to just define them here.

Finally, we create a new game camera object. This will be used when we render the map.

Now that we've got our variables, lets initialize them:

```go
func init() {
	runtime.LockOSThread()

	windowWidth = 50
	windowHeight = 25
	ui.InitConsole(windowWidth, windowHeight, "Gogue Powered Roguelike", false)

	rng = randomnumbergenerator.NewRNG()

	.
    .
    .

	wallGlyph = ui.NewGlyph("#", "white", "gray")
	floorGlyph = ui.NewGlyph(".", "white", "gray")

	// Set the map width and height
	mapWidth = 50
	mapHeight = 25

	// Initialize the game camera
	gameCamera, _ = camera.NewGameCamera(1, 1, windowWidth, windowHeight)
}
```

We're going to initialize our random number generator, followed by creating new Glyphs for wall and floor. I've chosen to use '#' for my walls (in white when the player can see them, and gray when they cannot), and '.' for my floors (same colors as the walls). This will give our map a very traditional Rogue feel. Next, I'm setting the map size, currently to the same size as the window, and then initializing our game camera. The camera will start at position (1, 1), and be the same size as the window. It will not move, as the map is the same size, so the player will never leave the cameras viewport (again, we'll go over this in more detail in the next section).

The astute reader may have noticed that we did not initialize our gameMap object. We're going to do that in a separate function, as its a bit involved. That function looks like:

```go
func SetupGameMap() *gamemap.GameMap {
	gameMap = &gamemap.GameMap{Width:mapWidth, Height:mapHeight}
	gameMap.InitializeMap()
	maptypes.GenerateArena(gameMap, wallGlyph, floorGlyph, true)

	// Set a random starting position for the player
	randomTile := gameMap.FloorTiles[rng.Range(0, len(gameMap.FloorTiles))]
	newPos := PositionComponent{X: randomTile.X, Y: randomTile.Y}
	ecsController.UpdateComponent(player, PositionComponent{}.TypeOf(), newPos)

	return gameMap
}
```

First, we create a GameMap with our specified width and height. We then call `InitializeMap`, which creates a 2D array of Tile in our GameMap object. Then, we actually generate our map. Here, I'm calling one of Gogue's map generation algorithms, `GenerateArena`, which creates a rather boring map with the edges as walls, and the center completely open. We'll use a more interesting generator later. For now, lets just take it as a black box that fills in each Tile of the GameMap with a value of either floor or wall.

Once we have our map defined, we need to find a place to set the player down. We could just hardcode a location, but we can't assume we won't put it on a wall Tile, or over a pit, or somewhere else they shouldn't be. This is where the GameMap.FloorTiles property comes in handy. When we call any of Gogues map generation algorithms, they set a list of all locations on the map that are floor, so we have a list of valid places to set the player down. Here, we're using our random number generator to get a random floor tile, and then set that as the player entitys Position.

Alright, we've got a generated map, and a valid starting location for the player. Lets draw the map to the screen. The GameMap ideally should be drawn before anything else, and also be on the lowest render level. We want to be able to draw entitys on top of the map, rather than the other way around. So, logically, we'll wan to immediately draw the map when we transition to the game screen:

```go
func (gs *GameScreen) Enter() {
	playerPos := ecsController.GetComponent(player, PositionComponent{}.TypeOf()).(PositionComponent)
	gameMap.Render(gameCamera, playerPos.X, playerPos.Y)
}
```

In our GameScreens Enter function, we'll render our map for the first time. This involves getting the players position, and feeding it, plus the game camera into our maps Render method (Render is a built in Gogue function). This will draw the map relative to what the camera can see (in this case, everything), and relative to what the player can see (again, everything).

We'll also want to re-draw the map everytime we run through our game loop, to reflect any changes. Say the player blows up a wall, or a pit opens up. So, we'll put the same code into our GameScreens Render method:

```go
func (gs *GameScreen) Render()      {
	playerPos := ecsController.GetComponent(player, PositionComponent{}.TypeOf()).(PositionComponent)
	gameMap.Render(gameCamera, playerPos.X, playerPos.Y)
}
```

If you recall, GameScreen.Render gets called each time through our game loop, so it will constantly reflect the current state of the map. It is important to note, as I briefly pointed out earlier, all game map Tiles get rendered on layer 0, meaning they are below every other entity in the game.

Finally, lets update our main method to setup our map, and render things correctly:

```go
func main() {
	// Register all screens
	registerScreens()
	registerSystems()
	excludedSystems := []reflect.Type{reflect.TypeOf(SystemRender{})}

	// Initialize the game map
	gameMap = SetupGameMap()

	// Set the current screen to the title
	_ = screenManager.SetScreenByName("title")
	screenManager.CurrentScreen.Render()

	ui.Refresh()

	for {
		// First up, clear everything off the screen
		for i := 0; i <= 2; i++ {
			ui.ClearWindow(windowWidth, windowHeight, i)
		}

		// Check if the current screen requires the ECS. If so, process all systems. If not, handle any input the screen
		// requires, and do not process and ECS systems
		if screenManager.CurrentScreen.UseEcs() {
			ecsController.Process(excludedSystems)
		} else {
			screenManager.CurrentScreen.HandleInput()
		}

		screenManager.CurrentScreen.Render()
		ecsController.ProcessSystem(reflect.TypeOf(SystemRender{}))

		ui.Refresh()
	}

	ui.CloseConsole()
}
```

There are three additions here:

1. We have added our SystemRender to the list of excluded systems. I'll explain why in a second
2. We call setupGameMap and assign its resultant GameMap to our gameMap variable
3. Inside our game loop, we manually call SystemRender *after* we call the Screens Render method

Theres some interesting things going on here around rendering, and rendering order. Remember how I said the map renders at the lowest level? Well, it also clears everything from the screen each time it renders. So, when we call GameScreen.Render, it first clears the entire screen, then re-draws the map. Thats fine, as long as we don't have any entities currently drawn on the screen. In our previous setup, our Systems would get processed, SystemRender included, which would draw all entities to the screen, and then we would call CurrentScreen.Render (but this call wasn't actually doing anything before). With our map being drawn, if we draw our entities to the screen, and then call GameScreen.Render, it will erase our entities, and then redraw our map, sans entities. This is not what we want.

So, we exclude our entity rendering system from standard system processing, and trigger it after the map has re-drawn. This way, our map gets re-drawn on each frame, and as soon as thats complete, we draw our entities onto the newly drawn map, and everything displays correctly, awaiting user input to start the process again. A bit arduous, but it gives us a clean way to properly render things in the correct order.

Alright, lets fire up the game, and see the fruits of our labors!

![A map! Huzzah!](https://i.imgur.com/I8LfphZ.png)

You can now move around a (slightly) more interesting landscape than the black wasteland we had before. But theres still one more thing we need to do: if you move towards a wall, you'll notice that your player clips through it, and keeps going. Lets fix that.

We're first gonna add a new Component, to indicate if an entity blocks movement or not. We won't be using it yet, since we don't have any entities aside from the player, but while we're working on blocking movement, we might as well add it:

```go
type BlockingComponent struct {}

func (bc BlockingComponent) TypeOf() reflect.Type { return reflect.TypeOf(bc) }
```

Just a simple flag component that indicates if the entity blocks other entities from moving through it.

Now, lets modify our SystemInput System:

```go
func (si SystemInput) Process() {
	// Get all entities that can be controlled by the player. Most of the time, this will just be the player entity, but
	// it may be possible to take control of other entities. This system will block until the player has taken an action
	key := ui.ReadInput(false)

	if key == ui.KeyEscape {
		// Shift the screen back to the title screen
		_ = screenManager.SetScreenByName("title")

		// Render the screen
		screenManager.CurrentScreen.Render()

		return
	}

	// Fow now, just handle movement
	if ecsController.HasComponent(player, PositionComponent{}.TypeOf()) && ecsController.HasComponent(player, AppearanceComponent{}.TypeOf()) {

		// Check if the player is currently capable of movement (has a movement component)
		if ecsController.HasComponent(player, MovementComponent{}.TypeOf()) {
			pos := ecsController.GetComponent(player, PositionComponent{}.TypeOf()).(PositionComponent)

			// Clear the existing appearance from the screen, since it will be moving. This will prevent artifact trails.
			ui.PrintGlyph(pos.X, pos.Y, ui.EmptyGlyph, "", 1)

			var dx, dy, newX, newY int

			switch key {
			case ui.KeyRight, ui.KeyL:
				dx, dy = 1, 0
			case ui.KeyLeft, ui.KeyH:
				dx, dy = -1, 0
			case ui.KeyUp, ui.KeyK:
				dx, dy = 0, -1
			case ui.KeyDown, ui.KeyJ:
				dx, dy = 0, 1
			}

			if !gameMap.IsBlocked(pos.X + dx, pos.Y + dy) && !GetBlockingEntities(pos.X + dx, pos.Y + dy, si.ecsController) {
				newX = dx + pos.X
				newY = dy + pos.Y

				cameraX, cameraY := gameCamera.ToCameraCoordinates(pos.X, pos.Y)
				ui.PrintGlyph(cameraX, cameraY, ui.EmptyGlyph, "", 1)

				newPos := PositionComponent{X: newX, Y: newY}
				si.ecsController.UpdateComponent(player, PositionComponent{}.TypeOf(), newPos)
			}
		}
	}
}

```

The bit we're interested in is the new if statement towards the bottom. We check the gameMap Tile that the player wants to move to, and see if it has a blocking property. If it does, we won't move there. We also check a new method called GetBlockingEntities, which checks all entities to see if there is one in the position the player wants to move into, and if it has the BlockingComponent, movement is cancelled. That method, which I put into a file called `utils.go`, looks like this:

```go
func GetBlockingEntities(x, y int, entityController *ecs.Controller) bool {
	for _, entity := range entityController.GetEntitiesWithComponent(BlockingComponent{}.TypeOf()) {
		entityPosition := entityController.GetComponent(entity, PositionComponent{}.TypeOf()).(PositionComponent)

		if entityPosition.X == x && entityPosition.Y == y {
			return true
		}
	}

	return false
}
```

Nothing new there, get all blocking entities, check their position, if its where the player wants to move, return true that movement should be blocked.

Theres some more camera related code in the SystemInput that we're going to ignore for now (next section we'll go over it in depth). 

If you run again, and try to move into a wall, you should bounce off and stay put. Great, we've got a map, and we can constrain the player within that map!

The code for this part of the tutorial can be found [here](https://github.com/gogue-framework/gogue-rogue-example), tagged as [v1.0.0-tutorial4](https://github.com/gogue-framework/gogue-rogue-example/tree/v1.0.0-tutorial4)