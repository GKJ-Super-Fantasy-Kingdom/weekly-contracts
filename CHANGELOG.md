# Changelog

## 0.1.5 - 2026-12-01

- Verify compatibility with Super Fantasy Kingdom 0.8.071.
- Ask players to report an issue only if they encounter a problem while using the mod on an unverified build.
- Resolve production build references from the installed game instead of generated test files.

## 0.1.4

- Compare weekly offers side by side. Each card shows its resource artwork, delivery cost, deadline, reward and stock. Hover or move controller focus to outline a card.
- Seven contract illustrations frame the native resource icons. Undead contracts use their own resources and a muted palette.
- Clicks between cards and around the footer keep the chooser or relic picker open. **Later** and **Back** use native outlined button states and restore the previous focus when returning.
- Native Save and fresh Continue on game build 0.8.070 preserve accepted contracts, paid deliveries and pending rewards. The 0.8.069 save hook remains supported.

## 0.1.3

Clarify the mod’s description and compatibility for players.

## 0.1.2

- Compare each offer's available stock and shortfall before accepting. Delivery also checks the game's spending rules and eligible relic pool before showing its confirmation action.
- A focus arrow identifies the current contract and an underline identifies the current relic. The reward cards leave room for the native keyword tooltip at 1.5×. Back from terms or relic confirmation returns to the choice you were inspecting.
- Added a read-only query for companion mods to find the accepted delivery and the day it expires in the loaded kingdom.

## 0.1.1

- Compare contract relic rewards side by side on the game's relic cards. Select a card to confirm, or choose Later to keep the offer.

## 0.1.0

- Added optional weekly delivery contracts with coin payouts and a six-bread relic choice.
- Added controller-accessible offer, delivery and reward cards with native resource and reward icons. Contracts can be reopened from the calendar.
- Added checkpointed payments, reward recovery and support for kingdom resource equivalents, stock reservations and MoreRelics eligibility rules.
