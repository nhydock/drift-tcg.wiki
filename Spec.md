# Rules

Touge Card Game is all about point-to-point street races between 2 racers.  While there are many ways you could play, the primary rules follow a best of 3 battles per race.

## Starting a game

At the beginning of a race, players will flip 2 coins
- First coin will determine if the first battle will be uphill or downhill, with the race alternating with each match
- Second coin flip will determine who gets to play a card first

Additionally, players start the game by drawing 10 cards from the deck (in addition to the Car card).  They must strategically use these cards for all 3 matches.

## Order of Play

There's 2 ways to play Touge
### Time Attack
Players draw 10 cards at the beginning of the race.

With each battle, players build a new road to race on, making each uphill and downhill challenge unique.  

Players take alternating turns, playing a single card each time or electing to fold.  A battle is over when both players have folded their hand.  If a player does not have any cards at the end of their turn, they automatically fold.  If a player does not have any cards at the start of a battle, they automatic lose that battle.

When a player uses a Disaster or Tuneup card that affects the road, it applies to the most recently laid part of the track.

Races are best 2 of 3 battles

#### Win Condition

Player with the most points at the end of a battle wins.

### Cat and Mouse/Sudden Death
In this style a battle consists of both an uphill and a downhill if it takes long enough.  Unlike Time Attack, Cat and Mouse takes place over a series of phases.

Phase 0
  - Players draw 10 cards
  - Players flip a coin to decide the starting direction of the race, downhill or uphill
  - Players flip another coin to decide who is leading first

Phase 1
  - Players alternate to build a track with their cards.  
  - It is not required to play all road cards in your hand.

Phase 2
  - Players play whatever disasters cards they want to

Phase 3
  - Players play whatever tuneup cards they want to

Phase 4
  - Players step through the course together
  - Calculating a players score at each section of road

If no one wins at the end of the course, switch directions and reiterate the course in reverse

If no one wins the battle, players discard their hand and all played tuneups back into their deck.  They then draw 5 cards and repeat the from Phase 3.

If no one wins after 3 battles, the race is a draw.

#### Win conditions
  - if the starting leader is ahead by 10 points after a section
  - if the starting follower passes the leading player and maintains the lead until the end of a the course

## Deck Building

Decks may consist of up to the following

- 1 Car (required)
- 10 Tune-Ups
- 10 Disasters
- 35 Roads

A bare minimum deck may consist of 11 cards.  This means you may have at minimum

- 1 Car
- 0 Tune-Ups
- 0 Disasters
- 10 Roads

## Calculating Score

All road cards have a skill grid on them that tells you how much that road is worth as a base point value.
All car cards have a skill grid on them that tells you how much to add to values.
Cars have a type, Cornering or Straight, that determines which value to read off of a road card.

If corner car
  in corner road
    add corner road value plus car corner bonus
  in straight road
    subtract corner road value, then add car stright bonus
If straight car
  in corner
    subtract road straight value, then add car corner bonus
  in straight
    add straight value plus car straight bonus

For example, 
  - a downhill race
  - an AE-86 with +2 cornering and +2 straight on downhill
  - a R32 with 0 cornering and +4 straight on downhill
  - a corner with 2
  - a straight with 3
  - a straight with 1
  - a corner with 3
  
  The sum total of this would be
  ```
    AE-86     R32
       4         0
       6        12
       2         4
       6         0
    -------   -------
      18        16     the AE86 wins
  ```
# Card Types

## Cars

```
╔═══════════════════╗
║ Name              ║
║ ┌───────────────┐ ║
║ │               │ ║
║ │ Picture       │ ║
║ │               │ ║
║ └───────────────┘ ║
╠═══════════════════╣
║        DH    UH   ║
║ ━━━━━━━━━━━━━━━━━ ║
║   C    +2    +3   ║
║   S    +2    -1   ║
║ ━━━━━━━━━━━━━━━━━ ║
║ Special ability   ║
╚═══════════════════╝
```

The player is required to use a single car for the duration of the battle.  This card is included in the deck, but is automatically drawn and played at the beginning of the game.  In addition to determining the stat bonuses within a race for the player, Cars may have a special ability that may only be used once per race.

When it comes to designing cards, all cars must be balanced to have a sum total of positive 4 in each Downhill and Uphill performance.  Cards indicate the performance in a table on the bottom area.  A single value may not exceed an absolute value of 5.

Special ability examples
- Gutter Drift - +1 to cornering
- Gum-Tape Death Match - Cornering is halved
- God Arm - +1 to cornering
- God Foot - +1 to straight
- Foresight - ignore hazards
- Instinct - doubles all affects and multipliers

## Roads
```
╔═══════════════════╗
║ Name        [C/S] ║
║ ┌───────────────┐ ║
║ │               │ ║
║ │ Picture       │ ║
║ │               │ ║
║ └───────────────┘ ║
╠═══════════════════╣
║         5  [****] ║
║  Description      ║
║                   ║
╚═══════════════════╝
```
Road cards represent the track that you and an opponent will create over the course of a battle.
They have a fixed point value and can either be a corner or straight away type, which will determine how a car performs on it.

Because road cards are common, necessary to have a battle, and have a fixed point value associated with them, to provide balance to the game you may only have a limited amount of each.

- 1 star = unlimited
- 2 star = 15
- 3 star = 10
- 4 star = 8
- 5 star = 3

## Tune-Ups

Tune-ups are cards that may be played to grant bonuses to the players car in the race.
They can either affect a player's performance on the most recent road tile, or give them an overall bonus.

Some types of tune-ups are
 - supercharger, +2 bonus on straight
 - jump, nullify the effects of a single corner
 - hyper-focused, draw 2 cards
 - gutter drift, +2 bonus on corner
 - blindspot, ignore road type and multiply value by highest stat

## Disasters

Disaster cards may be played to have impact on the field of play for both players
Some types of disasters are
 - Oil slick, nullify previous road card (if corner)
 - Landslide, nullify previous road card (if straight)
 - Rain, cornering -1
 - Gravel, straight -1
 - Gum-Tape Death Match - cornering is halved