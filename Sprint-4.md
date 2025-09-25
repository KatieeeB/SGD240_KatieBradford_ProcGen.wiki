This Sprint focuses finishing problems / unfinished aspects from sprint 3.



1. multiple ores.
<img width="592" height="311" alt="Screenshot 2025-09-25 200345" src="https://github.com/user-attachments/assets/74328374-da73-49e2-9b33-b6d643a81faf" />
<img width="642" height="106" alt="Screenshot 2025-09-25 200333" src="https://github.com/user-attachments/assets/e1a7d934-5289-4045-abe3-a3b6eee9d157" />
<img width="354" height="693" alt="Screenshot 2025-09-25 200407" src="https://github.com/user-attachments/assets/95398d4f-125e-442e-b6e3-16f3265460e6" />
<img width="1468" height="662" alt="Screenshot 2025-09-25 200449" src="https://github.com/user-attachments/assets/c7dff4e7-0200-4322-a5a3-12982514cee5" />

2. less ores out the edges of the map

next, fixing the problem of ores generating a lot on the outer walls. This issue is because of the cellular automata stage where the wall count goes up if its on the edge. This is great for generating the cave systems but not so great for the ores since I wouldn't want players to be drawn to the borders of the map.
<img width="915" height="729" alt="Screenshot 2025-09-25 202214" src="https://github.com/user-attachments/assets/75ab3538-5bed-4440-9b3c-988c900b721f" />


I first tried just making it so ores wouldnt be generated around that border but this definitely wasnt the fix.

<img width="814" height="105" alt="Screenshot 2025-09-25 202344" src="https://github.com/user-attachments/assets/7e428ee5-9767-4e0b-9dc4-4c8548e0ea80" />
<img width="1468" height="662" alt="Screenshot 2025-09-25 200449" src="https://github.com/user-attachments/assets/236a8d52-d729-4bbf-8ada-f766346458f8" />



<img width="846" height="764" alt="Screenshot 2025-09-25 202118" src="https://github.com/user-attachments/assets/5c085623-3c7e-4086-a0cc-e51234b69a05" />


Then, I instead changed the cellular automata for the ores so that when it checked the wall count, if the tile it was checking was outside the map it actually removed from the wall count instead of adding to it. This created a much better result with way less ores near the border.

<img width="1108" height="545" alt="Screenshot 2025-09-25 202705" src="https://github.com/user-attachments/assets/be7e895f-36a9-489d-bccc-5a759dbb632a" />

<img width="926" height="762" alt="Screenshot 2025-09-25 202311" src="https://github.com/user-attachments/assets/93f40b66-14ed-43a4-94e7-bf4506dd5a81" />


3. outskirts
Another thing I wanted to fix was the fact that the border feels so abrupt, I decided to implement an "outskirts" which is just a few layers of the cave walls to create a buffer before the player reaches the border.

(outskirtsWidth = 10)

<img width="1098" height="789" alt="Screenshot 2025-09-25 210834" src="https://github.com/user-attachments/assets/e593751b-5eb7-4bcd-9c72-03d30f3d548a" />


<img width="788" height="753" alt="Screenshot 2025-09-25 205951" src="https://github.com/user-attachments/assets/26258bf7-4552-4da6-a3e2-1e795e7c8b3c" />




