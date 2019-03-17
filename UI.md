# Page content
* [Workflow of menus](#Workflow-of-menus)
  * [Star and Main Menu](#Star-and-Main-Menu)
  * [High scores](#High-scores)
  * [Attract player](#High-scores)
  * [End game](#End-game)

* [HUD Analysis](#HUD-Analysis)
  * [hola a](#hola-a)

* [Spritesheet of all the UI elements](#Spritesheet-of-all-the-UI-elements)
  * [hola a](#hola-a)


# Workflow of menus

## Start and Main Menu

The first thing we see when we enter the game is the NEO-GEO start up, where his logo and model appears. We can also appreciate below the SNK logo. Then, it starts a video where they show us a picture with the three main characters of the game. Suddenly the picture breaks. Meanwhile the insert coin and credit text come out on the screen. After a transition effect, a gameplay video shows up and we can find out the history of the game. In the gameplay we can see that Ryo and Robert are fighting against two enemies and we realise that Ryo's daughter has been kidnapped. Afterwards, the title of the game turn up. Finally, you must insert coin and the main menu will show up. 

![StarGame](https://user-images.githubusercontent.com/47743853/54454272-62fe3880-4759-11e9-9f8e-83990cf3e98e.png)

## High scores

When a combat is won, it appears a HUD element that indicates all player's score. It is divided in three parts: An score for the amount of life left, another score for the time the player takes to beat his enemie, an the last one that calculates the total score.

![High score](https://user-images.githubusercontent.com/47743832/54496938-32530600-48f5-11e9-9358-5431d1d79db2.jpg)

## End Game

When Mr Karate is at least defeated, it appears a kinematics of Ryo hitting him. Suddently, another kinematics appears, and it shows Yuri supplicating Ryo to not hurt anymore Mr Karate. Then three are 2 more scenes of Ryo and Robert worried about Yuri. After this, 2 more scenes of Yuri are showed: in the first one, she says she's fine, and in the second one she warns them about who Mr Karate is. Finally, after a transition, game credits appear.

![endgame](https://user-images.githubusercontent.com/47743853/54481264-dcb62500-4832-11e9-84c5-40590660ddc9.png)


# HUD Analysis

![Sin título-3](https://user-images.githubusercontent.com/47743853/54482220-a1baee00-4840-11e9-9302-eaa0fed8623b.png)



# Spritesheet of all the UI elements

| UI Element       | Description          
| ------------- |:-------------:|
| ![Beatby](https://user-images.githubusercontent.com/47743853/54481579-d2962580-4836-11e9-8885-a70421e0956d.png) |This element indicates how many times the player was defeated by the enemie.|
| ![vida](https://user-images.githubusercontent.com/47743853/54482152-3fadb900-483f-11e9-8739-58b98038d0e9.png) |This shows the player's health bar, which is yelow-coloured. When a character is hitted, the lifebar decreases his yellow colour and increases the red colour.|
| ![combos](https://user-images.githubusercontent.com/47743853/54482175-c793c300-483f-11e9-992a-f190ec283166.png) |This green bar is called spirit bar, which is important for powerful attacks. When the spirit bar decreases, it means that the player is charging energy to inflict a lot of damage to the enemie. When it decreases, it also change its colour: Green means that this bar is enought charged to make a powerful attack, yellow means that is half-loaded or not very charged, and red means that is not enought charged to do powerful attacks. Both health and spirit bar have different colours to make it easier to differenciate.|
| ![RYO](https://user-images.githubusercontent.com/47743853/54481483-8eeeec00-4835-11e9-8f30-8e544b8d0d46.png)|This element shows the name of the character.|
| ![ryoicon](https://user-images.githubusercontent.com/47743853/54482252-ec3c6a80-4840-11e9-95a0-8249c56d93fd.png)|This little photo is a picture of the character selected.|
| ![tiempo](https://user-images.githubusercontent.com/47743853/54482341-23f7e200-4842-11e9-8825-aabc50025f0d.png)|This counter is useful to show the total amount of time before the round is over. It starts from 60 to 0.|
| ![ball](https://user-images.githubusercontent.com/47743853/54482319-e2673700-4841-11e9-88cb-4d6818bd9963.png)|This UI element represents the rounds won by the player. If he has 2 of these symbols, it means he have won the combat.|
