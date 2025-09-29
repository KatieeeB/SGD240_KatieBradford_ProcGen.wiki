During this sprint, I will continue working on the ore generation, fixing some of the issues from sprint 3:
- Adding Multiple Ores
- Reducing Ores around the edge of the map
- Making the border less abrupt.

# Week 10


### Adding Multiple Ores.
Created a class for the ores with name, prefab, fill percentage, and number of cellular automata steps.

![image](https://github.com/user-attachments/assets/74328374-da73-49e2-9b33-b6d643a81faf)

Added this to the procedural generation script

![image](https://github.com/user-attachments/assets/e1a7d934-5289-4045-abe3-a3b6eee9d157)

This can be seen in the inspector.

![image](https://github.com/user-attachments/assets/95398d4f-125e-442e-b6e3-16f3265460e6)

Now, in the GenerateOres function, it goes through the process for each ore. 

![image](https://github.com/user-attachments/assets/c7dff4e7-0200-4322-a5a3-12982514cee5)


### Reducing Ores around the edges of the map
Next, I fixed the problem of ores generating a lot on the outer walls. This issue is because of the cellular automata stage where the wall count goes up if its on the edge of the grid. This is great for generating the cave systems but not so great for the ores, especially since it would draw players to the borders of the map.

![image](https://github.com/user-attachments/assets/75ab3538-5bed-4440-9b3c-988c900b721f)


I first tried a quick fix of stopping ores from being generated on that outer layer. This definitely didn't work though, still looking just as awkward.

![image](https://github.com/user-attachments/assets/7e428ee5-9767-4e0b-9dc4-4c8548e0ea80)


![image](https://github.com/user-attachments/assets/5c085623-3c7e-4086-a0cc-e51234b69a05)


***

Then, I instead changed the cellular automata algorithm for the ores. Now, when checking the wall count, if the tile it checked was outside of the map it would actually remove from the wall count rather then adding to it. 

![image](https://github.com/user-attachments/assets/be7e895f-36a9-489d-bccc-5a759dbb632a)

This created a much better result with way less ore on the edges of the map, but still providing a few natural ore veins.

![image](https://github.com/user-attachments/assets/93f40b66-14ed-43a4-94e7-bf4506dd5a81)

### Outskirts
Another thing I wanted to fix was the abrupt border, I decided to implement an "outskirts" which is just a few layers of the cave walls to create a buffer before the player reaches the border.

![image](https://github.com/user-attachments/assets/e593751b-5eb7-4bcd-9c72-03d30f3d548a)

![image](https://github.com/user-attachments/assets/26258bf7-4552-4da6-a3e2-1e795e7c8b3c)


### Cleaning up the Script
As my procedural generation script gets bigger, it has become a little hard to work in it. So, I decided to clean up the script a little.
First, one clear problem was that I had used two separate CellularAutomata and GetNeighbouringWallCount functions for generating the ores and cave walls. Since it's nearly the same logic, there is no need for this. The main issue was that the neighbouring wall count algorithms changed slightly so that the ores wouldn't spawn in clusters around the edge of the map.

To fix this, I added a bool condition for the out of bounds rule.

![image](https://github.com/user-attachments/assets/b5ee4b33-402f-4b32-b34e-134264bd5a16)

![image](https://github.com/user-attachments/assets/10936adc-de52-416d-8a92-e0f63de72bd0)

![image](https://github.com/user-attachments/assets/8712b5b0-638b-402c-ba6d-1ed417ade180)

I also made the script easier to navigate by adding regions, allowing me to collapse and organize sections of code.

![image](https://github.com/user-attachments/assets/3a22cdd4-6315-4653-bd0d-8d23dae8e07d)


