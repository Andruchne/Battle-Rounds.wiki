# Sprites & Animations
Though the SFML library had logic to load and render images, it lacked a class for rendering sprites easily, as well as support their animation. As such, I implemented my own classes, using class constructors for instantiation, and functions to configure it's behaviour (e.g. position, scale, animation).

[Sprite Class](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/spriteObject.cpp)<br>
[Animation Sprite Class](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/AnimationSprite.cpp)

![ezgif-40ecd72b446cb5](https://github.com/user-attachments/assets/6ee156f8-3427-495f-8d55-b94c8314f69b)

# Battle Manager & Increasing Difficulty
To increase the challenge with each new enemy loop, a multiplier for each stat was added. This step is done inside the BattleManager, which handles the battle sequence for the current characters fights. Though in hindsight, it would have certainly been better to seperate the responsibilities to make the code structure more clean, it still functions well. Looking at the destructor of the class, it's noticeable that memory management was also taken into consideration. <br>
Overall, this manager takes care of creating the enemies, resetting their stats as needed, setting up the scenery, and keeping track of the current score.

[Battle Manager](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/battleManager.cpp)

<img width="623" height="203" alt="image" src="https://github.com/user-attachments/assets/7972a1bf-d5b6-4f8a-bab1-cbe180061b09" />

# Tweening
To add a little more movement to the game, next to the animations, a simple tween behaviour was added. This was used to make the numbers, shown as feedback for attack damage or amount of heal, shake with a transition from strong to weak.

[Hover Text](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/hoverText.cpp)

![23](https://github.com/user-attachments/assets/066edf70-1c5c-4b35-8791-d0aac0d12949)

# Scoreboard 
To keep track of local scores, a scoreboard was added. This was achieved by utilising the input-/output libary of C++, to read and write into a file.

[Scoreboard](https://github.com/Andruchne/Battle-Rounds/blob/main/Assignment/scoreBoard.cpp)

<img width="300" height="325" alt="image" src="https://github.com/user-attachments/assets/488a629a-a294-4786-9746-c7cb4a485826" />
