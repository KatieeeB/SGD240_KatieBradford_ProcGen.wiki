During this sprint, I will continue working on the ore generation, fixing some of the issues from sprint 3.
- Adding Multiple Ores
- Reducing Ores around the edge of the map
- Making the border less abrupt.

# Week 10


### Adding Multiple Ores.
Created a class for the ores with name, prefab, fill percentage, and number of cellular automata steps.

<img width="592" height="311" alt="Screenshot 2025-09-25 200345" src="https://github.com/user-attachments/assets/74328374-da73-49e2-9b33-b6d643a81faf" />

Added this to the procedural generation script

<img width="642" height="106" alt="Screenshot 2025-09-25 200333" src="https://github.com/user-attachments/assets/e1a7d934-5289-4045-abe3-a3b6eee9d157" />

This can be seen in the inspector.

<img width="354" height="693" alt="Screenshot 2025-09-25 200407" src="https://github.com/user-attachments/assets/95398d4f-125e-442e-b6e3-16f3265460e6" />

Now, in the GenerateOres function, it goes through the process for each ore. 
<img width="1468" height="662" alt="Screenshot 2025-09-25 200449" src="https://github.com/user-attachments/assets/c7dff4e7-0200-4322-a5a3-12982514cee5" />

### Reducing Ores around the edges of the map
Next, I fixed the problem of ores generating a lot on the outer walls. This issue is because of the cellular automata stage where the wall count goes up if its on the edge of the grid. This is great for generating the cave systems but not so great for the ores, especially since it would draw players to the borders of the map.

<img width="915" height="729" alt="Screenshot 2025-09-25 202214" src="https://github.com/user-attachments/assets/75ab3538-5bed-4440-9b3c-988c900b721f" />


I first tried a quick fix of stopping ores from being generated on that outer layer. This definitely didn't work though, still looking just as awkward.

<img width="814" height="105" alt="Screenshot 2025-09-25 202344" src="https://github.com/user-attachments/assets/7e428ee5-9767-4e0b-9dc4-4c8548e0ea80" />


<img width="846" height="764" alt="Screenshot 2025-09-25 202118" src="https://github.com/user-attachments/assets/5c085623-3c7e-4086-a0cc-e51234b69a05" />


***

Then, I instead changed the cellular automata algorithm for the ores. Now, when checking the wall count, if the tile it checked was outside of the map it would actually remove from the wall count rather then adding to it. 

<img width="1108" height="545" alt="Screenshot 2025-09-25 202705" src="https://github.com/user-attachments/assets/be7e895f-36a9-489d-bccc-5a759dbb632a" />

This created a much better result with way less ore on the edges of the map, but still providing a few natural ore veins.

<img width="926" height="762" alt="Screenshot 2025-09-25 202311" src="https://github.com/user-attachments/assets/93f40b66-14ed-43a4-94e7-bf4506dd5a81" />


### Outskirts
Another thing I wanted to fix was the abrupt border, I decided to implement an "outskirts" which is just a few layers of the cave walls to create a buffer before the player reaches the border.


<img width="1098" height="789" alt="Screenshot 2025-09-25 210834" src="https://github.com/user-attachments/assets/e593751b-5eb7-4bcd-9c72-03d30f3d548a" />


<img width="788" height="753" alt="Screenshot 2025-09-25 205951" src="https://github.com/user-attachments/assets/26258bf7-4552-4da6-a3e2-1e795e7c8b3c" />




