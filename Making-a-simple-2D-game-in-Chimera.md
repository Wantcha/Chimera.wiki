# How to work with Chimera

Despite its still relatively primitive stage, Chimera is a fully functional game engine, capable of building and exporting simple games. I will show what the general workflow is when creating a game in Chimera by showing you the steps I took when creating the example project included in the source code, **Super Cool Fish Game (with bombs)**, which definitely didn't have me rewrite a third of the engine because it made realize how broken the code was.

## 1. Setting up the project

When opening Chimera, you will be prompted to create a new project or open an existing one. We're gonna select New Project and select an empty folder where our project will be set up.

After that, we are now free to use Chimera and are directed into an empty scene. We will go to File -> Save Scene as.... We will go into our assets folder and save our scene with the name "MainScene.chimera".

## 2. Creating Entities and attaching textures

Let's create some objects. Right-click into the Hierarchy tab and goto Create->Sprite. Holy scrap, we have a white square! I am going to click on the square and look at its Components in the Properties window. There, I am going to click on the square next to the Texture section, navigate to where in the assets folder I put my background image, click on it and press Select. Lo and behold, we have an image in the scene! I am going to go ahead and rename the entity in the properties to "Background" and try holding Alt and dragging left-click in the scene to orbit around.

Next, I am going to create a Camera entity in the scene, so we can actually have things rendering in the game because right now our Game view is completely dark. After creating the camera, we drag it back on the Z-axis to about 8, so it can actually see the image and we set its Projection Type to Orthographic (since we are making a 2D game).

After that, we'll resize the background to fit the entire space of the camera and move it back on the Z-axis to about -10, so it renders behind everything else. We'll go on and also add sprite entities for the fish and the bomb and space them a bit in the scene.

## 3. Our first script
We are going to go into the assets folder and create a new folder called "Scripts". In the scripts folder, we're going to create a new text document and call it "Bomb.lua" (make sure the extension is also changed, so the file isn't "Bomb.lua.txt"). We want to make the bomb move to the right of the screen at a constant speed.

At the top of the script, we'll make a variable `local speed` and default it at 3.0 (it's a good practice to make all variables local, unless they specifically need to be global).

Below, we'll declare the `Update` function, which will be run once every frame. Don't forget the `ts` (delta time/timestep) parameter. Inside of it, we'll take the Transform component of the current entity and make it equal to a new Vector3, where the X position has the value `speed * ts` (we multiply this value by `ts` to make sure the bomb will move at a constant speed, regardless of framerate; if you want more information on this, google "delta time in games"). Now the bomb will always move towards the right side of the screen.

We also want the bomb to destroy itself once it passes the edge of the screen since we don't need it anymore, so let's check that scenario. At the top of the script, I'll declare a `cameraEntity` variable and leave it empty. Below, I'll declare the `Init` function, which will be executed once at the start of the entity's creation. There, I'll use the `GetEntityByName` function to get the "Camera" entity. In `Update`, I'll get the Camera Component of that entity and store it in a `camera` variable, declared within the function. What we want is the X position in world space of the left edge of the screen. I am going to use Camera Component's `ScreenToWorld` function to convert the Vector2(0, 0) (which is the bottom-left corner of the screen in window space) and store its X position in another variable for clarity, since we only need that component of the vector.
After that, we simply compare our current X position to the value we've just converted and if it's less than that, it means we passed the edge and we can destroy the current entity.

We can go ahead and save this, go in the editor and attach a Lua Script Component to the bomb and specify this script from the Properties, similar to how we did for the textures. Now, if we hit Play at the top of the screen to enter Play Mode, we should see the bomb slowly moving to the right and disappearing (make sure the bomb is placed within the Game view bounds before). Exiting Play Mode will revert all changes made during this mode, so we don't have to worry about creating the bomb again.

## 4. Creating Entity Wraps and making bombs spawn

Now we want to create a system that spawns bombs at the right side of the screen using a time interval. Let's create a new script and call it "BombSpawner.lua". In the scene, we'll create an empty entity, call it "GameManager" and attach this script to it. Next, I'll take the Bomb entity and attach a Circle Collider 2D Component to it and edit it in the Properties to fit the shape of the bomb. It won't do much now, but we'll set it up for later. Next, I'll drag and drop the Bomb from the Scene Hierarchy to the Project Manager tab. This will create the entity wrap "Bomb.wrap" that we can use in script or in the editor to create more of this predefined entity.

Just like in the last script, we'll hold a variable for our Camera entity and initialize it in the `Init()` function. Next, we'll create a new function and cal it "SpawnBomb()". In `SpawnBomb()`, I'll spawn the Wrap using the `SpawnWrap()` function and make sure I insert the correct path as the argument ( Paths need to be relative to the assets folder and start with a backslash. Also, because we are working on windows and the source codes works with the operating system's weird formatting, we need to type a double backslash for each backslash, so "\Bomb.wrap" becomes "\\Bomb.wrap" ). We'll retain the value returned by this function in a variable so we can have a reference to the entity that we've just spawned. Using the Camera Component, we'll get the world position of the right side of the screen using once again the `ScreenToWorld` function. We'll then set the X position of the newly spawned to the converted value add a small offset so it spawns outside the screen and not right on the edge. I'll also make the Z coordinate to be -0.5, just so the bombs render behind the fish.

## 4. Making the fish move and dash

## 5. Checking for collisions

## 6. Adding menus and UI

## 7. Making the game harder

## 8. Setting up the scenes and exporting the game