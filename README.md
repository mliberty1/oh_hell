<!--
# SPDX-FileCopyrightText: Copyright 2024-2025 Jetperch LLC
# SPDX-License-Identifier: Apache-2.0
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
-->


# Oh Hell Scorecard

[View](https://mliberty1.github.io/oh_hell/)

This repo contains an scorecard for the card game Oh Hell.
The scorecard is implemented as a single-page HTML + Javascript page.
It is for immediate use only, and does not have any backend database.


## Game play

Oh Hell is a relatively simple trump-based card game.  Gameplay consists
of 10 rounds of play.  The first round consists of 10 cards for each player,
reducing by one card each round until the final round has only 1 card per
player.

For games played with more than 5 players, the number of tricks per round
is capped to fit within a single 52-card deck (with 1 card flipped for trump,
leaving 51 cards to deal). The maximum tricks per round is calculated as
floor(51 / number of players). The game always has 10 rounds.
For example, with 7 players: floor(51/7) = 7, so the rounds are
7, 7, 7, 7, 6, 5, 4, 3, 2, 1 (the first four rounds are capped at 7 tricks each).  

Start by picking a dealer for the first round.  The dealer deals out 10 cards,
or a reduced amount for more than 5 players.  Deal evenly to all players leaving
the uneven cards out of play.  Flip over the top card of the remaining cards.
This suit of this card is trump.

The round consists of two phases:


### Bidding

All players inspect their hand, and estimate how many tricks they are going to
take in the round.  All players simultaneously bid the number of tricks they are
going to take in the round.  While we traditionally pounded on the table three
times and then outstretched fingers to indicate the number of tricks, we now
use poker chips hidden inside the hand that we drop on the third pound.  Due to
dog, was also just wave hands in the air, no pounding.

The scorer records the bids for each player.

### Play

The player left of the dealer leads the first hand.  No player can lead trump
until trump has been "broken".  Therefore, the first hand must start with any
suit other than trump.  All other players must follow suit.  If they are out of
the suit that was lead, they may play any other card, including trump.  All
players play one card in order.  When the play reaches the person that led,
the trick is complete.  The player who played the highest card takes the trick.
The highest card is the highest trump, if trump was played, or the highest card
in the suit that was lead.  Card order from highest to lowest is:
    A K Q J 10 9 8 7 6 5 4 3 2

The player that takes the trick then leads the next trick.


### Scoring

At the end of the round, players count their tricks.  There are three possible
scenarios:

1. If a player takes less then they bid, then they get 0 points for the round.
2. If a player takes exactly what they bid, then they get 10 points plus the number
   of tricks bid / taken.
3. If player take more tricks than bid, then they get the number of points taken.

The winner is the player with the most total points over all rounds.


## The Scorecard

The scorecard consists of a centered title "Oh Hell" with the current date on the right.
The rest of the scorecard is a table.

### First Column Layout

The first column uses a 2x2 grid for each round:
- **Left side (merged top and bottom)**: The number of cards/tricks for that round.
  Uses the standard progression 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, capped at
  floor(51 / number of players) for games with more than 5 players.
  Always displays 10 rounds.
- **Top right**: The difference between total bids and tricks in the round.
  Displays with pink background when non-zero.
- **Bottom right**: The difference between total takes and tricks in the round.
  Displays with pink background when non-zero.

### Player Column Layout

The remaining columns contain the players. The header row contains the player names.
Each player cell uses a 2x2 grid containing:
1. **Top left**: The bid amount in blue.
2. **Bottom left**: The take amount in green (if matching the bid) or red (if not matching).
3. **Right side (merged top and bottom)**: The cumulative total in black.
   Only displays after tricks taken is entered for that round.


### Features

#### Player Management (Setup Phase)
1. Add players by entering their names (3-12 players supported).
2. Reorder players using drag-and-drop on the player list.
3. Delete individual players using the "Delete" button.
4. Clear all players at once using the "Clear" button (with confirmation).
5. Click "Start Game" when ready to begin (enabled when 3-12 players are added).

#### Scoring (Playing Phase)
1. Click/tap on bid cells to enter the tricks bid for each player at the start of each round.
2. Click/tap on take cells to enter the tricks taken for each player at the end of each round.
3. Scores are automatically calculated:
   - Less than bid: 0 points
   - Exactly bid: 10 + bid amount
   - More than bid: tricks taken value
4. Cumulative totals are automatically computed and displayed (only shown after tricks taken is entered).
5. The first column displays bid and take validation:
   - **Top right**: Shows difference between total bids and tricks in round (pink background if non-zero).
   - **Bottom right**: Shows difference between total takes and tricks in round (pink background if non-zero).
   - Displays differences with sign (+1, -2, etc.) to help the scorer verify correct entry.
6. At the end of the game, the winning player's entire column is highlighted with a green background.

#### Game Controls
1. **Restart button**: Clears all scores and returns to player setup while preserving the player list.
   Players can be modified before starting a new game.

#### iPad/Apple Pencil Optimization
- Optimized for touch and Apple Pencil input on iPad.
- Large, easy-to-tap cells for score entry.
- Numeric keyboard automatically appears when entering scores.
