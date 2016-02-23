JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

100-ish words, sign your name

***
add journals below here
***

- Elijah
> In the case of 10Print the aesthetic was a large part of what made a “good” port. In the case of games, I would argue that one could change the underlying structure and perhaps even parts of the interface as long as the gameplay and usability were mimicked. Aesthetics would be nice as well. I feel that those three, gameplay, usability and aesthetics, directly affect our target audience.
> The Perl port of 10Print was quite interesting in the fact that there were Unicode characters (9585 and 9586) that would better approximate the original 10Print characters. Though there’s a lack in the elegance of the code, the elegance of the output is nearly recaptured.
> Esoteric programming languages are “weird languages” that can have their own aesthetic properties or break from the norm, implementing functions that other other programming languages lack.

- Erik
>In game development a good port is made in the same way a “good” translation is made between languages. A good game port or code port, will capture the core meaning behind the original code or game. In the example of a game made form a 10Print code (a maze runner game) the port would have to be solvable and run like a maze. The more complex the game the more complex the question of “good” becomes. 
>In the Applesoft  port had a large portion of the math needed to be changed as the characters used were now not programmed to the same values and had a greater distance between them the starting value was thus changed to 47 and the additive was changed so it would result in either 47 or 92.
>Esoteric languages in programming are odd languages that change the idea of input and output in coding. Creating systems that can take an input of a code to also output code.

- Olivia
> There are many qualities of games that need to be considered when porting - the interface, usability, gameplay, aesthetic design, and more. What makes a port “good” is debatable, but I believe the most important qualities to preserve include the core structure of the game, like it’s mechanics, gameplay and usability. I think aesthetics are important as well, since the visuals of a game alone can make it feel entirely different when changed. Like in translations, the core message must be understandable in any language. One of the changes made for the TRS-80 was the use of the ASCII characters 47 and 92 (like with the Apple II as well), but also the change from RND(1) to RND(0). This change had to be done because the TRS-80 attempted to make the RND function more intuitive by choosing a random number between 1 and the argument given, so RND(1) would only ever choose 1. RND(0), instead, chooses a floating point between 0 and 1. An esoteric programming language is another way of calling “weird languages”, which are used to test the limits of programming language design, creating their own aesthetics, organizing the code differently, and using functions and syntax that may not exist in other languages.

- Adam
> In order to make a successful port in game development, one has to keep in mind certain qualities. Some of the most important features that should be kept in a port are game feel, mechanics, and aesthetic. If these qualities are kept consistent with the original, then the port will be good since it will be able to capture what the original game had. 
> In the Apple II port of 10print, they changed the math functions of the code because the values were different. Now the random number has to be between 0 and 2 and then it has to multiply by 45 and add 47 in order to get the correct character to show up.
> An esoteric programming language is a language that is considered somewhat "weird" because people create them with their own aesthetic. This results in using unique syntax and coding styles so that it can appeal to the author and certain users.  

- Calvin
> A good port of any game has to maintain the same quality that the original game held. The more important features are game feel and usability. A good or bad port can be easily differentiated by how the UI has translated between machines. (Console to PC) 
> The Apple II port of 10print needed to use a random number between 0 and 2, and also had to multiply by 45 and 47 to port it properly, else incorrect characters would appear. 
> Esoteric programming languages are non-standard, and usually considered quirky and not as widely used. In general, people make these languages with a certain goal in mind of what they what the coding language to do not considered standard in the industry.

- Audrey
> 
A “good” port is one that remains faithful to the meaning and the interests of the original, especially if any changes are made to usability, interface, aesthetic, etc. to suit the new system. This does not necessarily mean trying to “improve” the core of the original, however. Like the Apple II, the TRS-80 Color Computer’s port of 10PRINT uses ASCII characters 47 and 92, in addition the changing of RND(1) to RND(0). This was done because RND(0) allows for a floating point between 0 and 1 to be chosen, as opposed to BASIC’s RND(1) which is less intuitive and non-random as it will only ever choose 1. An esoteric language, or “weird” language, is called so because they stray from the conventional programming styles and syntax in the name of exploring a new aesthetic and testing the limits of programming design.

- Andrew
>A good port should strive to stick to the fundamentals of the original program. The ports to different programs like the Apple, while fundamentally the same program, outputs a very different pattern than the original Commodore 64. In order to port 10Print to a different program, the authors needed to use different character numbers to represent the back and forward slashes of 10Print, as different languages have different numbers they use to represent characters. An esoteric programming language is a language that's not created with values of clarity and readability. They can have different syntax than other languages, and are more similar to newly created languages than actual code. 

- Noah
- There are many factors to consider when deciding if a port of a game is "good." I would say a good port maintains the integrity and feel of the original game, while tailoring specific elements to the new hardware. Sometimes console games are ported to the computer but don't take advantage of the ability to use a mouse, and so menus can be very clunky. The 10PRINT code had to be changed a bit to work with the Apple II. The ascii codes needed to make the / and \ are not adjacent, so some more creative math is required. The solution involves starting randomly with 0 or 1 then, through multiplication and addition, ending up at either 47 or 92. An esoteric programming language is a "weird," unconventional language designed for some purpose.

Bria
A good game port should maintain the original feel and aesthetics of the game. While small improvements can and should be made, the worst thing that a programmer can do is alter the game's aesthetics in a jarring way. The game's mechanics should be translated in a way that remains true to the feel of the game. For example, changing the way in which we navigate a menu from something that required a control pad and the press of a button to something that required a mouse is an awkward move because it drastically changes how the player experiences the menu. A good port should avoid incidences like this. 
One of the biggest issues came in figuring out how to port the mazes. The is a drastic change between each maze based on each port of the game. Because each program had it's own way of creating diagonal lines, each version of the game looked different, and in some cases, as with the Apple II port, it was not for the better. 
An esoteric program is one that someone has created for aesthetic purposes rather than actual functional reasons. These programs are generally considered to be pretty weird. 
