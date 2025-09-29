During sprint 3, I created a mining mechanic and began working on populating the walls with ore veins.


# Week 8

### Mining Mechanic
This week I focused on creating the mining mechanic so that the player can mine through walls and ores (once added).

Used a [raycast](https://docs.unity3d.com/6000.2/Documentation/ScriptReference/Physics2D.Raycast.html) to find the block the player is facing towards, if it is mineable the block gets destroyed.
Had to update the facing direction which I just did through the direction the player walks in.

![image](https://github.com/user-attachments/assets/0e72c0b6-f1a4-4e68-9112-b999b1c6822f)

I had a problem where the player would just instantly break blocks while the animation was playing and I wanted to create a small delay so they arent instantly broken, also so the player cant swing their pickaxe and walk at the same time. I used a [coroutine](https://docs.unity3d.com/6000.2/Documentation/ScriptReference/Coroutine.html) for this with a mining duration

![image](https://github.com/user-attachments/assets/1302e823-949f-4403-8f47-26c4550c85e0)


In the player movement script I created a reference to the mining script and had it check if the player was currently mining, if they were then the player could not move.

![image](https://github.com/user-attachments/assets/34789d32-9ed3-477f-9a99-149fac3a92aa)


# Week 9

### Generating Ores
This week I worked on populating the walls with ores.
I realized quickly that I couldn't just use the "fill" and "empty", that i would need to store more values for the walls and ores. So, I added tileType.

![image](https://github.com/user-attachments/assets/3f9f09f2-4611-4af0-accb-7eb09e310222)


It follows a similar process as the cave systems, with random noise and cellular automata, except the ore has a different fill percentage and number of cellular automata steps.

Then, I also had to make sure that the ores only spawned in the cave walls. I did this by checking that the grid location was both filled (after cellular automata) and was also a wall. If it was, then it would become an ore.

![Image](https://github.com/user-attachments/assets/5a021151-efda-4534-ada0-214dfc9b1522)


![image](https://github.com/user-attachments/assets/ffb43364-665a-45d4-bc2c-2f0b7e24b2c8)





# End of Sprint Review

After finishing this two week sprint, I'm not quite happy with everything and there a few things I still want to add / tweak before moving on to implementing seeds:

**Multiple Ores**  
I didn't get around to adding multiple ores during this sprint, I want to add at least two more variants but have the ability to add more in the future. These would spawn at different rates.

**Edges of the map**  
I've found that the edges of the map look very unnatural and abrupt so I think adding some extra stone around the edges before the borders would help fix this. 

There is also a large amount of ore veins generating around the edges, this is because of the cellular automata algorithm which adds to the wall count when the tile is on the edge. This works well for generating the caves but not so good for the ores, especially since I don't want the players to be drawn to the borders.

**Large ore veins**  
I think some of the ore veins are a little too big so I plan to look into a way to possibly limit the size of them.

The next sprint will focus on fixing these issues.