# How To Create An Animation
In order to create an animation, you must first have a series of images that show the transition of the thing that you are animating. I am going to walk you through how I did the coin animation for our game. Lets open up a scene and get started!
1) Once you have your scene opened up, navigate to the following section in the `Project` panel: `Assets > BayatGames > Free Platform Game Assets > Coin Animation > png > 2x`
2) Use the shift button to select `image 1` through `image 16`
3) In the `Inspector` panel, under `Pixels Per Unit`, change the value to 256 if it is not done so already
4) Drag the selected png files into your scene
5) You can name and save your animation under the `Assets > Animation` folder. In this case you can name it CoinAnimation. You can overwrite the existing object in your branch.
6) Navigate to the `Project` panel and open `Assets > Animation`. You should see that your animation and a new image(number) has been created. Rename the image object to <AnimationName>Animator. In this case, it would be CoinAnimator. Again, you can overwrite the existing object in your branch.
7) Place the coin where ever you would like
8) In the `Inspector` panel, scroll down and click `Add Component`
9) Search for `Box Collider 2D` and click it.

You've just created your first Animation! To add more coins throughout your scene, just duplicate the Coin object in the `Hierarchy` panel and move it to a different location. Remember to give all objects in the `Hierarchy` panel good names.

# Confused?
You can follow this [tutorial](https://www.youtube.com/watch?v=on9nwbZngyw&list=WL&index=9&t=0s), and jump to the timestamp 7:10