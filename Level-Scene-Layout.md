# Building a Level
Navigate to the Project window in your workspace. If you don't see it, go to `Window > General > Project`. Underneath the `Assets` folder, there should be a folder named `Scenes`. Right click this folder, select `Create` and then `Scene` Name the scene based on what level you are working on. When you open up the scene you just created, you should see a blank workspace with a "Main Camera" shown in the `Hierarchy` panel. Right click the empty space in this panel, go to `2D Object` and select `Tilemap`. You should now see a grid on the screen. This grid will help you "paint" tiles onto the scene. From here you want to go to `Window > 2D > Tile Palette`. A tile palette is a collection of tile png images that you can use a brush tool to dynamically add them to your scene. A `Spring Tiles` palette has already been created, but if you would like to create your own custom palette, complete the following steps:
1) Click the drop down located on the top left of the `Tile Palette` panel, it may say "Spring Tiles" and click `Create New Palette`
2) Name your custom palette something
  * For example, `Winter Tiles`
3) Save the Palette in `Assets > Palettes` folder
4) Drag and drop your png tiles into the `Tile Palette` panel. **Make sure when you select your tiles to go to the `Inspector` panel and change the `Pixels Per Unit` to 256.**
5) Save the tiles under `Assets > Tiles`
  * If some tile names conflict with existing ones, select `Create New Copy`
Now you have created your own Tile Palette! You can select the brush tool or press `B` to start painting the tiles on to your scene. You can check out `Assets > Scenes > SampleScene` for reference.

# Animations
HOW TO CREATE/ADD ANIMATIONS ADD HERE

# Keep In Mind
When creating a level, make sure you keep in mind the scale of the level you are creating. For example, the Main Camera will be following the main character as it moves, and it takes up roughly 10 units by 14 units of space. There are also two main sections of each level: before the midway checkpoint, and after the midway checkpoint. So a single level could be hundreds of units wide. When creating the level obstacle course, make sure to consider player movements. Don't place unachievable or "trick shot" jumps. 

### Confused?
Check out the How to make a 2D Game in Unity [tutorial](https://www.youtube.com/watch?v=on9nwbZngyw&list=WL&index=9&t=579s) by Brackeys. 
* Jump to the time stamp 5:58 for a sorting layers walkthrough
* Jump to the time stamp 7:10 for a coin animation walkthrough
* Jump to the time stamp 10:55 for a brief tilemaps walkthrough