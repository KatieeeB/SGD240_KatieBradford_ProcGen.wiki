Sprint 2: Procedurally generating the caves with cellular automata

# Week 6
This week I began sprint 2 by coding the generation of a random noise grid.

- width and height of the map, it goes through every value and generates a random number. If this number is less than the fill percentage than it marks those coordinates as filled.


Random Noise Grid:

![image](https://github.com/user-attachments/assets/9c49faa8-e911-4dec-87c4-1bd2d431d0c3)

In order to see this random fill grid and ensure it's working, I instantiated wall prefabs in every filled tile.

![image](https://github.com/user-attachments/assets/89d2b561-53fc-432b-a242-dc7447273b94)


Now when the game loads in a random noise grid is generated that the player can walk through. The fill percentage is customizable, as well as the height and width of the map.

![image](https://github.com/user-attachments/assets/e9deb680-67b3-4bbd-bb8e-23f20549c5e8)



# Week 7
This week I implemented the cellular automata process to make the random noise grid look more like a cave system.

![image](https://github.com/user-attachments/assets/cbb43092-e91f-40a1-bd1d-435318eb5208)



Added a spawn area in the center of the map during the cellular automata process so the player will never spawn in the walls.
![Image](https://github.com/user-attachments/assets/b0ee6254-300e-496f-b77e-b2c296334f17)



Added a border to the outside of the map so the player can't just walk off. I also centered the map during the instantiate process.

![Image](https://github.com/user-attachments/assets/27b01fd8-06e3-4c37-adfe-f39ef0c428d6)


# End of Sprint Review
I'm happy with the progress I made in this sprint and I think I'm ready to progress to the next stage where I implement a mining mechanic and generating ores.

One thing I do want to come back to in a future sprint is changing the border since it feels very abrupt right now. 
