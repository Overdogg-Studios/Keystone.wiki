# Table Of Contents
0.1 Main Menu

* 0.1.1 Bootup Sequence

* 0.1.2 Menu Choices

* 0.1.3 In-Game Menu
  
0.2 Data Selection Screen

0.3 Difficulty Selection Screen

0.4 Character Creation

0.5 Name Selection Screen

0.6 Options Menu

* 0.6.1 Change Resolution

* 0.6.2 Adjust Audio

* 0.6.3 Change Controls

0.7 Planet Selection Screen

## 0.1 Main Menu
    
Note concerning nomenclature: A "highlighted" menu option is one that will be chosen when the player hits the "select menu option" button. A "selected" menu option is an option that the player has used their "select menu option" button while the menu option was highlighted.

### 0.1.1 Bootup Sequence
When the player loads up the game, the following series of events occur and should take about the given amount of time.

1. Player clicks the game executable and boots up the game.
2. Overdogg Productions logo fades in from black. (0.3-0.5 Seconds).
3. Overdogg Productions is displayed. (3-4 Seconds).
4. Overdogg Productions logo fades into black (0.3-0.5 Seconds)
5. Black screen persists (0.5-1 Seconds).
6. Environmental art from the world that the player was most recently playing appears. If this is the player's first time opening the game, a view of the first planet as it exists in space from the perspective of the player's spaceship is displayed.
7. Game logo appears from foreground and quickly situates itself in top center of the screen. (1-1.5 seconds).
8. A sheen passes across the game logo from left to right and a "SHWING" sound effect is played. (1-1.5 seconds).
9. Adventerous music begins playing.
10. The below menu choices appear bottom center as horizontal rectangles arranged in a collumn. No fade in; happens instantly.

Start

Options

Quit Game

The "Start" button is automatically highlighted first.

### 0.1.2 Menu Choices
The currently selected menu option is highlighted (either via a change in color, a white sheen border, etc.) to let the player know which one they will select when they press the "select menu option" button.

Start: When selected, the player is brought to the save selection screen, in which the player may choose from three different save files. Clicking an empty save file starts a new game. Clicking a pre-existing save file loads it.

Options: When selected, the player is brought to the options menu and can adjust keybindings, resolution, etc.

Quit Game: The game program is terminated.
    
### 0.1.3 In-Game Menu

The player may bring up a limited version of the main menu at any time during gameplay by pressing ESC. Bringing up the In-Game Menu pauses the rest of the game. Additionally, bringing up the In-Game Menu has no transitional effect; it happens instantly when the player presses ESC.

This menu consists of three horizontal rectangular buttons, much like the main menu, but does not include a Start button. Instead, it has these buttons in the following order:

Options
Quit To Main Menu
Exit Game

Options and Exit game work exactly as described above. Quit To Main Menu returns the player to the Main Menu without saving the game.



## 0.2 Data Selection Screen

    
The player can have three save files at any point in time. 

The data selection screen consists of three selectable horizontal panels that take up majority of the screen. The background for this screen is the same as the one in the previous screen. Each panel represents a different save file. Selecting an empty save file will create a new save file and take the player to the character creation menu. Selecting a pre-existing save file will load that game at that save files most recent check point.

Each save file panel should have the following information inside of it:

Elasped Game Time
Game Difficulty
Current Location
Player Name
Character Portrait
When clicking a new file, the difficulty selection screen slides in from the top.

## 0.3 Difficulty Selection Screen

The difficulty selection screen contains the three selectable options organized as a collumn of buttons. Upon selecting a difficulty, additional information, a pop up with additional information and a yes or no prompt comes up. If the player selects "Yes" then the player is sent to the character creation screen. If the player selects no, then the player is returned to the difficulty selection screen.

## 0.4 Character Creation Screen
The character creation screen allows the player to customize the following information:
___
| Attribute     | Default       |
| ------------- |:-------------:|
|Skin Tone|Default: Tanned|
|Scarf Color |Default: Blue|

The character creation screen displays the character's portrait and sprite performing its idle animation while the player is customizing their character. The various options can be cycled through by clicking on left and right arrows. Something akin to:

             Gender
        <---        --->
            Skin Tone
        <---        --->
           Scarf Color
        <---        --->

The following options are available for each aspect of character creation:
Gender: Male, Female
Skin Tone: Pale, Tanned, Dark, Pale with yellowish tint (Or however you would describe an eastern asian skin tone.
Scarf Color: Blue, Red, Orange, Green, Yellow, Purple, White, Black

The menu options here, like all other menu screens can be navigated using the "Navigate Menu" buttons and the "Select Menu Option" button.
At the bottom of the character creation screen is a button that says "Confirm". Selecting this takes the player to the name selection screen. The name selection screen for both first and last name slide in from the right.

## 0.5 Name Selection Screen
The name selection screen emulates the name selection screen seen in games like Pokemon or Legend of Zelda. All names have a maximum length of 12 characters. The name selection screen consists of two parts: The name being entered situated in the top center of the screen, and an on screen list of characters that the player can navigate through and spell their name from. Names can also be entered by typing on the keyboard directly. 

In order to exit the screen, the player must have a name consisting of at least 1 character, and then either press "Enter" or navigate down to the "Confirm" button at the bottom right corner of the menu. 

Each name selection screen has a prompt at the very top center that asks the player what the name is for, such as "Enter your character's first name." During character creation, the character is prompted for their first name, and then afterwards prompted for their last name. A default name will already exist within each first and last name selection based upon the character's gender, much as Legend of Zelda prompts the character with the name "Link" when first entering the name selection screen.

Upon entering a last name, the player is completed with character creation and the intro cutscene is played.

## 0.6 Options Menu

The options menu allows the player to adjust the game to meet their personal preferences. Specifically, the options menu allows the player to:

### 0.6.1 Change Resolution
Changing resolution is controlled through a drop down menu that allows the player to select from supported Unity resolutions (Anything up to 1920x1080). Something akin to this:

Resolution: [1920 x 1080][v]
The [v] is a downwards arrow representing that the resolution can be changed by selecting the resolution bar.

### 0.6.2 Adjust Volume

Volume is controlled via 2 sliders that go from 0-100. Sliders can be moved left and right by using the left and right menu navigation keys (Arrow Keys). The following aspects of volume can be controlled:

Music Volume [The music played in the back of each level]
Sound Effects Volume [Any audio that isnt the backing music track]

### 0.6.3 Adjust Controls

A majority of controls can be reassigned. A vertical list of commands in the format below are available. Pressing default returns the key to it's original default state.

        Jump    [E]     [Default]
        Sprint  [Shift] [Default]
        Pause   [Esc]   [Default]
        And so forth.

Selecting any of the controls results in the following prompt appear across the screen "Please press the key you would like to use for 'ACTION_BEING_CHANGED_HERE'".

The following controls can be remapped:

        Move Left
        Move Right
        Sprint
        Aim Up 
        Aim Down
        Aim Top Right
        Aim Top Left
        Aim Bottom Right
        Aim Bottom Left
        Shoot
        Roll
        Jump
        Wall Jump
        Restart
        Pause/Menu     
        Crouch            
        Exit Crouch        


At the bottom of the section is a button called "Restore Default Controls" that assigns all remapped actions to their original controls.

### 0.6.4 Miscellaneous Options

Auto Respawn: [X]. A toggleable option with a check box used to represent whether or not it's on or off. If Auto Respawn is on, the player is not prompted to respawn on death, but simply does so automatically.

### 0.7 Planet Selection Screen
   
Throughout the game the player will have many opportunities to complete the worlds in different order. The planet selection screen appears as a row of the different planets from the inside of Allen's space ship. The planets are rotating and the currently selected planet is in the center of the screen. Moving left and right navigates through the row of planets. Each planet has it's name underneath the planet itself. Selecting the currently selected planet brings up a dialogue with the ship's AI describing the planet, the specific xenoarcheological site in question, its inhabitants, and the upgrade(s) available there. At the end of the dialogue the player will be given a confirmation question to which they can reply yes or no. Replying yes will send the player to that planet.

The planets available on the planet selection screen correspond to the sections that the planets have been set up in this GDD. Once a planet has been completely beaten, it no longers appears in the planet selection screen, even if the player has not completed all of the planets in their current section of the game.
