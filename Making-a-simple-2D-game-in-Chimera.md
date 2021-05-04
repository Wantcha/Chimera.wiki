# How to work with Chimera

Despite its still relatively primitive stage, Chimera is a fully functional game engine, capable of building and exporting simple games. I will show what the general workflow is when creating a game in Chimera by showing you the steps I took when creating the example project included in the source code, **Super Cool Fish Game (with bombs)**, which definitely didn't have me rewrite a third of the engine because it made realize how broken the code was.

## 1. Setting up the project

When opening Chimera, you will be prompted to create a new project or open an existing one. We're gonna select New Project and select an empty folder where our project will be set up.

After that, we are now free to use Chimera and are directed into an empty scene. We will go to File -> Save Scene as.... We will go into our assets folder and save our scene with the name "MainScene.chimera".

## 2. Creating Entities and attaching textures

Let's create some objects. Right-click into the Hierarchy tab and goto Create->Sprite. Holy scrap, we have a white square! I am going to click on the square and look at its Components in the Properties window. There, I am going to click on the square next to the Texture section, navigate to where in the assets folder I put my background image, click on it and press Select. Lo and behold, we have an image in the scene! I am going to go ahead and rename the entity in the properties to "Background" and try holding Alt and dragging left-click in the scene to orbit around.

Next, I am going to create a Camera entity in the scene, so we can actually have things rendering in the game because right now our Game view is completely dark. After creating the camera, we drag it back on the Z-axis to about 8, so it can actually see the image and we set its Projection Type to Orthographic (since we are making a 2D game).

After that, we'll resize the background to fit the entire space of the camera. We'll go on and also add sprite entities for the fish and the bomb and space them a bit in the scene.

## 3. Our first script

## 4. Creating Entity Wraps and making bombs spawn

## 4. Making the fish move and dash

## 5. Checking for collisions

## 6. Adding menus and UI

## 7. Making the game harder

## 8. Setting up the scenes and exporting the game