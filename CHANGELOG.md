# Changelog

## 1.4.1

- Fixed the number at the top of each bar under Development sliders being hard to read once the bar filled up behind it

## 1.4.0

- Under Internal final score, a new bar fills toward 10 in the score's color, with a mark at 9
- The score panel now glows in the color of the Displayed in-game score
- The header now carries a 10 logo, and the title is drawn in a blue to purple gradient
- The slider handles under Development sliders are now round and glow when you hover or drag them
- Checkboxes are now ticked in the calculator's blue
- Back-solve from a past game, Pick a Perfect Game, Auto-suggest optimal and Solve now have a sheen and lift with a glow on hover
- The bars in Reviewer score distribution and Development sliders now have a soft shine
- Number, text and list boxes now brighten their border on hover and turn blue while you type in them
- Cards now have a faint highlight along their top edge
- Selected text is now highlighted in the calculator's blue
- The floating score badge on narrow screens now blurs the page behind it
- Fixed the score numbers in Reviewer score distribution overlapping the p5, median and p95 line below them
- Fixed the median tag in Reviewer score distribution covering the percentage of the bar it sits on
- Fixed the line about the target your next game must beat staying in the score panel after the score could no longer be worked out

## 1.3.0

- Your own console, under Platforms, lets you score a game released on a console you built in the Hardware lab
- The advice now warns when the fits set in Your own console are not ones Game Dev Tycoon can give a console
- Under Internal final score, the calculator now shows the target your next game must beat once this game sets a record
- The new Record base score field takes the l_total of your record game, so the calculator can work out the target your next game must beat
- The advice now warns when Is expansion pack is ticked without MMO, since Game Dev Tycoon only makes expansions for an MMO
- The advice now warns that AAA games, MMO and Your own console need Company office level 4
- The advice now warns when a large or AAA game has 140000 fans or fewer, since Large Games only becomes researchable above that
- The Notes tab now explains Your own console and how the target your next game must beat is set
- Fixed the advice calling a large game in the garage possible with mods, when no medium, large or AAA game can be made there

## 1.2.0

- Under Internal final score, the calculator now shows how many Design + Technology points a 9 needs at your balance

## 1.1.1

- Slider Suggester and Auto-suggest optimal now land closer to the genre's golden ratio

## 1.1.0

- Slider Suggester and Auto-suggest optimal now lean the time split toward the genre's golden ratio while keeping the full focus bonus
- The GOLDEN-RATIO BREAKER advice now says Auto-suggest optimal already leans toward the target, and that staff skills tilt the rest
- Fixed the Slider Suggester showing a predicted T/D far from what its own sliders actually give
- Fixed the Top-score achievements help saying it counts 10/10 games, when the game counts every game that reaches 9 or more
- Fixed the Slider focus penalties advice saying only missions weighted 0.7 or less cause odd focus, when anything under 0.8 does

## 1.0.26

- Fixed the Team size help saying only a team bigger than optimal costs rescue points, when a smaller team costs the same
- Fixed the Team-size mismatch advice telling you to take staff off a game that is already short of staff
- Fixed the Displayed in-game tooltip leaving out that reviewers can vary by 2 on a score of 5 or 6
- Fixed Where does the score come from? leaving out that the golden ratio only counts once Design and Tech reach 30 together
- Fixed the ++ mark on a slider not saying that a two-genre blend rounded up to ++ earns no focus bonus

## 1.0.25

- Fixed the Perfect Combos tab showing a different top tier, such as 8/8 instead of 4/4, depending on which column sorts the table
- Fixed an empty Team contribution box counting as 0%, which switched off the rescue and dropped the score
- Fixed changes you make while no platform is selected, or while a library has nothing unlocked, being forgotten on reload
- Fixed a Development slider value typed above 100 stretching its bar and the Time Allocation preview past what the score uses
- Fixed the Back-solve topScore dialog pulling the cursor back to its button a moment after you closed it yourself
- Fixed the platform switch notice saying your platform retired when it was simply not out yet at the date you set

## 1.0.24

- Fixed a click in the Topic & Genre Library replacing a Game Setup you made by hand with a game from Pick a Perfect Game
- Fixed the advice still offering a topic or audience you had just locked in the Topic & Genre Library
- Fixed the strangeCombos row warning not appearing when you switch Trend factor between two rows that both pay 1.20
- Fixed the 2nd genre list still blocking the old main genre and offering the new one after Pick a Perfect Game changes the genre
- Fixed REPORT ISSUE running its sections together with no blank line between them
- Fixed the advice naming a Calibrate button the calculator does not have
- Fixed the Engine techLevel in Year 1 advice treating Graphics engine tech level as a count of features
- Fixed Pick a Perfect Game and the Perfect Combos tab calling the Topic & Genre Library by other names

## 1.0.23

- Fixed the Back-solve topScore result always showing in grey instead of green, amber or red by how close the fit is
- Fixed buttons changing their corner shape when you move to them with the keyboard

## 1.0.22

- The calculator now needs Chrome or Edge 111, Firefox 128 or Safari 16.4 or newer to display correctly

## 1.0.21

- Fixed the Average critic score and the Reviewer score distribution staying on the previous score when you change values quickly
- Fixed the Early-game cap is ACTIVE warning giving a wrong knock-down range and a final score the game never lands on

## 1.0.20

- REPORT ISSUE now copies the Average critic score and its range, the number to compare with the game's own average of the four reviews

## 1.0.19

- Fixed the trend row in Chain multipliers marking a score loss when no trend is running, which is the normal state
- The Pick a Perfect Game button now carries the panel's own name, instead of a second name for the same thing
- Fixed the countdown bar under a repeated notification sitting empty while the notification was still on screen

## 1.0.18

- Fixed the golden ratio row claiming a perfect balance while your Design and Technology points are still under 30
- Fixed the Topic & Genre Library saying you can still pick a locked topic or genre in Game Setup, where locking takes it out of the dropdown
- Fixed the topic, genre and audience chips naming a Pick a game for me button the calculator does not have

## 1.0.17

- Fixed Perfect Combos applying a different game than the row you clicked, whenever a filter narrowed the table below the best tier
- Fixed changing the in-game date replacing a game you had just applied from Perfect Combos
- Pick best for me now says when the game it applied came from the Perfect Combos table rather than its own best tier
- Fixed the Reviewer score distribution filling back in after the score had gone blank, so it no longer charts a rejected setup
- Fixed REPORT ISSUE losing its own label for good when you click it twice
- Fixed the advice offering a platform that is not on the market at your in-game date
- Fixed the advice telling you to switch to an audience you have locked in the Topic & Genre Library
- Fixed the advice offering topics you have locked in the Topic & Genre Library as the fix for a weak topic and genre pair
- Fixed the advice ranking platforms on the main genre alone when a second genre is set, which is not the q the calculator scores
- The advice now says when no platform on the market can close the q gap, instead of naming one that is no better
- Design points, Technology points, Bugs, Fans and Recently-hired staff now snap back when you type past what the calculator accepts
- Fixed the storage warning calling your topic, genre and audience locks undefined when storage is full or switched off
- Fixed a stray full stop in the topic and audience warnings, where the halved score is explained

## 1.0.16

- Fixed Back-solve from a past game answering 20 for a mid-range score, when the right topScore was in the hundreds
- Back-solve from a past game now says when your score sits at the top or the bottom of the 1 to 10 range, where a wide span of topScore values fits it equally

## 1.0.15

- Fixed the AAA warning saying the size needs the corporate office, when AAA Games unlocks off a large game that scored a straight 10
- The calculator now warns when a second genre is set before year 12 month 9, which is the earliest Multi Genre can be researched
- The calculator now warns when more than one platform is picked before year 17 month 3, which is the earliest Multi Platform can be researched

## 1.0.14

- The calculator now warns when a trend is set on a garage company, because Game Dev Tycoon only starts a trend from office level 2 up
- The calculator now warns when the strangeCombos trend row does not match the topic and genre you picked, since the game reads that fit itself

## 1.0.13

- The calculator now warns when a large or AAA game is set on Gameling, Vena Gear, grPhone, PPS or GS, which Game Dev Tycoon refuses in Game Setup
- The calculator now warns when MMO is ticked on a small or medium game, which Game Dev Tycoon refuses in Game Setup

## 1.0.12

- Recently-hired staff now says your own character never counts as a fresh hire, whatever it has shipped

## 1.0.11

- Fixed the Calculator marking a mission weighted 0.8 with a minus, where Game Dev Tycoon marks it with a plus
- Fixed the Calculator leaving a mission weight unmarked when a second genre blends it just under 0.8, which still takes the odd-focus penalty
- Fixed the rescue warning and the copied report calling the pity-floor a 6 to 7.7 band, when your team size, recent hires, bugs and weak fits move it well below 6

## 1.0.10

- Fixed the Slider Suggester telling you its own RPG, Strategy and Casual sliders miss the balance bonus, when those sliders earn the +0.1
- Fixed the Slider Suggester warning of the unbalanced penalty on its own Action sliders, which the game does not penalise
- Fixed the Slider Suggester legend giving the 20 % and 40 % thresholds as slider numbers, when they are shares of the stage
- Fixed the Slider Suggester legend putting the odd-focus line at a weight of 0.7, when anything under 0.8 takes it
- Fixed the warning marker on a Slider Suggester mission card missing a mixed-genre weight between 0.7 and 0.8

## 1.0.9

- Fixed the Perfect Combos T↔A column not saying a fit of 0.7 or below halves the score above 0.6, which the T↔G column already said
- Fixed the Perfect Combos note saying fits of 0.0 are left out, when no fit in the game is ever below 0.6
- Fixed the Perfect Combos P↔G and P↔A tooltip giving the range as 0.0 to 1.0, when it is 0.6 to 1.0
- The verified badge now carries the date of the latest check against the game's own code

## 1.0.8

- Fixed "Where does the score come from?" saying only a poor Topic/Genre fit halves the score above 0.6, when a poor Topic/Audience fit does it too
- Fixed "Where does the score come from?" leaving out the slider bonus for one well-fitting mission and the penalty for none at all
- Fixed "Where does the score come from?" saying an MMO only doubles the odd-slider penalty, when it doubles every slider penalty
- Fixed "Where does the score come from?" saying a score of 9 can still be dropped at random when nobody was hired recently
- Fixed "Where does the score come from?" saying the fourth reviewer can still be marked down with two matched experts on the game
- Fixed GOLDEN-RATIO BREAKER appearing on games the game itself does not penalise, and staying away from ones it does
- Fixed "What's wrong & how to fix it" asking for five engine parts on an AAA game, when it is one graphics engine at level 5
- Fixed "What's wrong & how to fix it" overstating what a missing AAA expert costs by ten times

## 1.0.7

- Fixed the notes saying an AAA game needs 2 experts, when 3 are needed to avoid the score penalty
- Fixed the Topic & Genre Library saying only 0.6 and below is penalised, when 0.7 is penalised too
- Fixed the Topic & Genre Library listing three of the five values a Topic/Genre or Topic/Audience fit can take
- Fixed the notes saying every unimportant slider above 40% costs the same, when three or more cost nothing
- Fixed the notes pointing you at a file the download does not contain
- The notes now say that an expansion pack never takes the same topic and genre penalty

## 1.0.6

- Fixed the score freezing on its last value when every genre or every audience was locked in the Topic & Genre Library
- Fixed the Game Setup genre dropdown going blank with no explanation when every genre was locked
- The score now says to open the Topic & Genre Library when no genre or no audience is unlocked
- Fixed the "no topics unlocked" and "no audiences unlocked" messages pointing at a tab that does not exist
- Fixed the platform list offering platforms the grid still had disabled after typing an in-game month or week past its limit
- Fixed Auto-suggest optimal filling in the wrong slider values when every genre was locked
- Fixed the Slider Suggester showing a blank genre after opening its tab with every genre locked
- Fixed REPORT ISSUE saying COPIED when the clipboard was blocked and nothing had been copied
- Fixed the copied report printing an in-game month or week the score was not calculated for
- Fixed RESET doing nothing after a damaged saved form state, which left no way to clear it

## 1.0.5

- A new tick box under Reference topScore says a past game set a top score the numbers above do not show, which opens the low-score pity floor.
- The calculator now warns when you pick more than three platforms, which no real Game Dev Tycoon release can do.
- The calculator now warns when Recently-hired staff is larger than Team size, which the game never counts.

## 1.0.4

- Fixed the predicted score on games released for more than ten platforms at once, where a focus bonus could be counted or missed by mistake.
- The strange-combinations trend now says it reads your main genre only, so a second genre no longer sends you to the wrong option.

## 1.0.3

- The calculator now opens from your own drive with no internet connection.
- Fixed the Back-solve topScore window staying on screen with Cancel doing nothing.
- Fixed the score for a game made before your first top-rated game, where the low-score pity floor was skipped.
- Fixed the predicted score being pushed up to 1.00 when the game itself records it lower.
- Fixed the reviewer spread drawing its scores the wrong way round.
- Fixed Engine techLevel accepting values above 7, which no graphics engine in the game reaches.
- The expert count is now capped at the number of missions this topic and genre can actually have an expert on.
