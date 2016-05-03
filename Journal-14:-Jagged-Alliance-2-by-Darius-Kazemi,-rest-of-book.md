### READ: the rest of "Jagged Alliance 2" and finish the book, pg 83-123 ("Code..." + "Release and Beyond...")

- what did the JA2 coders use comments for? what did they say with them? 
- summarize the "greatest attack value" algorithm thought process in 1-2 sentences... what is the main question it is trying to answer, and how does it break it into smaller questions?
- what is a "data-driven" approach to game programming, and why is it used?
- what is "crunch" and how did it affect JA2's development?

***
add responses below
***

-Andrew
-The JA2 code, particularly with the AI section, used comments to remove the code leftover from a previous coder that worked, while keeping it there as a reference on how to alter it. There was also comments that explained how the specific system worked (computer AI), as the code would have been difficult to understand without guidance. The greatest attack value works like this- ignoring attacks that are ineffectual and attacks that are impossible, aim for a character that is feasible to hit or at least effect in some way. If there are multiple possible targets, aim for the target that has the best chance to hit, and if there are multiple targets with similar chances to hit, choose the one that is more dangerous. The algorithm aims to choose a target to strike at that will affect the player in a way that makes them have to adapt to a situation. It then breaks it down through a series of conditionals- Can I hit this target? Is this target even hittable? How are my chances compared to choosing this target? Which target is more dangerous between the two? According to Casey O'Donnell, the “data-driven” approach allows designers to tweak numbers and mechanics without having to involve engineers and development in the process. It's used today as a structure that allows designers and people without the engineering know-how to alter some of the structures of the game, so that engineers can focus on building new systems and code without having to help designers with their tasks. Crunch is a term in the industry used to describe the overtime work needed to get the game out on time. To the JA2 team, the crunch was very frustrating, and led them to file a list of complains to Ian Currie, the manager of the project.