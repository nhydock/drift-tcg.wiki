# Rules

Initial D Card Game is all about point-to-point street races between 2 racers.  While there are many ways you could play, the primary rules follow a best of 3 battles per race.

## Starting a game

At the beginning of a race, players will flip 2 coins
- First coin will determine if the first battle will be uphill or downhill, with the race alternating with each match
- Second coin flip will determine who gets to play a card first

Additionally, players start the game by drawing 12 cards from the deck (in addition to the Car card).  They must use these cards for all 3 matches.

## Order of Play

Players take alternating turns, playing a single card with one.  A battle is over when both players have folded their hand.  If a player does not have any cards at the end of their turn, they automatically fold.  If a player does not have any cards at the start of a battle, they automatic lose that battle.

When a player uses a Disaster or Tuneup card that affects the road, it applies to the most recently laid part of the track.

## Deck Building

Decks may consist of up to the following

- 1 Car (required)
- 10 Tune-Ups
- 10 Disasters
- 35 Roads

A bare minimum deck may, of course, only consist of 12 cards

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
║        DH    UH   ║
║ ━━━━━━━━━━━━━━━━━ ║
║         1     3   ║
║ ━━━━━━━━━━━━━━━━━ ║
║                   ║
╚═══════════════════╝
```
Road cars are identical in design and scoring as Cars, except they do not have a special ability.
A road's total can add up to an absolute value of 10, with a single value not exceeding an absolute value of 7

## Tune-Ups

Tune-ups are cards that may be played to grant bonuses to the players car in the race.
Some types of tune-ups are
 - supercharger, +2 bonus on straight
 - jump, nullify the effects of a single corner
 - hyper-focused, draw 2 cards
 - gutter drift, +2 bonus on corner
 - blindspot, swap bonus with opponent on a single road in play

## Disasters

Disaster cards may be played to have impact on the field of play for both players
Some types of disasters are
 - oil slick, nullify a corner road in play
 - landslide, nullify a straight road in play
 - rain, cornering -1
 - Gum-Tape Death Match - cornering is halved
 - lonely driver, negative effects are doubled