Sprint 3: Procedural Ore Generation and Mining Mechanic

# Week 8
This week I focused on creating the mining mechanic so that the player can mine through walls and ores (once added).

Used a raycast to find the block the player is facing towards, if it is mineable the block gets destroyed.
Had to update the facing direction which I just did through the direction the player walks in.

<img width="1257" height="557" alt="image" src="https://github.com/user-attachments/assets/0e72c0b6-f1a4-4e68-9112-b999b1c6822f" />


I had a problem where the player would just instantly break blocks while the animation was playing and I wanted to create a small delay so they arent instantly broken, also so the player cant swing their pickaxe and walk at the same time. I used a coroutine for this with a mining duration

<img width="752" height="227" alt="image" src="https://github.com/user-attachments/assets/1302e823-949f-4403-8f47-26c4550c85e0" />

In the player movement script I created a reference to the mining script and had it check if the player was currently mining, if they were then the player could not move.

<img width="1192" height="360" alt="image" src="https://github.com/user-attachments/assets/34789d32-9ed3-477f-9a99-149fac3a92aa" />


# Week 9
This week I worked on populating the walls with ore veins. I used a similar process to the cave generation, however the ores will have a smaller fill percentage and will only appear in the walls.

<img width="1074" height="582" alt="Screenshot 2025-09-15 125255" src="https://github.com/user-attachments/assets/ae1cae68-de0c-422c-aa3f-54073717fbbb" />

<img width="458" height="350" alt="image" src="https://github.com/user-attachments/assets/3f9f09f2-4611-4af0-accb-7eb09e310222" />


<img width="1167" height="677" alt="image" src="https://github.com/user-attachments/assets/ffb43364-665a-45d4-bc2c-2f0b7e24b2c8" />



Added more ores.

https://gamedevbeginner.com/serialize-field-in-unity/


After finishing this sprint there are some problems I've found that I want to address:
1. some veins of ore are too large
2. there is a large amount of ore veins around the edges of the map, this because of the cellular automata algorithm which adds to the wall count when the tile is on the edge of the map. This works well for the cave systems but not for the ores. I think this raises a problem because players will eventually learn to go to the edges of the maps for more ore and this takes away the fun of a randomly generated map.

