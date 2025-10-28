# Sprites & Animations
Though the SFML library had logic to load and render images, it lacked a class for rendering sprites easily, as well as support their animation. As such, I implemented my own classes, using class constructors for instantiation, and functions to configure it's behaviour (e.g. position, scale, animation).

[Sprite Class](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/spriteObject.cpp)<br>
[Animation Sprite Class](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/AnimationSprite.cpp)

# Battle Manager & Increasing Difficulty
To increase the challenge with each new enemy loop, a multiplier for each stat was added. This step is done inside the BattleManager, which handles the battle sequence for the current characters fights. Though in hindsight, it would have certainly been better to seperate the responsibilities to make the code structure more clean, it still functions well. Looking at the destructor of the class, it's noticeable that memory management was also taken into consideration. <br>
Overall, this manager takes care of creating the enemies, resetting their stats as needed, setting up the scenery, and keeping track of the current score.

[Battle Manager](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/battleManager.cpp)

# Tweening
To add a little more movement to the game, next to the animations, a simple tween behaviour was added. This was used to make the numbers, shown as feedback for attack damage or amount of heal, shake with a transition from strong to weak.

[Hover Text](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/hoverText.cpp)

# Scoreboard 
To keep track of local scores, a scoreboard was added. This was achieved by utilising the input-/output libary of C++, to read and write into a file.

[Scoreboard](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/scoreBoard.cpp)