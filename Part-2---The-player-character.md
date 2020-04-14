## A player character entity

Now that we've got the ability to define and switch between screens, lets next focus on getting something that the player can interact with. In this section, we're going to define the player character, and allow the player to move their representation around on the screen.

To do this, we're going to need a couple of things: a rendering system to draw our player character (represented here by that old Roguelike standby, the `@`), and some way of capturing the users inputs to actually move the player character around the screen. One approach would be to code this up in our main game file, checking each time through the main loop to see if the player pressed a specific movement key, and then manually drawing the player character onto their new position in the game world. This approach would certainly work, but we can do a bit better, while taking certain design points into consideration as well.

A couple of immediate concerns arise. How do we define a bunch of different game elements that behave sort of the same, but have subtle variations? How do we keep track of where each one of these elements is, and what they are doing? What happens if, say, the user casts a spell that allows them to take control of a monster for a few turns? How do we handle AI for each of these individual elements? As you can hopefully see, there are a lot of potential situations where our simple solution of manually keeping track of and handling game elements in the main loop will become tedious, very quickly. Thankfully, Gogue provides a smart way to handle this problem, in the form of an Entity Component System setup (ECS for short).

## What is an ECS?

An ECS is a way of representing, handling, updating, and using data, that is very well suited to the type of game we're building. 

An ECS has three parts:

1. Entity - An entity is nothing more than an integer ID.  An entity can have Components attached to it
2. Component - A container for metadata. A component defines things like the {X, Y} coordinates of an entity, the character that represents an entity, and whether or not the entity can move or not
3. System - A system adds functionality to an entity based on the components it has. A movement system may allow an entity to move when its turn has arrived, and a rendering system could draw all entities with an appearance component to the screen

Essentially, an entity is an identifier that has a series of components attached to it. A system acts up on entities that fit a certain criteria, or put more simply, entities with certain combinations of components attached to them. 

An ECS allows us to easily solve some of the problems outlined in the previous section. We can easily and cheaply create and store lists of entities representing everything from the player, to an Orc, to the stairs down to the next level, and everything in between. Because an entity is just an integer identify, these are small and easy to store. We can then associate components (metadata) to each entity to define how it interacts with the game world.

For example, lets say we need to create an Orc. We would create a new entity, and then decide what components it needs to act like an Orc. It needs an appearance (character representation, color, background), a location ({x, y} coordinates), and it needs to be able to move (give it a velocity each turn). By combining those three components, appearance, location, and movement, we can define what an Orc looks like and does each turn. And we can easily create many of them. By adding and removing components from the Orc as the game progresses, we can easily modify its behavior as well. The Orc sees the player and becomes enraged? Add an enraged component, so the system that handles enemy actions knows how to properly treat the Orc. Maybe the Orc drank a potion of invisibility, and the player can no longer see it? Remove the appearance component, so the Orc doesn't get drawn to the screen as normal each turn until the effect expires. An ECS gives us a lot of flexibility in designing dynamic gameplay systems.

And, luckily, Gogue comes with a light weight ECS setup ready to use, out of the box.

## Creating a new Entity

Lets jump right in, and define a new entity that will represent our player character.

In our main game file, in the `init()` function, we're going to first define a new Gogue EntityController. The EntityController is responsible for creating and coordinating all of the various entities that we will create for our game. Lets first define an EntityController variable. We'll also define our player. Remember, an entity is just an integer ID:

```go
var (
	windowHeight int
	windowWidth  int

	// Screen Management
	screenManager *screens.ScreenManager

	// Entity Component System controller
    // This is new
	controller *ecs.Controller
    
    // Player entity
	player int
)
```

Once we have that, in our `init()` function, lets instantiate a new EntityController, right below where we instantiate our ScreenManager:

```go
func init() {
 	...
    // Initialize an ECS controller. This will be responsible for controlling and coordinating every entity in the game
    controller = ecs.NewController()
}
```

And then, right below that, lets create our Player entity:

```go
// Create a player entity, and add a couple of key components to it
player = controller.CreateEntity([]ecs.Component{})
```

We're calling our EntityControllers `CreateEntity` method here, which will simply create a new integer ID, in sequence to any entities we've created before this. Since this is the first entity we're creating, our player will have an ID of 1. If we created a second entity, it would have an ID of 2. Gogue keeps track of all of this for you, so you don't really need to think about it.

We're also passing this method an empty list of of `ecs.Component`. If we actually had some defined components, we could tell Gogue right now which ones we want associated with our player, but we currently don't have any components defined.

With no components defined, our player character entity is pretty boring. It doesn't actually do anything. Lets change that by adding a few components to it.

## Components

First things first, let's create a new file, `components.go`. This will house all of our components. Then, lets start defining components. 

First though, lets take a second to think through the kinds of data containers that might be useful for our game. What do we want an entity to do? Well, we know we want to draw an entity onto the game screen, and that we want it (maybe) be able to move around. So, we probably want a component that represents the {x, y} location in the 2D game world, and we also probably want a component that stores what the entity looks like, and what it is called. Lets start there.

In our new `components.go` file, lets define our Position component first:

```go
type PositionComponent struct {
    X int
    Y int
}

func (px PositionComponent) TypeOf() reflect.Type {
    return reflect.TypeOf(pc)
}
```

This is all a component in Gogue is composed of: A standard Go struct with some arbitrary properties (X, and Y in this case), and a TypeOf method. 

```
Aside:

If you actually dig into the Gogue source, you'll find that the TypeOf method makes this struct fulfill the `Component` interface. 
```

For our `PositionComponent`, we define two public properties, X, and Y, that are both ints.

 The combination of these two properties will represent the physical location of an entity in our game. The TypeOf method is used for determining if an entity has a component of this type. This is required for each component created, and is a side effect of how Go defines if a struct implements an interface.

Cool, our entities can now have a location. Next, lets create a component that will give it a physical representation, or appearance in our game world:

```go
type AppearanceComponent struct {
    Glyph ui.Glyph
    Layer int
    Name string
    Description string
}

func (ac AppearanceComponent) TypeOf() reflect.Type {
    return reflect.TypeOf(ac)
}
```

This component stores a bit more complex data than our `PositionComponent`. First, it stores a Gogue Glyph. A Glyph is character, with a foreground and background color. We'll see how to use these in a minute. Next, we store a layer, as an int. BearLibTerminal, the rendering system Gogue utilizes can draw characters onto any number of layers, and can compose those layers on top of one another. Very handy, but not super relevant for our simple game (if you want to know more about this, check out the BearLibTerminal docs:  http://foo.wyrd.name/en:bearlibterminal:design). We'll only be using a single layer, `1` for this tutorial.

Next, we add a Name, which is the textual representation of this entity. Could be 'Orc', 'Player', 'Stairs', 'Merchant', 'Rock', etc. Finally, we also store a Description, which is a longer form describing the entity.

Now that we have a couple of components, we can register them with our ECS controller, and then attach them to our player entity. Back in the main.go file, we're going to add a new function:

```go
// RegisterComponents attaches any components we've outlined to the global ECS controller
func registerComponents() {
	controller.MapComponentClass("position", PositionComponent{})
	controller.MapComponentClass("appearance", AppearanceComponent{})
}

```

This function registers each component we've created, and assigns it a simple name in our ECS controller. This is a convenience we'll utilize later. Don't forget to call this method in our `init()` function:

```go
func init() {
	...

	// Initialize an ECS controller. This will be responsible for controlling and coordinating every entity in the game
	controller = ecs.NewController()

	// Initialize all of our game components, so we can compose entities from them
	registerComponents()

	// Create a player entity, and add a couple of key components to it
	player = controller.CreateEntity([]ecs.Component{})

	...
}
```

With our components registered, lets go ahead and add them to our player entity, also in the `init()` function:

```go
// Give the player an appearance
	playerGlyph := ui.NewGlyph("@", "white", "")
	playerAppearance := AppearanceComponent{Glyph: playerGlyph, Layer: 1, Name: "Player", Description: ""}
	controller.AddComponent(player, playerAppearance)

	// Set the players position
	controller.AddComponent(player, PositionComponent{X:10, Y:10 })
```

First, we create a new Glyph to represent the player. In this case, we're using the standard Roguelike `@` and coloring it white, with no background color. Next, we're creating an instance of our `AppearanceComponent`, adding our new Glyph to it, setting the layer to 1, giving it a name of 'Player', and no description (the name should be description enough!). Then, we're telling the entity controller to add this `AppearanceComponent` to the player entity. We're doing the same thing with the players `PositionComponent`, calling the entity controllers `AddComponent` method, and then adding a newly minted `PositionComponent`, setting the players location to {x: 10, y:10}. Our entity now has an appearance and a location which means...we can draw it to the screen! To do that, we're going to define our first system (the 'S' in ECS).

## Systems

A system in a ECS is the logic that acts upon a bunch of entities. The first system we're going to define will be a Rendering system that will draw to the screen any entities that have an `AppearanceComponent` and a `PositionComponent`. If we have an entity that doesn't have both of these, it will be ignored by the rendering system. I think seeing one in action will be the most useful, so lets jump right in. First, create a new file, `systems.go`, and inside of that, lets define our render system:

```go
type SystemRender struct {
	entityController *ecs.Controller
}

func (sr SystemRender) Process() {
	// Render all entities present in the global entity controller
	for e := range sr.entityController.GetEntities() {
		if sr.entityController.HasComponent(e, PositionComponent{}.TypeOf()) && sr.entityController.HasComponent(e, AppearanceComponent{}.TypeOf()) {

			pos := sr.entityController.GetComponent(e, PositionComponent{}.TypeOf()).(PositionComponent)
			appearance := sr.entityController.GetComponent(e, AppearanceComponent{}.TypeOf()).(AppearanceComponent)

			// Clear the cell this entity occupies, so it is the only glyph drawn there
			for i := 0; i <= 2; i++ {
				ui.ClearArea(pos.X, pos.Y, 1, 1, i)
			}
			ui.PrintGlyph(pos.X, pos.Y, appearance.Glyph, "", appearance.Layer)
		}
	}
}
```

A system starts out as just a struct. In this case, we're providing a property that will represent the entity controller we defined in our main file. The interesting part of the system, and what makes it a Gogue System, is the `Process` method. Our game loop will eventually have a list of systems to process each step, and all it will do is attempt to call the `Process` method for each system, which, in turn, will kick of the processing for that particular system. In the case of our SystemRender, this will be drawing all valid entities to the screen.

The first thing this system does, it start to iterate over all entities registered with the entity controller (currently just our player). Remember, each entity is just an integer. Next, we're checking to see if the current entity has a `PositionComponent` *and* a `AppearanceComponent`, using the entity controllers `HasComponent` convenience method. If the entity does not have both required components, we skip it, and move on.

If it does have the required components, we use the entity controllers `GetComponent` convenience method to get the component instances assigned to this entity. This will allow us to pull the properties off of each component for the entity and act with them accordingly. Finally, we clear all the layers in our terminal (this will stop us from printing a character on top of another, and will be more important when we add movement into the mix), and the we call Gogues `PrintGlyph` function, passing in the data from the `AppearanceComponent` and `PositionComponent` to print the entity to the screen.

We have a couple last things to do to tie this all together, and get something drawing to our screen: registering the system with our entity controller, and modifying our game loop to process any systems found from the entity controller on each step. Lets head back to our main file, and add a function to register systems:

```go
// RegisterSystems registers any needed systems to the global ECS controller
func registerSystems() {
	render := SystemRender{entityController: controller}

	controller.AddSystem(render, 1)
}
```

`AddSystem`, alongside the actual system, also takes an integer priority. This priority determines the order in which the systems will  be processed. A system with a priority of 1 will be processed before a system with a priority of 10, for example. Two systems with the same priority will be processed in a random order, but still before systems of higher priority number. Since we only have one system, we'll just set this to one right now (we'll see in a bit how prioritizing systems is useful).

Next, lets go to our main game loop. We're going to modify it a bit to accommodate handling and processing systems, rather than the manual rendering we've been doing to this point:

```go
func main() {
	// Set the global composition mode
	ui.SetCompositionMode(0)

	// Register all of our screens
	registerScreens()

	// Set the screen to the title screen
	screenManager.SetScreenByName("title")

	// Register our ECS systems onto the ECS controller
	registerSystems()

	// Exclude the render system from running each time through the game loop. We're going to let our screens handle
	// rendering of entities, so we don't want it to be called twice
	excludedSystems := []reflect.Type{}

	// Render the current screen
	screenManager.CurrentScreen.Render()

	// Refresh the screen, so our content shows up
    ui.Refresh()

	// Init the main game loop
	for {
		// First up, clear everything off the screen
		for i := 0; i <= 2; i++ {
			ui.ClearWindow(windowWidth, windowHeight, i)
		}
        
        screenManager.CurrentScreen.HandleInput()

		// Check if the current screen requires the ECS. If so, process all systems. If not, handle any input the screen
		// requires, and do not process and ECS systems
		if screenManager.CurrentScreen.UseEcs() {
			controller.Process(excludedSystems)
		}

		screenManager.CurrentScreen.Render()
		ui.Refresh()
	}

	gogue.CloseConsole()
}
```

There are a few new things going on here. First, we're calling our `registerSystems` function here to bind our systems with our entity controller. Next we're defining a new variable called `excludedSystems`. This will allow us to defer processing systems to a manual point, if we so desire. We'll see how this can be useful in a later tutorial. Next, in our actual loop, we wait on any input from the user, using the controls defined for the screen, then we're checking if the current screen is defined as using the ECS or not. If you recall from the previous tutorial, we set our `GameScreen` to have `use_ecs = true`. So, when we're on our game screen, we'll process our ECS systems. 

Thats pretty much it. The flow for our current setup each time through the loop looks like: clear the screen, check if the screen is using the ECS, if not, process the screens input, and render. If it is using the ECS, call each systems `Process` method. In this case, we'll call our SystemRenders `Process`, which will draw any entities to the screen that meet our criteria. 

You'll notice we still render using the screen as well, so lets go make sure our GameScreens `Render` method doesn't do anything:

```go
func (gs GameScreen) Render() {
	// Don't render anything here, it will be handled by an ECS system
}
```

And with that, we're done. If you run your game, you should see a little `@` showing up at coordinates {10, 10} on the screen. That was a lot of work just to get something so small drawn to the screen...but, in the end, we've set up a relatively elegant system for handling hundreds of entities with minimal stress on us as developers.

![Look at that little guy!](https://i.imgur.com/w2fubx3.png)

Next up, moving the player around!

The code for this part of the tutorial can be found [here](https://github.com/gogue-framework/gogue-rogue-example), tagged as [v1.0.0-tutorial2](https://github.com/gogue-framework/gogue-rogue-example/tree/v1.0.0-tutorial2)