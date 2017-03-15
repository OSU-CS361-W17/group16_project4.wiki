# EASY MODE - Nehemiah Edwards
As a user I want to have an easy mode so that I will be able to beat the computer without too much difficulty.

## Conversation:
* In this mode Computer ships will remain in the same position for every game
* AI will fire in a set pattern so they have a higher chance of winning
* AI won't fire in the same location more than once 
* The default game mode will be set to easy

## Confirmation:
* Computer Ships remain the same position in easy mode from game to game
* Ensure that the Computer can win the game 
* A new spot changes color to indicate a hit or miss each time the computer fires
* AI firing appears to be the correct set pattern
* Easy mode is selected when the game starts and does the things in the tests listed above

# HARD MODE - Jiayu Han
As a user I want to have a hard mode so that I will be able to have some challenge while playing against computer.

## Conversation:
* In this mode, computer will randomly place the ships.
* Once AI land a shot, it will continue fire till the ship sink.
* AI won`t fire at the location shot before.

## Confirmation:
* Computer ships placement changes without overlapping.
* AI fires randomly before hitting a target or after sinking the ship.
* Other remain the same as Easy mode.
* Hard mode is selected when the game starts and does the things in the tests listed above

# Front-end Easy/Hard mode - Jacob Geddings
As a user I want to be able to choose my game setting so that I can have greater variety in my games.

## Conversation:
* User selects the difficulty they want to play at
* Difficulty is defaulted to easy
* Once decision is made the option is removed to change the setting
* Game mode is passed to back-end to alter game state

## Confirmation:
* Player is able to pick a mode
* Once locked-in prevent difficulty from changing
* Ensure default selection is easy