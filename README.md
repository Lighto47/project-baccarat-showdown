♦Baccarat Showdown♠

Version: 1.5.6I Release
Author: Thành Quang (Lighto)

Baccarat Showdown is not just another Baccarat game. It combines the classic rules of Baccarat with strategic mechanics, creating a unique experience where luck meets tactical play. The entire game is packed into a single HTML file, playable directly in any modern browser.



> 📝 Note: This is an offline browser game. All balances and achievements are reset whenever you reload or close the game.




---

🚀 Key Features

Classic & Extended Baccarat

Standard bets: Player, Banker, Tie, Player Pair, Banker Pair.

Side bet: Dragon Bonus with payouts up to x30.


Unique "Showdown" System

Inventory: Both Player and Dealer have their own stash of cards.

Swap: Dealer may “cheat” by swapping cards; you can counter with auto-swaps.

Snatch: If the Dealer slips, you can grab the dropped card and gain an extra swap turn.


Dynamic Dealer AI

Adjusts swap rate based on balance and in-game events.

Becomes riskier when in heavy loss.


Achievements System

Unlock special milestones and earn bonus cards.


Special Events

Boosted Pairs: Randomly increases Pair bet payout.

Joker Event: Rare — resets the game state and redistributes balances.


Developer Console

Powerful commands to tweak game balance, force outcomes, add cards, and more.


Autobet System

Supports Martingale, Reverse Martingale, Flat, Random.

Configurable stop-loss and stop-win.


Minimalist Design

Everything in one .html file.

Download → Open → Play.




---

🎮 How to Play

1. Objective

Predict whether Player or Banker will have the total closest to 9.

2. Basic Rules

Betting: Place chips on Player, Banker, Tie, Player Pair, Banker Pair, or Dragon Bonus.

Dealing: Both sides get 2 cards.

Third Card Rule: Follows standard Baccarat drawing rules.

Scoring:

2–9 = face value.

Ace = 1.

10, J, Q, K = 0.

Total = rightmost digit of the sum (e.g., 7+8=15 → 5 points).



3. Showdown Mechanics

Inventory: Player starts empty; Dealer starts with 6 cards.

Dealer Swaps: Dealer may cheat to improve outcome.

Player Swaps: System auto-swaps if beneficial to your bet.

Snatch Chance: 15% chance to steal cards when Dealer slips.



---

🏆 Achievements

Achievement	Unlock Condition

Fallen Angel	Place your very first bet
Caught Red-Handed!	Catch the Dealer cheating 3 times
Hot Streak	Win 5 rounds in a row (excluding Tie)
VIP Guest	Reach a total bet turnover of 100,000,000đ
Bankrupt the House!	Make the Dealer’s balance go negative
Dollar Millionaire	Reach a balance of 100,000,000đ
Prophet	Win 5 Tie bets
The Heist of the Century	Snatch 10 cards from the Dealer
Swap Master	Use all 3 swaps and win the round
Awakened Dragon	Win a Dragon Bonus with a 9-point difference



---

💻 Console Commands

Command	Description

/help	List all available commands
/clear	Clear console screen
/home	Return to lobby
/aha	Trigger Joker event, redistribute balances
/xray vision <true/false>	Toggle X-Ray mode to see hidden cards
/set <target> <value>	Set in-game values (e.g., /set p_balance 1000000)
/give <p/d> <card> [count]	Add cards to inventory (e.g., /give p rand_card 3)
/clearinv <p/d>	Clear inventory
/debug <cmd> <val>	Debug commands (e.g., force_win p, gamespeed 2)
/autobet <params>	Start auto-betting (e.g., /autobet amount=50000 strategy=martingale bet_on=banker stopwin=1000000)



---

🛠️ Tech Stack

HTML5

CSS3 (TailwindCSS)

JavaScript (ES6+) — pure Vanilla JS, no frameworks

Tone.js for audio effects



---

⚙️ Installation & Run

1. Download the .html file.


2. Open with any modern browser (Chrome, Firefox, Edge, Safari).


3. Enjoy the game instantly.