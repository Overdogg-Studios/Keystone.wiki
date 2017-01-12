**Controls**
___
| Operation     | Button          |
| ------------- |:-------------:|
| Move Left     | Arrow Key Left |
| Move Right     | Arrow Key Right      |
| Sprint     | Shift |
| Aim Up     | Arrow Key Up      |
| Aim Down   | Arrow Key Down     |
| Aim Up Right    | Arrow Key Up + Arrow Key Right      |
| Aim Down Right  | Arrow Key Down + Arrow Key Right]     |
|Aim Top Left     | Arrow Key Up + Arrow Key Left |
|Aim Bottom Left   |Arrow Key Down + Arrow Key Left|
|Crouch             |Arrow Key Down|
|Exit Crouch        |Arrow Key Up|
|Primary Fire       |A|
|Secondary Fire     |S|
|Roll               |Space + Arrow Key Left/Arrow Key Right|
|Jump               |E|
|Wall Jump          |E + Arrow Key Left/Arrow Key Right|
|Restart            |R|
|Pause/Menu         |ESC|
|Select Menu Option |Enter or Space|
|Navigate Menu      |Arrow Keys|
|Enter Door         |Arrow Key Up|

Combinations of these movement options lead to additional abilities.

Current combinations [confirmed]:
* Run -> Jump -> Crouch = Roll on the ground if the crouch key is pressed during the landing.  Allows the player to maintain their speed after landing.  If the player is not still inputting a direction, the roll ends with the player stopping in the crouched position.
* Run -> Crouch = Roll (just a way that doesn't require falling, but doesn't long jump as far)
* Roll -> Jump = Long jump, depending on the speed the player was going when beginning the roll.  The player is in the somersault animation until around halfway through the jump.
* Crouch while falling = Fall faster [activates a few frames later]
* Hold right/left against wall = Wall cling (gradually sliding down the wall as the button is held, crouch for faster sliding)
* Wall cling -> Jump = Wall jump

Additional combinations [concept/probably won't implement]:
* Crouch -> Jump = Super jump [think along the lines of the Mario somersault jump]
* Crouch -> Walk left or right = Crawl.  Useful for going under low ceilings or hazards.
* Rope climbing/swinging
* Ladder climbing

Important note:  The "somersault" animation means the player can't input a direction or shoot.

Important note 2: Wall jumps aren't infinitely chaining.  After the second(or third) wall jump, the player goes into the somersault animation and can't wall jump anymore.