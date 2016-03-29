### first, google "The Witness game", and watch a video / or read a preview of this game, if you've never heard of it

### next, read Working on the Witness pt. 7 by Casey Muratori http://mollyrocket.com/casey/stream_0015.html

- Why does Muratori call it "The Nebraska Problem"?
- What do you think Muratori's AAA job title would be? (see week 1 reading, "The Door Problem")
- In the end, what implementation does Muratori use, and why?
- In your opinion, did Muratori spend too much time on this problem, or the right amount of time? Why?

***
add responses below here
***

- Audrey
- The Nebraska Problem was named from the state’s plentiful corn fields, in particular the visual regularity/irregularity of the crops and its spread.  His challenge was to create a pattern for the distribution of grass so that the plane appears “full” with no obvious breaks or line gaps. At the same time, he needed to optimize the amount of grass in order to reduce unnecessary rendering. Muratori is primarily a programmer, and from what I’ve read I think that in some way his AAA title could be Core Engine Programmer (focus on optimization) or even Environment Artist.  His end approach was a staggered curved hexagonal packing method in order to give the grass spread an illusion of fullness. Essentially, he distributed the grass along a hexagonal pattern and rotated the axes of the next set.  Every third ring, he created an offset in the radius in order to create some “randomness” in the design. I think that Muratori spent the right amount of time on this problem, disregarding arbitrary production deadlines. He had a question (maybe not an imperative one), and ultimately he found an answer.  That’s successful enough to me. However, he didn’t meet his Wednesday dead line so I guess this also wasn’t useful at that exact moment… 

- Adam
- Muratori calls it the Nebraska problem because the grass distribution resembled cornfield rows that he saw when he was driving through Nebraska. As for his AAA title, it would most likely be either Core Engine Programmer since he is in charge of optimizing code and exploring the pros and cons of different implementations of different pieces of code. His final implementation was the staggered concentric intersection case which was derived from his earlier hexagonal packing. The important changes he made were that he rotated the axis of the packing and then staggered every third concentric circle. This ended up in a dense packing that solved the Nebraska problem. In the end, Murator spent the right amount of time doing this piece of code since he was determined to fix it, but he knew the importance of taking breaks and seeking help. Instead of pulling all nighters to try and fix the problem, he’s able to give the right amount of attention to the problem without having it take over all of his time. 

    
        
               