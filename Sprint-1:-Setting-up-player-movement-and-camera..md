This sprint focuses on setting up the unity project and adding some basic player movement and animations. Game Code Library's [Top Down Tutorial Series](https://www.youtube.com/watch?v=r5TOpRmQh-o&list=PLaaFfzxy_80HtVvBnpK_IjSC8_Y9AOhuP&index=1) came in handy for implementing the player movement, animations and camera.



# Week 5

### Sprites and Animations
I created some pixel art sprites for the players idle, walk, and mining animations.
![Image](https://github.com/user-attachments/assets/31dfe550-7d67-40d4-a334-6a17a0eed7aa)

After importing the sprites, I then created the animations in the unity animator. In the animation controller, I used a blend tree for the idle and walking animations, while for the mining animation I used a bool.

![Image](https://github.com/user-attachments/assets/367da109-6a23-4bff-88e9-9d3666c1c3ca)

![Image](https://github.com/user-attachments/assets/5302ba30-d016-4ff1-ae35-9c4ac876f69b)


### Player movement
I created a quick player movement script so that the player can move in all four directions.
- When the player walks left the sprites are flipped.
- To animate the player, I used SetFloat to send the square magnitude of the movement vector to the animator. This updates the blend tree so that whenever the player is moving (float = 1) the walking animation plays, and when the player is standing still (float = 0) the idle animation plays.

![Image](https://github.com/user-attachments/assets/0271150f-8423-4735-a69d-868749f54871)

### Mining Animation
I also created a new script for the mining mechanic and quickly tested that the animation plays when the 'Mine' button is pressed. I plan to revisit this in a future sprint when I implement the mining mechanic.
![image](https://github.com/user-attachments/assets/bdbfb3c5-8a96-456b-a41f-7acc6b72d4f5)

### Camera
Finally, I set up a basic camera to follow the player around using cinemachine.

# End of Sprint Review
I've accomplished everything I set out to for this sprint within the first week, so I will be moving onto the next sprint in week 6.
With the unity project set up, the next sprint will focus on generating the cave systems using random noise and cellular automata.


