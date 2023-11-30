# What was your role on the project?

 My role on our project, ChronoPlant, is the lead programmer. Our project is a puzzle game based around fulfilling objectives depending on the current season, such as planting a seed in spring and providing water for it in the summer. The main catch is that whatever the player does in one season is reflected in the upcoming seasons. The player can then travel through time and fix whatever mistakes may have been made in order to progress. Also, different seasons have different obstacles that may require time travel to help traverse. 

# What where your personal goals?

 I had several personal goals for the project. The first goal is to learn how to better collaborate in a group setting for a project such as a video game. Another one of my goals was to get more experience in the process of developing, iterating, and crafting a video game. Since I was a child, I have always wanted to be able to make video games, and this project was just the step I needed to get started. Finally, I wanted to end up creating something that I could look at and be proud of finishing. I’ve started plenty of similar projects on my own time previously, but I’ve never completed them. Producing a finished project like this would be a new step in my development as a programmer and game designer.
 
# What are 2-3 challenges you've faced so far, and how did you handle them?

 So far, I’ve faced a few challenges. The first, most apparent challenge was learning how to actually program the game. For the game, we chose to use Unity because of Kitty’s experience with it. At first, I wasn’t even sure Unity would be able to run at all on my laptop, but that turned out to not even be a problem. This segued into me having to actually learn how to use Unity and C#, the main programming language for Unity. As a computer science major, learning the basics of C# was easy due to its similarity with a lot of the programming languages I have had to learn and use. What was harder was learning how to use C# with all the systems provided within Unity to create the desired game mechanics. Thankfully, Unity has been around for years, and there are quite literally a ton of guides and forum posts online that were able to provide guidance and help. 

	Another challenge arose when, during the start of development, we realized that what I was creating wasn’t exactly matching the vision the team had. I had, at first, developed the game with fluid, continuous movement of both the player and any obstacles they had to push, such as seeds and blocks. However, the team as a whole wanted discrete movement, where the player and obstacles move one tile at a time. This resulted in me having to essentially restart development over again. Getting the general framework setup again was easy because I had already done so. The tricky part was implementation. In order to get the movement how we wanted, I created a class that manages the position of all interactable objects. If, for example, the player pressed the “W” key to move up, then the game checks:

Is the space above the player empty?

Is the space above the player occupied by a wall or immovable block?

Is the space above the player occupied by a moveable object? If so, can the object be moved up as well?

Depending on these checks, that will determine if the player/any blocks actually move. Despite having the idea of how to do this, it still took a while to get it programmed and actually into the game. There were a lot more edge cases and tricky situations than originally expected (but that’s just how programming anything goes). The end result though, mechanically, is a product that fits our idea and was worth putting the time towards. 

The biggest challenge that I’ve personally faced is honestly just having time to actually work on the game. Between my other classes being big project classes, being the president of my fraternity, having to work 20-25 hours per week, having a girlfriend/social life, and generally poor discipline, my time is hard to manage. For me though, I’m at my best working on something in crunch time, so I still feel I’m producing the results that I need to. 



# What work do you have left to do for the finished game?

 The majority of work left has to go more towards assets, animations, and level design. All the core systems of time travel, how each season works, and player interaction with objects are essentially complete. There’s a saying that 80% of the work goes towards 20% of a project, and that 20% of the work goes towards 80% of the project. I feel like this is a fitting statement towards my programming progress.
 
# What else do you wish you could do if you had more time, resources, or help for the project?
 
# What is the biggest lesson you've learned from working on this project?

