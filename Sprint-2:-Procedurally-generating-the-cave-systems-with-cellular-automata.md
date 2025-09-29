This sprint focuses on procedurally generating the cave systems using a random noise grid and cellular automata. 

I found Bronson Zgeb's blog on [Procedural Generation with Cellular Automata](https://bronsonzgeb.com/index.php/2022/01/30/procedural-generation-with-cellular-automata) very helpful during this sprint as he breaks down each step of the process.

# Week 6

### Random Noise Grid
This week I began sprint 2 with generating a random noise grid.
- Width and Height variables determine the size of the map, these can be changed in the inspector.
- I used an Enum (a type which defines a set of constants) to define each coordinate as either "EMPTY" or "FILL". 
- Going through each coordinate on the grid, a random number is generated and if this number is less than the fill percentage, then these coordinates are marked as filled.

![image](https://github.com/user-attachments/assets/9c49faa8-e911-4dec-87c4-1bd2d431d0c3)

With the random noise grid now created, it still had to be added to the game world. Following a guide on [spawning objects in Unity using Instantiate](https://gamedevbeginner.com/how-to-spawn-an-object-in-unity-using-instantiate/#spawn_prefab) I created a wall prefab, and instantiated it in every coordinate marked as "FILL".
Since I'm generating a large number of objects, I instantiated them as a child so that they would be nested under a parent object, making the hierarchy a lot easier to work with.


![image](https://github.com/user-attachments/assets/89d2b561-53fc-432b-a242-dc7447273b94)


Now when the game starts a random noise grid is generated that the player can walk through. The fill percentage is customizable, as well as the height and width of the map.

![image](https://github.com/user-attachments/assets/e9deb680-67b3-4bbd-bb8e-23f20549c5e8)



# Week 7
This week I implemented the cellular automata process to make the random noise grid look more like a cave system.

### Cellular Automata
Cellular Automata rearranges a grid values based on their neighbouring tiles in order to create a more structured and organized pattern. It goes through each grid coordinate of the random noise grid, checks how many of its neighbouring tiles is marked as "FILL", and if at least four of them are the coordinate is marked as FILL, otherwise it is EMPTY.

However, not all the neighbouring tiles are actually inside the grid, and therefore not marked as FILL or EMPTY. For this case, we consider these tiles as walls (or FILL).

![image](https://github.com/user-attachments/assets/cbb43092-e91f-40a1-bd1d-435318eb5208)


### Spawn Area
One problem with the randomly generated map, is that there is a chance the player will spawn in a wall. To fix this, I added a spawn area in the center of the map.

During the cellular automata process, it will check if the coordinate is in the map centre. If this bool returns true, that coordinate is marked as EMPTY and it moves onto the next coordinate instead of checking the neighbouring wall tiles.

![Image](https://github.com/user-attachments/assets/b0ee6254-300e-496f-b77e-b2c296334f17)


### Border & centering the map
Finally, I added a border to the outside of the map, I also centred the map during the InstantiateTiles process by creating a new vector2 position.

![Image](https://github.com/user-attachments/assets/27b01fd8-06e3-4c37-adfe-f39ef0c428d6)


![Image](https://github.com/user-attachments/assets/be5ffdba-5ff4-4907-bd29-90fce886ffa8)


# End of Sprint Review
I'm happy with the progress I made in this sprint and I think I'm ready to progress to the next stage where I implement a mining mechanic and generating ores.

One thing I do want to come back to in a future sprint is changing the border since it currently feels very abrupt. 
