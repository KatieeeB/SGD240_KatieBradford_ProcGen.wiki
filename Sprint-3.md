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



