# JOURNAL 7: midterm deliverables

do ALL THREE (3) STEPS

## step 1 - link me to midterm project WebGL player, link to midterm project github repo

## step 2 - release your game, over facebook or e-mail it to your parents or whatever you like, just SOMEONE outside of this class and/or department

## step 3 - write your post-partum

in software development, it is common to write a "postmortem" -- a report on the project after you finish it, and it is "dead" ("mortem")... but in games, releasing your project is actually just the first step, so really the development process is more like pregnancy and giving birth to something -- so our reports will be called "post-partums"

write 300 words TOTAL that TELL THE STORY OF YOUR GAME

### paragraph 1: description of your game
- who is the player? what happens in it, how it ends

### paragraph 2: the story of its development
- talk about what your initial concept was, did it change? what difficulties did you face? how did you solve them, or did you never solve them? what design decisions did you make?

### paragraph 3: audience reception and reactions
- who played this game? how did they respond to it?


***
# add your deliverables (links + postpartum) below, DO NOT FORGET YOUR NAME!
***
  Adam
- Game: https://ayl.itch.io/the-great-move
- Github: https://github.com/AdamYLiang/adamsmovinggame
- Postpartum: https://docs.google.com/document/d/15WPl3LdqJdD_wT70NS5qqcDDvEALF2zORQ9Ab3AjWCA/pub
   
- Elijah
- https://eveningcicada.itch.io/lets-skate
- https://github.com/eveningcicada/MidtermProject

> For my midterm, I created the game, “Let’s Skate.” Let’s Skate is a roller blading simulation game that focuses mainly on the aspect of shifting one’s weight when skating. The goal of the game is to circle the perimeter of the skate park without bailing (falling).
Initially when I created the game, I knew I wanted to create something that focused on roller blading. Robert Yang (my professor) mentioned something about hating ice-skating and that made me think about how much I enjoy both roller blading and ice-skating. From there I started thinking about some of the most important aspects of roller blading, which is shifting your weight. Starting off, I knew my concept was solid, and I had initially thought I might’ve “under-scoped.” There were a number of hurdles, however, but they were overcome with a little bit of research.
One of the main hurdles in the game was the bailing mechanic. Once I had figured out the movement, I had to figure out the parameters that would cause the player to bail. The simple answer to this was to map forward movement and “weight-shifting” to the same button, the result was that if you held the button down too long you would rotate further in that direction. After the rotation was figured out I needed to  disable some of the player constraints that prevented the avatar from falling over. With a little browsing of the Unity Docs I found that rigidbody constraints don’t work like normal Booleans (although they appear to be in the inspector), it was a tricky bit of code, but it was essential to my game – a “feature,” if you will.
I released the game on Facebook and had a number of people around the games department play the game. Many of my friends are familiar with gaming und understood that this was essentially a polished prototype, I had also emphasized that I was interested in how the mechanics felt. Many of the play-testers responded well to the reminiscent mechanics of QWOP built in. Two of the most helpful comments were to add a visual representation of distance, either through UI or actual game objects, and to edit the code so that players couldn’t hold down both movement keys to jettison across the level. All in all they responded well, and have jokingly requested for it to be put in the app store so they could play it for mobile… one day at time.

- Erik
- https://github.com/mopster2/GameDEV/commits/master
- https://mopster2.itch.io/midterm-beta

> My game is about one of the funniest and strangest experiences I have through the year, the times I go to visit my mom’s class at her elementary school. The game is going around to each student and hearing their strange or mundane questions and picking out the answer you most want to use. Development had three stages. First was the base programming and mechanics, setting up a system I enjoyed to allow for many questions and answers while allowing for minimal differences in code.  The second phase came with modeling and introducing new objects that forced changes to be made in the code to adapt to the non-unity original creations. Finally my least favorite stage was build cycling where I put out build to see their issues which were dominantly canvas and text based. Finally my release was well received by the class it was about. All the students had fun with the questions answers and responses, the wackier the better. They wanted more models in the game, and I wish I had been more comfortable with modeling to comply but at the late point in production that they saw it combined with my inexperience with modeling led to not many changes being made there. 


Olivia
- https://livicole.itch.io/wheres-my-phone (only playable in Mozilla Firefox)
- https://github.com/livicole/GameDevMidterm.git

> My game is about an event that happens all too often in my life - losing your phone in your messy room. In it, the player is receiving a phone call and must sift through the multitude of objects in her bedroom to find the phone before the ringing stops. The player wins if they find it before 30 seconds is up.
I didn’t stray far from my initial concept, which I am proud of since I tend to overscope and always have to change a million things. I knew I wanted to make a physics-based game about finding your phone in a messy room, and that’s exactly what I ended up with. Some of the difficulties I faced were getting the “pick up” mechanic to feel smooth, as well as modeling all the objects I wanted to fill the bedroom with. I’m not quite used to 3D modeling, so even simple objects tend to take me a long time. I tried to keep my scope small though, and made a list of a few simple shaped objects I would be able to model quickly and just changed the colors and sizes of each throughout the room, rather than creating dozens of various models. Getting the pick up mechanic to work properly didn’t take long with the help of my Professor (Robert Yang), who suggested some simple code tweaks. The biggest issue I had, however, was getting my game to play on webGL since there were many bugs in the application that were breaking my game. In the end I was unable to publish my game via webGL.
I sent my game to a few friends and family members and overall the feedback was great. While I ended up making some fine-tune adjustments to the amount of objects in the room and the timer amount based on feedback, everyone really enjoyed the chaos of the game, the ability to throw objects around and the aesthetic design of the room. Most played the game several times to see how often they could win.

Rick
- https://wai_wha.itch.io/only-party?secret=OBdi2ksigcYsQGL4XUDWkv5PuIs
- https://github.com/waiwha/ONLY-PARTY

> In ONLY PARTY, the player is me at a party. The only two things the player can do in the game are drink and not drink. By far, not drinking in the game is more interesting because it allows the player to soask up their surroundings and the mood of the scene. The game ends either when the player leaves the party or falls to the ground because they’ve drank too much. Initially, I knew I wanted to make a micro-game that was entirely about the mood, rather than the physical interaction. When the prompt for an autobiographical game was presented I knew almost immediately that I wanted to put the player in my head when I’m at parties, when that usually feels like the only thing I have control over. The concept hasn’t changed since its inception. The greatest difficulty I faced along the way would be disconnecting the logical side of my brain (since there was minimal programming involved) and putting nearly all of my effort into the right ~mood~. I wasn’t used to working this way in Unity, but I realized just how refreshing it felt after a while and submerged myself in this method of working. As far as the design of ONLY PARTY is concerned, I knew from the beginning that I wanted the people in the environment to be either silhouetted or fragmented in what the player saw – this choice was important to me because I wanted the crowd of people to feel more like a singular unit than a collection of individuals. Additionally, I decided that after returning to the title screen and reentering the game, the player would be in an empty room. I wanted there to be an added weight to the player’s decisions, whether they be leaving the party early or passing out. The party represents a singular moment in time expanded over the course of one playthrough, so it didn’t make sense to me that the player would be able to revisit the same place after leaving. Finally, I posted about the game on Facebook and received nothing but positive feedback from the one person that sent me a message with their thoughts (a game design student at DePaul) – he told me that he felt hypnotized by the atmosphere, which was the best thing I could’ve hoped to hear given the concept I originally came up with.  

Audrey
- https://avvids.itch.io/midterm
- https://github.com/avv236/gamedevwkmidterm

> This game is about the all too relatable struggle of prying yourself out of a toasty, cozy, cinnamon bun bed (particularly for school…). So many times I’ve sat up to turn off my alarm, only to instantly fall back into my pillows. With heavy eyelids and clumsy feet, slowly navigating my way out of my room is a familiar morning routine. Therefore, these are the three instances I’ve sort of compressed into the mini-games that make up my midterm. I chose to utilize key inputs and sequences as “quick time events” to echo the fumbling mess I associate waking up with. The game ends once you reach the room’s door, having fought of the evils of laziness as well as the warm caress of your bed. I hope that behind that door is a fantastic day.
I knew what my concept would be immediately (mashing buttons to sit up), but it didn’t have a mini-game form until I realized that 10 seconds of gameplay wasn’t that exciting. My problem conceptually was to find three distinct challenges that had similar mechanics to allow for some cohesion between them. My main issue was executing the code. I was able to figure out and plan the logic behind what I wanted to do, but things just got messy with a million if statements and the random arrow arrays. Then I learned about helper functions which streamlined a lot of my chaotic scripts.
Finally, I sent the game to my brothers. It was “cool.” One of them said that the Blinking game didn’t seem to match the other two, and that it wasn’t immediate knowledge as to when exactly the spacebar had to be pressed. I altered the text to hopefully solve that. The other liked how the cheery atmosphere contrasted with the darker start screen, and also suggested that there be more severe or noticeable punishments for not playing quickly enough.

Andrew
-https://github.com/cualiand/MallMidterm
-https://twillsky.itch.io/lost-in-a-mall

> In Lost In A Mall, the player finds themselves starting in an enclosed area, somewhat shaped like a mall. They need to talk to people for clues, and find their way toward their parents, whom they got separated from. While they explore the mall, the player will eventually notice everything getting bigger around them, and eventually they'll end up as small as a mouse. The player will still be able to explore though, and with either guidance or trial and error, they'll find their way to safety. 
The initial concept hadn't changed much from my first idea- I wanted to recreate the experience of being lost in a mall when I was little, and the growing terror with each minute that passed without any sign of people. I originally had many more people that would provide a larger crowd to move through, but playtesting it showed that a lot of people would spend too much time trying to talk to people. As a result, I lowered the amount of random mallgoers, but colored them so that people would notice and try to talk to them. In terms of developing the game, I focused on using mechanics that I had already learned, and tried to keep the game away from feature creep and using simple, but effective mechanics. One of these was the code for gradually shrinking the player- using it and tuning it was very simple. One idea that I scrapped was turning the timer into a real clock, like 5:45, but trying to code hours and minutes to roll over took too much time to test, so I just reworded the timer. Playtesting also gave me some good feedback on ways to guide the player, such as the exit signs, and using colored text to guide the player. In terms of playtesting, people generally enjoyed it- it was a simple variation on a theme we had done in class before, and the twist (shrinking the player) was really effective. A lot of people didn't even know they were shrinking until the game text hinted at it, which was exactly the effect I wanted. I also sent the game to some of my family, and my parents really enjoyed it, even remembering the specific incident that the game was based off of. My brother suggested using different sounds for succeeding and failing to talk to people, a feature I didn't quite get to. My parents also had trouble using the WASD keys to move around for a bit because of the way it worked, but my brother eventually taught them how to maneuver around.

Calvin
> https://github.com/CalvinSoHK/SnowboardProject

> https://vocalsin.itch.io/snowboard-adventure?secret=X2KMva7jpTGItd6Dkke5dTtt9pQ

> 	In Snowboard Adventure, you get to play the role of a rude boy who hates all those incompetent skiers on the slope. The goal of the game is to reach the bottom of the slope getting as many points as they can by running into those red kids as well as bouncing off of rocks. The game ends when you finish your run of the slope, at the bottom.
This is based loosely off of my experience when I was initially learning to snowboard, and all the kids on the slope who were struggling to learn to ski. I wasn’t adept enough to feel comfortable with the kids on the slope and hitting the kids would have made my life much easier. I initially wanted to avoid any sort of jumping mechanics since it seemed to be very difficult to implement, but then I felt that just going down a slope hitting kids felt a little empty, and added in the rocks and jumping for more variety. Creating the carving motion one does in the side of a slope was very difficult, and if possible I would have liked to work on it more to get it to feel much better. In the end, it feels okay, but sometimes it definitely feels a bit off, like when it slides a bit too much.
I had some of my friends from high school play the game, and many expressed confusion about which direction to go, especially when they accidentally spun themselves into facing uphill. Many of them found the kids a little ridiculous but that was what I wanted. I fixed the directional issue by adding text at the top, warning the player if they were attempting to go uphill instead of downhill.

Mike
- Itch.io - https://mp3997.itch.io/spoon-theory
- Github Repo - https://github.com/michael21115/SpoonTheory_Spring2016IntGameDevMidterm
- Post-partum - https://www.dropbox.com/s/rfp4i4pis0oi8xw/Postpartum_SpoonTheory.odt?dl=0

Noah
- https://nsalaway.itch.io/coo
- https://github.com/nsalaway/MidtermCookingGame
- My game is a cooking game where, in order to win, the player must put each of the given recipe’s required ingredients in the pot. There are invalid ingredients and objects in the kitchen that are rejected by the pot, or can be thrown over the wall into a neighbor’s kitchen.
The game pretty much panned out as expected, but almost all of the “extra” features were not able to be added due to time constraints. Some of these features included: chopping ingredients, pouring pasta/liquid out of their respective containers, changing background music on a radio, variable recipes to complete. Most of my time went into modeling objects in Maya. Unfortunately I am not very experienced with Maya so each object took quite a while to model and, thus, I wasn’t able to model as many objects as I initially intended. Most of the time spent coding went into making the object picking up/dropping mechanic feel good. At first, while it worked, it was extremely messy and objects spastically rotated and flew in random directions when released. Finally, I added sound effects. I added a bubbling sound for correct ingredients, and I had a friend make some disgusted noises for incorrect ingredients. Additionally, since I have an open kitchen model, I decided to add some sound effects for when objects are thrown over the walls.
	I conducted in-person playtesting with a small group of people, most of whom had no or minimal experience with WASD movement and mouse-look. Even so, everyone enjoyed the game. Some people went straight for the ingredients and made the recipe right away. Others goofed around in the kitchen throwing random objects into the pot and throwing a barrage of strawberries over the wall. Overall, everyone had a great time fooling around with the physics and objects in the scene.

Joel
- https://joelforr.itch.io/catch-the-bus
- In Chase the Bus the player wakes up one morning late for school and must catch the bus in order to get to school on time. In the game the player can tail the bus from behind and try to get ahead of it or roam around and try to find the bus-stop hidden somewhere within the city. If the player reaches the bus stop before the bus gets there they win and if the bus reaches the stop before the player the bus drives off since there's no one at the stop and the player loses.
When were told we had to do an autobiographical game I didn't really have any experiences that I could translate into interesting games so I ended up settling for chasing a bus to get to school on time. As far as design went I didn't really come across a lot of problems. I'd say that the most difficult part of designing the game was making the models, since i'm not all that familiar with Maya. But with some help from Elijah I was able to make some decent quality geometric models. A issue that I came across that I wasn't able to solve involved the release of the game to itch.io. The lighting/color in the game didn't reflect what was in the Unity editor/game tabs and when the cursor stops hovering over the game screen in itch you lose the ability to turn.
I play tested with my friends from high-school. They all gave good feedback aside from the camera issue with itch. They said it was pretty cool for a small project. For the controls, they said controls felt really smooth aside from the jumping, which was a little floaty. Most of them tried to run rather than chase it to the stop, showing me that I could've done a better job explaining the objective. They liked the models and enjoyed playing the game overall. 


Bria

-https://b1995s.itch.io/midterm-project

-https://github.com/bs2610/MidtermRepos

Birthday Party Breakout is a game about escaping a birthday party before it's too late. Originally, it began as a game about my experiences growing up in an apartment complex and being the brattiest kid around. It was to be a game about throwing things at other kids in order to make them play with you, or else knocking them down without a care. This slowly changed as I introduced the actual characters to a space that was much too big and vast. At the same time, concealing the open horizon became a sort of obsession, as it became distracting and, in my opinion, took the player out of the experience. 
The decision to change this to a game about escaping a lame birthday party was a solution to the space issue. I wanted a sort of crowded and tense space that things could be bounced off of. Sadly, even the mechanic of throwing things became less and less apart of the game as the physics continued to behave much like the belligerent protagonist. I left the ability to throw the ball in there, but in most play tests told people to simply walk up and "hand" the object to the player. The character models, which I hand a lot of fun creating, also seemed to lend themselves to a strange and hyper colored reality.  
It was pointed out that the movement was particularly strange, as the movements were constrained by the x and z values rather than changing with the player's perspective. I changed it so that the player could rotate and move, with the mouse helping the player look up and down. This was the most ideal solution I could come with, but problems still came when the player moved looked around too much with the mouse and had to recenter themselves, or else what the player saw and how they moved became completely disjointed. 
I playtested it with my fourteen year old brother, mostly because this is so far removed from the world of triple A first shooters and sports games he so holds near and dear. He geeked at the over dramatic music, and was the one who first suggested that using a timer and having the player beat the clock might be the best way to solve my physics issue (I no longer had the time to test out the physics). He and my mother both liked the visuals, but agreed that the movements were a bit weird. They also both agreed that the idea was "cute." 