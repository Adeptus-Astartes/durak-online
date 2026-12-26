# Durak Online

Developed the classic card game to desktop and mobile browsers. Players could face a friend at a private table, join a public match, or play against an AI opponent.

This archive includes desktop and mobile gameplay and some mock data, the admin dashboard, and a promotional image.

## Technology

The client used React, MobX, and Vite. A Node.js server handled matches over Socket.IO, with Express for the HTTP API and PostgreSQL for storage.

## A match from both sides

The goal is to empty your hand before your opponent. A randomly selected card determines the trump suit at the start of each game.

In the screenshot above, diamonds are trump. The defender can beat the six of spades with the nine of spades, but only a higher diamond can beat the six of diamonds. With no diamonds in hand, the defender has to pick up the cards.

## Mobile gameplay

<table>
  <tr>
    <th width="25%">Home</th>
    <th width="25%">Deal</th>
    <th width="25%">Match</th>
    <th width="25%">Victory</th>
  </tr>
  <tr>
    <td width="25%"><a href="docs/mobile/home.jpeg"><img src="docs/mobile/home.jpeg" alt="Durak home screen in Telegram" width="100%"></a></td>
    <td width="25%"><a href="docs/mobile/preview.gif"><img src="docs/mobile/preview.gif" alt="Animation of the opening deal and first defense" width="100%"></a></td>
    <td width="25%"><a href="docs/mobile/match.jpeg"><img src="docs/mobile/match.jpeg" alt="Cards fanned out below a table with several attacks in play" width="100%"></a></td>
    <td width="25%"><a href="docs/mobile/victory.jpeg"><img src="docs/mobile/victory.jpeg" alt="Victory message with a 0.095 TON reward" width="100%"></a></td>
  </tr>
</table>

## Setting up a match

Players could join an open table, start a fast game, or create a private match and choose the stake. Hosts could invite a friend with a share link or QR code. For games that used TON, players could connect a mobile wallet through TON Connect.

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