# Durak Online

Developed the classic card game to desktop and mobile browsers. Players could face a friend at a private table, join a public match, or play against an AI opponent.

This archive includes desktop and mobile gameplay and some mock data, the admin dashboard, and a promotional image.

![Defending against two sixes with diamonds as trumps and six cards in hand](docs/desktop/defense.png)

## A match from both sides

The goal is to empty your hand before your opponent. A randomly selected card determines the trump suit at the start of each game.

In the screenshot above, diamonds are trump. The defender can beat the six of spades with the nine of spades, but only a higher diamond can beat the six of diamonds. With no diamonds in hand, the defender has to pick up the cards.

## Mobile gameplay

| Home | Opening deal and defense | Mid-game | Victory |
| --- | --- | --- | --- |
| [![Durak home screen in Telegram](docs/mobile/home.jpeg)](docs/mobile/home.jpeg) | [![Animation of the opening deal and first defense](docs/mobile/preview.gif)](docs/mobile/preview.gif) | [![Cards fanned out below a table with several attacks in play](docs/mobile/match.jpeg)](docs/mobile/match.jpeg) | [![Victory message with a 0.095 TON reward](docs/mobile/victory.jpeg)](docs/mobile/victory.jpeg) |

## Setting up a match

Players could join an open table, start a fast game, or create a private match and choose the stake. Hosts could invite a friend with a share link or QR code. For games that used TON, players could connect a mobile wallet through TON Connect.

| Available games | Create a game |
| --- | --- |
| [![Open tables with options to join or start a fast game](docs/desktop/lobby.png)](docs/desktop/lobby.png) | [![Game settings with a private table option and a stake slider](docs/desktop/create-game.png)](docs/desktop/create-game.png) |

| Game invitation | TON wallet connection |
| --- | --- |
| [![Waiting room with a QR code and a share button for inviting a friend](docs/desktop/invitation.png)](docs/desktop/invitation.png) | [![TON Connect QR code and supported mobile wallets](docs/desktop/ton-wallet.png)](docs/desktop/ton-wallet.png) |

*The QR codes are part of the archived screenshots. Please don’t scan them.*

## At the table

Players could send eight emoji reactions, even before the first deal. The dealing animation showed cards moving from the deck into each player’s hand.

| Emoji reactions | Dealing animation |
| --- | --- |
| [![Eight emoji reactions above the Get Ready button](docs/desktop/reactions.png)](docs/desktop/reactions.png) | [![Cards in midair during the opening deal](docs/desktop/dealing.png)](docs/desktop/dealing.png) |

| Add to the attack | Win the match |
| --- | --- |
| [![Dragging another queen onto the table while the Pass button is available](docs/desktop/attack.png)](docs/desktop/attack.png) | [![Victory screen showing a reward of 285 coins](docs/desktop/victory.png)](docs/desktop/victory.png) |

## Beyond the table

Daily bonuses grew from 100 coins on day one to 1,000 on day seven. The global leaderboard showed wins, games played, and win rates.

| Daily bonus | Global leaderboard |
| --- | --- |
| [![Seven days of coin rewards with the first bonus ready to claim](docs/desktop/daily-bonus.png)](docs/desktop/daily-bonus.png) | [![Player rankings with wins, total games, and win rates](docs/desktop/leaderboard.png)](docs/desktop/leaderboard.png) |

The game also supported Telegram Mini Apps and let players switch languages.

## Admin dashboard

The overview brought daily active users, match activity, and financial metrics together. Admins could select a reporting period and export the data as CSV.

[![Dashboard overview with daily totals, hourly activity, and player win rate against bots](docs/admin/overview.png)](docs/admin/overview.png)

| Finances | Games |
| --- | --- |
| [![Hourly deposits, withdrawals, and revenue in GRAM](docs/admin/finances.png)](docs/admin/finances.png) | [![Hourly matches against players and bots, alongside the win rate against bots](docs/admin/games.png)](docs/admin/games.png) |

## Advertising

[![Durak ad featuring the game logo on a phone surrounded by cryptocurrency coins](docs/ads/durak.jpeg)](docs/ads/durak.jpeg)

## Technology

The client used React, MobX, and Vite. A Node.js server handled matches over Socket.IO, with Express for the HTTP API and PostgreSQL for storage.
