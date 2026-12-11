This is a guide to get started playing our port of Shenzhen Solitaire. If you're looking for information to mod or expand the game, visit https://github.com/neeleyn-stack/ECE_287_Project

How to Play
-------------------------------------------
The goal of the game is to get all face cards face down in the hold slots and all of the number cards of each suit in their respective suit columns. You achieve this by stacking cards on top of each other. Number cards can be stacked onto a card with its number + 1 in a different suit. Stacks of cards can also be moved, but only if the entire stack follows this valid stacking rule. When 4 face cards of the same suit are on the top of their stacks or in hold slots, they can be stacked and placed face down in one of the hold slots.

There are 3 hold slots, each of which can hold any 1 card. There is also a slot for the rose card, which cannot be stacked on other cards. There are also a slot for each suit, in which cards of that suit are stack from 1-9.

The game is won when all hold slots are filled with face-down cards, the rose slot is full, and all number cards are stacked in the suit stacks.
-------------------------------------------

Controls
-------------------------------------------

Keys

Key[0]: resets program to an empty board.

Key[1]: Moves cursor right one card.

Key[2]: Moves cursor down one card.

Key[3]: Moves the cursor up one card.


Switches

SW[0]: Picks up cards when flipped on, places them down when turned off.

SW[1]: If all four RED face cards are revealed, puts them face-down into a hold slot.

SW[2]: If all four GREEN face cards are revealed, puts them face-down into a hold slot.

SW[3]: If all four BLACK face cards are revealed, puts them face-down into a hold slot.

SW[9]: Flip on then off to deal

-------------------------------------------