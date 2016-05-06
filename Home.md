### STUDENTS: DO NOT EDIT THIS PART OF THE PAGE

"DAILY STANDUP"
- 1) say what you were expected to do
- 2) say what you actually did
- 3) say what you are going to do next
- 4) say if anything is blocking you from doing that

<!--
### JOIN THE CLASS SLACK: https://spring2016-nyugamedev.slack.com

### HOW TO EXPORT WEBGL AND TURN IN HOMEWORK
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire folder that Unity produces..... on Windows, right-click on folder and select "Send To >> Compressed Folder"; on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works, then copy the "Secret Link" at the top and paste it into the wiki for homework
-->
***
STUDENTS: OK TO EDIT BELOW HERE, BUT DO NOT DELETE YOUR CLASSMATES' HOMEWORK
***

# FINAL PROJECT DELIVERABLE

### final deliverables due 5/12; submit via Slack channel or Slack message
- an itch.io page (with 1 screenshot + 1 paragraph text description + WebGL or Windows-OSX standalone builds)
- group documentation (300 words, development story... **WRITE THIS TOGETHER**, it'll take like 15 minutes, do not just delegate this to one person because then it's just 1 person's perspective)
- individual documentation (one example of each -- asset task, code task, design task -- describe it enough to make it sound like you know what you're talking about) + opt-in to feedback if you want

### individual documentation in detail:
- (a) "asset" task (Maya modeling, sound, etc.)
- (b) "code" task (code something in C#)
- (c) "design" task (did you tune a number? design a game behavior or system? build a level?)
- (d) tell me if you want feedback; if you don't say anything, I will assume no

***

# WEEK 14, due 5/3

### JOURNAL 14: https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-14:-Jagged-Alliance-2-by-Darius-Kazemi,-rest-of-book

### LAST DAY OF CLASS IS 5/5

### final deliverables due a week after that (5/12)
- an itch.io page (with 1 screenshot + 1 paragraph text description + Windows / OSX standalone builds)
- group documentation (300 words, development story) + individual documentation (asset task, code task, design task)

### be ready to playtest on 5/3

***

***

# WEEK 13, due 4/26:

### NO CLASS ON THURSDAY 4/21

### READINGS ARE AN IMPORTANT PART OF THIS CLASS. DO THEM.

### JOURNAL 13: JA2 p. 47-82 https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-13:-Jagged-Alliance-2-by-Darius-Kazemi,-p-47-82

### DEVELOP: be ready to playtest an integrated group prototype on Tuesday 4/26

***

***

# WEEK 12, due 4/19:

### NO CLASS ON THURSDAY 4/21

### JOURNAL 12: Jagged Alliance 2 by Darius Kazemi, p 1-46 https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-12:-Jagged-Alliance-2-by-Darius-Kazemi,-pg-1-46

### DEVELOP: work on your game, begin INTEGRATING your game systems... YOU ONLY HAVE 3 MORE WEEKS IN THE SEMESTER!

***
***

# WEEK 11, due 4/12:

### JOURNAL 11: "What Do Prototypes Prototype" https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-11:-What-do-prototypes-prototype%3F

### REMEMBER: work in separate scene files!!!

### DEVELOP: individually, each group member develops a separate system prototype for your game
- do NOT do Maya work unless you got approval from Robert
- commit and push your branch progress to github (and submit a pull request to merge it into master, if you're feeling confident)
- be ready to show your progress on Tuesday

***

## FINAL PROJECT:
- make a game in a group
- procedural, interesting to watch, "public"
- can be singleplayer, multiplayer, asymmetrical, partly analog, whatever

### in addition, the following things are banned: 
- BANNED: Unity Terrain Tool, any code from Unity Standard Asset packages
- BANNED: OKGo, licensed IPs, zombies, sci-fi, fantasy, comic books, military

### TUESDAY DISCUSSION:
1) exchange e-mail addresses, make a Slack channel for your group
2) what kind of games are you interested in making?

- do NOT do anything in Unity until Thursday, when we setup your group repo
- in general, just chill a bit and talk / think it through first

<pre>
TEAM AJAR			TEAM BONE			TEAM MACE
Adam				Bria				Michael
Joel				Olivia				Andrew
Audrey				Noah				Calvin
Rick				Erik				Elijah
</pre>

# WEEK 10, due April 5

## journal: research your assigned game, report back on it https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-10:-finals-project,-play-research

## develop: PROCEDURAL CAT/MOUSE (basically, combine the last 2 weeks projects)

- EXAMPLE: https://q_dork.itch.io/evil-bananas-part-2
- let us left-click to instantiate a cat at cursor position, right-click to instantiate a rat
- any cat should detect any mouse, any mouse should detect any cat
- procedurally generate some or all of the maze layout (how? you could randomly instantiate walls; you could make a "WallMaker", etc. )

### suggested workflow:

1) make sure you finished last week's cat/mouse project... if you had problems, [take my Cat.cs / Mouse.cs / Movement.cs scripts and use them as a base](https://gist.github.com/radiatoryang/b01637f7efbc5e2871a218fc13b68896)

2) try to do the cat / rat upgrades first, which will be the hardest part of this

- make a "GameManager" script, have it keep "public static" lists of cats and rats
- change the Cat.cs to check every mouse in the GameManager's list of mouses (hint: use for() to check through the list of mice)
- change the Mouse.cs to check every cat in the GameManager's list of cats (hint: add an "OnDestroy" function that will remove the mouse from the list of mice http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnDestroy.html)
- add cursor-based raycasting to the GameManager... left-click should instantiate a cat AND add cat to the list of cats, etc.
- remember that "static" variables do not reset on level change; in GameManager Start(), make sure to Clear() both public static lists of cats / mice

3) build a big empty room with 4 walls; re-purpose the "FloorMaker" script from before into a "WallMaker" script, tune it for shorter runs, tune it to randomly leave gaps in the walls, etc.

***
add links to procedural cat/mouse WebGL sims
***

- Noah
https://nsalaway.itch.io/cat-and-mouse?secret=DO61xe1Rh8czAhEfAHl1sftMwrA
https://github.com/nsalaway/CatAndMouse

- Calvin
- https://vocalsin.itch.io/procedural-cat-and-mouse-maze?secret=TwKqUpsToOYwRnitfb8zI2y1pUc
- https://github.com/CalvinSoHK/ProcCatMouse

Audrey
- https://avvids.itch.io/procedural
- https://github.com/avv236/AISIMULATIONHW/tree/master/AISIMULATIONHW
    
Elijah
- https://eveningcicada.itch.io/proccatmouse
- https://github.com/eveningcicada/ProcCatMouse

Mike
- https://mp3997.itch.io/zombie-outbreak
- https://github.com/michael21115/Spring2016_IntermediateGameDev_ZombieProcGen

Erik
- https://github.com/mopster2/InterDev-ProceduralCatMouse
- https://mopster2.itch.io/ai-rat-chase

Adam
- https://ayl.itch.io/tgrpge-interactive-edition?secret=U4wbcpff2fJZYUj8RvwMEpiNQ1s
- https://github.com/AdamYLiang/rpgmazeprocgen

Andrew
- https://twillsky.itch.io/mouseandcheesesim?secret=h4lKprt94288Kmk213dXUb11lo
- https://github.com/cualiand/RaycastingRedux

Bria 
- https://b1995s.itch.io/xxxmaze?secret=H8Vt8NVbzc3Fs5hdvNX7cqPOME
- https://github.com/bs2610/Maze.git

Olivia (buggy as $*!#)
- https://livicole.itch.io/ai-mazegen?secret=GfrOJfdKyzUpdtQwqGczSvKJVs
- https://github.com/livicole/AIMazeGen.git

# WEEK 8/9: "AI SIMULATION" TECH DEMO, due Mar 29

## journal: The Nebraska Problem https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-08:-the-Nebraska-Problem

## lab: AI simulation https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/intro-to-AI-sim,-week-8

### lab example from previous semester: https://q_dork.itch.io/the-banana-killer

***
add links to WebGL players and GitHub repos below
***

Olivia:
- https://github.com/livicole/AIsimulation.git
- https://livicole.itch.io/ai-simulation     

Elijah:
- https://eveningcicada.itch.io/big-hero-ai
- https://github.com/eveningcicada/RayCasting
     
Calvin: 
- https://vocalsin.itch.io/ufo-chase?secret=inwsg8AxIo1L9SP5yrQVUVBIgI
- https://github.com/CalvinSoHK/CatAndMouse

Adam:
- https://ayl.itch.io/the-greatest-rpg-ever?secret=SJzQyu8fqziJy3UBfppG66PApM
- https://github.com/AdamYLiang/AIMazeSimulation

Bria:
- https://github.com/bs2610/Maze-Repos.git
- https://b1995s.itch.io/maze?secret=tOXdiyHxE7hWa9gdV6GEEePo5WQ

Erik:
- https://github.com/mopster2/GameDEV
- https://mopster2.itch.io/kill-the-aphid-simulator

Noah
- https://github.com/nsalaway/CatAndMouse
- https://nsalaway.itch.io/cat-and-mouse?secret=DO61xe1Rh8czAhEfAHl1sftMwrA

Mike:
- https://mp3997.itch.io/cat-vs-mouse
- https://github.com/michael21115/Spring2016_IntermediateGameDev_CatAndMouse

Rick:
- https://wai_wha.itch.io/copsnrobbers

Joel:
- https://joelforr.itch.io/spirit-eater-ai
- https://github.com/Joelforr/GameDev_Spring2016/tree/master/GameDev_Assignment08_Maze

Audrey:
- https://avvids.itch.io/ai-simulation
- https://github.com/avv236/AISIMULATIONHW

Andrew
-https://twillsky.itch.io/raycasting-redux?secret=5JJQ0hnetQXkwd7Kody9gMaT7Q
-https://github.com/cualiand/RaycastingRedux

***

# WEEK 7: MIDTERM DELIVERABLE, DO THE PROC GEN TECH DEMO LAB

## deliverable due March 15, TURN IN MIDTERMS HERE https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-07:-midterm-deliverables

## proc gen lab due March 22: https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/intro-to-proc-gen-lab,-week-7

***
add links to WebGL proc gen tech demos + GitHub repos below
***

Olivia
- https://livicole.itch.io/procgentest

Noah
- https://nsalaway.itch.io/procgen?secret=mziIHW02XscjNznznbsQRdPls

Calvin
- https://vocalsin.itch.io/procedural-generation-project?secret=9dPlcF60McqkkmzAf1hMcvcOcAY
- https://github.com/CalvinSoHK/ProcGenProject

Elijah
- https://eveningcicada.itch.io/traintrack-gen
- https://github.com/eveningcicada/ProceduralGeneration

Adam
- https://ayl.itch.io/proc-gen-lab?secret=4FSPAoBqJ5ttgCmpHReRZD5v38E
- https://github.com/AdamYLiang/procGenDemo

Audrey
- https://avvids.itch.io/spookygen
- https://github.com/avv236/WK7PROCGEN

Andrew
- https://twillsky.itch.io/proceduralgenredux?secret=iY3XaBLPzrWDDsrZX2vvq2nFGA
- https://github.com/cualiand/ProcGenRedux

Mike
- https://mp3997.itch.io/dungeon-builder-9000?secret=VcU1jGr6IbvDA4cEc8dDDUIaTVQ
- https://github.com/michael21115/DungeonGenerator9000

Rick
- https://wai_wha.itch.io/lines

Erik
- https://mopster2.itch.io/procedural-map

Joel
- https://joelforr.itch.io/checkeredgenerator

Bria
-https://b1995s.itch.io/procgen?secret=Hdu2ZkrCsLU27BvNyWMZU5lw 
-https://github.com/bs2610/ProcGen.git

***

# WEEK 6: FINISH MIDTERM PROJECT
### tuesday, 3/8: have an "Alpha" of your game to playtest ("alpha" = playable "technically-complete", buggy)
### thursday, 3/10: short presentation / demo, last day before spring break
### tuesday, 3/15: midterm project deliverable due

## deliverable: due March 15
- WebGL player (publicly accessible)
- GitHub repo
- "public release": share to Facebook, send it to your friends / family, make Frank Lantz play it
- 3 paragraph writeup: (1) description of your game, (2) development story / log / process, (3) how your public debut playtest went


***
***

# WEEK 5: START MIDTERM PROJECT

### goal: have something to test in Unity! first prototype due on Feb 1
- player input should be working
- you should attempt to prototype/code your "unique mechanic / interaction"... what problems are you having?
- do some work in Maya

### midterm: make a short small autobiographical game
- going in the subway, childhood, etc. (SCHOOL-APPROPRIATE)
- do NOT pull all-nighters do this, you should sleep, crunch is bad and crunch is avoidable

### midterm technical requirements:
- 2-5 minutes long at most
- no terrain tool, terrain tool is banned
- character-based (first person or third person)
- you must model at least 1 character and 1 environment/gameobject/powerup in Maya (no character animation)
- code at least 1 "mechanic" other than walking (picking things up, throwing things, pressing buttons)
- project folder must be on GitHub

### deliverable: due the Monday of spring break (march 14)
- WebGL player (publicly accessible)
- GitHub repo
- "public release": share to Facebook, send it to your friends / family, make Frank Lantz play it
- 3 paragraph writeup: (1) description of your game, (2) development story / log / process, (3) how your public debut playtest went

***
add links to midterm prototype WebGL players and GitHub repos below
***

Elijah
> https://eveningcicada.itch.io/lets-skate-test
>
> https://github.com/eveningcicada/MidtermProject  


Erik
>https://mopster2.itch.io/midtermprototype
>
> https://github.com/mopster2/GameDEV 


Noah
> https://nsalaway.itch.io/cooking-game?secret=sDH7CYJFfd5FdmNKSMqDlqvcKe4
>
> https://github.com/nsalaway/MidtermCookingGame

Calvin
> https://vocalsin.itch.io/snowboard-prototype?secret=XAmWQGPtybZ0Tkwstvo3bnUo
> https://github.com/CalvinSoHK/SnowboardProject

Audrey
> https://avvids.itch.io/midterm?secret=Iv5EEtom5jpy2Onw3a7oqI8Oo
>
> https://github.com/avv236/gamedevwkmidterm

Adam
> https://ayl.itch.io/moving-game-prototype?secret=rDRDZmC4nkEZcE1zNeC5aqhc6vM
>
> https://github.com/AdamYLiang/adamsmovinggame

Olivia
> https://livicole.itch.io/midtermproto
>
> https://github.com/livicole/GameDevMidterm.git
    
Bria

https://github.com/bs2610/MidtermSoFar.git

https://b1995s.itch.io/midterm-progress?secret=aQTATiihfUiz7vVI0KvlXgMZKVM

Rick
> https://wai_wha.itch.io/only-party?secret=OBdi2ksigcYsQGL4XUDWkv5PuIs
> 
> https://github.com/waiwha/ONLY-PARTY

***

***

# week 4 homework / lab: (due Feb 23)

### LEARN 2 GIT: use SourceTree to put your project folder on GitHub (we will learn how to do this in lab) https://www.sourcetreeapp.com/

### read 10PRINT ch. 25, do the journal (https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-04:-10PRINT-ch.-25)

### develop: make a Rube Goldberg machine
- at least 7 phases / stages (20 dominos != 20 stages... 20 dominos = 1 stage, a ball on a ramp = 1 stage, etc.)
- you need to model at least 2 objects in Maya and physically simulate them with Mesh Colliders (e.g. ramp, gears, cup) http://docs.unity3d.com/Manual/class-MeshCollider.html
- let us press [SPACE] to trigger the machine (you'll need to use code; maybe it moves a door out of the way, or disable a platform to let a ball drop down, etc.)
- no default Unity colors
- camera: can be stationary and zoomed out to see the whole thing, or parented to a physics object (build a ramp / track for the camera to follow?...)
- add school appropriate music (Ok Go is banned)

***
add links to rube goldbergs WebGL players *AND* your GitHub repo below
***

- Elijah
- https://eveningcicada.itch.io/week04-rube-goldberg-machine
- https://github.com/eveningcicada/RubeGoldberg_Project

- Audrey
- https://avvids.itch.io/rube-goldberg-machine
- https://github.com/avv236/gamedevwk4

- Olivia
- https://livicole.itch.io/goldbergmachine
- https://github.com/livicole/GameDevWeek4.git

- Noah
- https://nsalaway.itch.io/rube-goldberg?secret=umkC9rXw9O5YkXbbGslLPfwmk
- https://github.com/nsalaway/NS-Rube-Goldberg

- Erik 

-https://mopster2.itch.io/rube-goldy-machine 

-https://github.com/mopster2/GameDEV/ 

- Calvin
- https://vocalsin.itch.io/rube-goldberg-machine?secret=o8WiJMCc2Q1RisnLlrdAxFmg00
- https://github.com/CalvinSoHK/RubeGoldberg

- Adam
- https://ayl.itch.io/rube-goldberg-alpha?secret=1QylE6R0uALT6yaDP5aTauMdT0
- https://github.com/AdamYLiang/intermediateGD_HW4

- Joel
- https://joelforr.itch.io/simple-hole-in-one
- https://github.com/Joelforr/GameDev_Week04

- Andrew (bugged build)
- https://twillsky.itch.io/rube-goldberg-redux?secret=syRxRFdtKMPegzL4bpmSXspG9AA

- Mike (bugged build?)
- https://mp3997.itch.io/rube-goldberg-machine
- https://github.com/michael21115/Spring2016_IntGameDev_RubeGoldberg.git

- Rick
- https://wai_wha.itch.io/rube-goldberg

Bria
((unity version works fine; website version totally buggy))
https://b1995s.itch.io/rgb-machine?secret=E67Y8vW2k5PKBbjN2e2tvqwLpkM
https://github.com/bs2610/RBG.git
   

***
***

# WEEK 3 homework, due Feb 16

### finish the treasure hunt game you got in class
- remember: TERRAIN TOOL IS BANNED
- example from a previous student: http://q_dork.itch.io/homework-3-treasure-hunt

### finish the vector math handout (both sides)

### read 10PRINT ch. 15 (journal: https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-03:-10PRINT-ch.-15)

***
add links to Treasure Hunt games below
***
- Erik
- https://mopster2.itch.io/treasure-hunting

- Calvin
- https://vocalsin.itch.io/treasure-hunt?secret=8SvhbG05RR07Udx7HNG1rAaPtYo

- Adam
- https://ayl.itch.io/treasure-hunt-alpha?secret=xPL11evkIr9LwgBawwNpwO7t9rw

- Audrey
- https://avvids.itch.io/treasure-hunt

- Olivia
- https://livicole.itch.io/treasurehunt
    
- Noah 
- https://nsalaway.itch.io/treasure-hunt?secret=JxXK86NdwSPS7qPZcWHeWV66L4

- Andrew
- https://twillsky.itch.io/treasure-hunt-redux

- Mike
- https://mp3997.itch.io/space-rescue

- Joel
- https://joelforr.itch.io/treasure-hunt

- Rick
- https://wai_wha.itch.io/fat-man-inner-tube-treasure-hunt

- Elijah
- https://eveningcicada.itch.io/treasure-hunt

Bria

https://b1995s.itch.io/paper-pond?secret=Y04cHpv9pRtWJh6U1DiFC4a7EII
      
***

***

# WEEK 2 HOMEWORK

### DOWNLOAD AND INSTALL AND ACTIVATE Maya 2016 BEFORE CLASS (free 3 year license with @nyu.edu email address) http://www.autodesk.com/education/free-software/maya

### JOURNAL: read 10PRINT ch. 10 "INTRODUCTION" https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-02:-10PRINT-ch.-10

### COMPLETE THE CODE HANDOUTS YOU GOT IN CLASS; we will go over pg 1 on Tuesday and pg 2 on Thursday

### DEVELOP: "text adventure lab" due on Feb 9
- follow the lab instructions, replace the text descriptions with your own
- at the end of the lab, you'll be asked to mod it; add at least 1 more gate and 2 more rooms
- example from last semester: http://dekay.itch.io/textadventure

***
add links to text adventure HTMLs below
***
- Adam
- http://ayl.itch.io/life-as-a-mid?secret=QMKWl0aCNA4mHf42eqnwrdiKGBI

- Erik
- https://mopster2.itch.io/classroom-text

- Olivia
- http://livicole.itch.io/textadventure

- Audrey
- http://avvids.itch.io/text-adventure

-Calvin
- http://vocalsin.itch.io/text-adventure?secret=Nas2ZnUE0PyQRZJ2Pf0of5CGYCY

- Bria
- http://b1995s.itch.io/text-adventure?secret=TVk3brHq85SH3QdOqdkqGZ62E

- Noah
- http://nsalaway.itch.io/text-adventure?secret=n4KgSlZxruPF2kJfaGgOd0iBps

- Andrew
- http://twillsky.itch.io/text-adventure-redux

- Mike
- http://mp3997.itch.io/lunix-86-simulator

- Joel
- http://joelforr.itch.io/textadventure-roadtokek

- Rick
- http://wai_wha.itch.io/today-started-and-finishes

- Elijah
- http://eveningcicada.itch.io/text-adventure

***

# WEEK 1B HOMEWORK, due Feb 2
### complete the worksheets / handouts from class, collaborating with a partner is OK, we'll go over it next week
### journal 01: "the door problem", read and write a response https://github.com/radiatoryang/spring2016_intermediategamedev/wiki/Journal-01:-The-Door-Problem
### make a "poetic landscape"
- using the Unity Terrain tool, make a landscape
- add fog
- make a custom skybox
- add custom music (school-appropriate)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- compose or paste a fitting poem or lyrics (cite the author if you didn't write it) using UI Text objects (http://docs.unity3d.com/Manual/script-Text.html)
- static camera ONLY! no player controllers or input allowed
***
UPLOAD A WEBGL PLAYER ONTO ITCH.IO AND LINK TO IT BELOW!
***

- example: Robert
- http://radiatoryang.itch.io/homework1

- Erik
- http://mopster2.itch.io/poem-in-the-dark

- Elijah
- http://eveningcicada.itch.io/reclaimtheland

- Olivia
- http://livicole.itch.io/poeticlandscape

- Audrey
- http://avvids.itch.io/poetic-landscape

- Calvin
- http://vocalsin.itch.io/poetic-landscape?secret=EczbSFIV09iU4VS4ZXM1tYFvkIA

- Adam
- http://ayl.itch.io/poetic-landscape-beta?secret=E67yyGOXnQ832XTC6t0NUiB1oo

- Noah
- http://nsalaway.itch.io/poetic-landscape?secret=kTDPVimo8TSs8yOyTRrhxCLPD8

- Mike
- http://mp3997.itch.io/poetic-landscape

- Bria
- http://b1995s.itch.io/poetic-lscape?secret=bS34BMMiObUPbeie4rjG0qxQdE

- Rick
- http://wai_wha.itch.io/tundra

- Andrew
- http://twillsky.itch.io/poetic-landscape-redux

- Joel ~ Ban issue Fixed
- https://joelforr.itch.io/poeticlandscape-stardust?secret=orvJrxQXsEizQfcfZRqvk5iEPA

***

***

# WEEK 1A, homework due on Thurs, Jan 28
- bring your laptop
- download, install, and activate Unity 5.3.1 BEFORE CLASS
- highly recommended: bring a mouse, a cheap USB mouse is good enough, touchpads are painful