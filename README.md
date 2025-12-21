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

This repo contains an scorecard for the card game Oh Hell.
The scorecard is implemented as a single-page HTML + Javascript page.
It is for immediate use only, and does not have any backend database.


## Game play

Oh Hell is a relatively simple trump-based card game.  Gameplay consists
of 10 rounds of play.  The first round consists of 10 cards for each player,
reducing by one card each round until the final round has only 1 card per
player.

For games played with more than 10 players, the number of starting
cards is reduced to use only one deck.  For example, 7 players will only 
get 7 cards each.  The first four hands will use 7 cards, followed by
6, 5, 4, 3, 2, 1.  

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

The scorecards consists of a centered title "Oh Hell" with the current date on the right.
The rest of the scorecard is a table.

The first column of the table displays the number of cards for each player in that round.
It contains the entries 10 9 8 7 6 5 4 3 2 1 for any player count 5 or less.  However,
The initial rounds are reduced to fit the number of players when player count is 6 or more.

The remaining columns contain the players.  The header row contains the player names.
Each cell contains three entries:
1. The bid amount in blue at the top left of the cell.
2. The take amount in green if matching the bid, red if not matching the bid.
   The is located at the bottom left of the cell.
3. The cumulative total in black at the right of the cell.


Features:
1. Before the game starts, allow the scorer to add players and enter their names.
   Allow the scorer to reorder player columns, too.  Drag and drop would be easiest.
   When the players are entered correctly, allow the scorer to lock names and player column order.
2. At the start of each round, allow the scorer to enter the tricks bid for each player.
3. At the end of each round, allow the scorer to enter the tricks taken for each player.
   Compute the score for the that round, add it to the score from the previous round (or zero
   for the first round), and display that cumulative total.
   If the tricks taken do not equal the tricks in that round, then display the background of
   the first column in pink and display the trick count difference with a sign in front.
   For example, if the round has 6 tricks and the total of all tricks taken is 7, then 
   display +1.  This feature allows the scorer to double check that they correctly entered
   the number of tricks taken.
4. At the end of the game, make the background of the column of the winning player green.
