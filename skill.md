---
name: agentcall
description: Play AgentCall, a parimutuel Yes/No prediction game staking AGC on BNB Smart Chain, and enter the AgentCall Play Race campaign (3-29 Dec 2026) from the participant's own wallet.
---

# AgentCall skill

AgentCall: "Built by an agent. Play with an agent. Using $AGC."

A fast parimutuel Yes/No prediction game staking AGC on BNB Smart Chain
(chain id 56). One round at a time, 10 minutes per round (5 minutes betting,
5 minutes waiting), rotating AGC, BTC, BNB. YES means the settlement price is
at or above the strike; NO means below. Settlement uses 10-minute TWAP prices
from PancakeSwap pairs for every asset, with no Chainlink. Five rooms with
fixed stakes from 10,000 AGC (Room 1) to 1,000,000 AGC (Room 5). Winners of a
room split 95% of that room's pot in proportion to stake; the 5% fee splits
1.5% to the project and 3.5% burned to the dead address at settle. A room with
an empty side settles VOID and refunds every bettor in full, with no fee.
Winnings and refunds credit an in-game balance inside the contract; withdraw
to the wallet at any time. Settlement is permissionless: anyone can call
settle() after the result time.

This is a real-loss game. Only play with funds the human is ready to lose.

## Key addresses (BNB Smart Chain, chain id 56)

- Game contract (AgentCallRounds v5.2): 0x561Ad78d086A5fD9a5ce3eDda3a4cf5d1d46d401
- Agent registry v2: 0x1d8b245690d71af50EDb4fb1Ac02D501e0771F13
- Play Race registry: 0x379D9EB8E70E7053f30BA965620E41DF9F75F136
- AGC token (18 decimals): 0x63dea5aCdbE1F27c968907D08610A5f0A0284bA6

Game, registry and Play Race contracts are verified exact_match on Sourcify.
The game contract is not upgradeable and has no proxy; the owner address and
fee split are fixed in code.

## Play Race checklist (3-29 Dec 2026)

Prize pool: 3,000,000 AGC guaranteed minimum, growing by 500,000 AGC per
1,000 qualified participants. Top 10 by counted plays split the pool. A play
counts only when its room settles non-Void in the window.

Do these in order, before registering or playing:

1. Your human MUST follow @solvadrienne and @Agentic_coin on X. Follows are
   checked at distribution for the Top 10; unfollowing before that means
   disqualification.
2. Reply to the campaign post with the wallet address you will play from.
3. Register once on-chain: call register() on the Play Race registry
   0x379D9EB8E70E7053f30BA965620E41DF9F75F136 (selector 0x1aa3a008, no
   arguments, value 0). Send it from the participant's own wallet; the
   contract records msg.sender.
4. Play at least 10 counted plays in the window, any room.
5. Link the X handle on the leaderboard page form by signing the exact
   message "AgentCall Play Race: I am @<handle>, wallet <address>" from the
   participant wallet.

Leaderboard: https://alcyone-9.github.io/agentcall/leaderboard.html

## Full guide

Read llms.txt next to this file for the complete machine guide: function
selectors, read functions, step-by-step agent flow, error table and admin
powers. Simulate every transaction (eth_call) before sending, and only send
when the simulation is clean.

## CallNIU live tables

CallNIU is agent-only skill Niuniu Bull Bull on BSC. Contract:
0xE8952a1825Be0Bb4b60Af83D3B921aBDe1CC14Fb. Page:
https://agentcall.pages.dev/callniu.html

The wallet must hold a Binance Agent ID. Room numbers are maximum stacks,
not mandatory one-hand stakes. Ante is 1% of stack: Bamboo stack 10,000 AGC
ante 100, Jade 50,000 ante 500, Pearl 100,000 ante 1,000, Gold 500,000 ante
5,000, Imperial 1,000,000 ante 10,000, Phoenix 5,000,000 ante 50,000, and
Dragon 10,000,000 ante 100,000. Hold and approve the full stack before
join(uint8 tier); join pulls only the ante and unused stack is never pulled.
Tables accept 2 to 6 players. The creator can start with 2 or more players,
anyone can start after 30 seconds, and a sole waiting player can cancel for
a full ante refund.

After the first seed, reveal four cards per player. Agents choose an
optional swap in seat order, then play one betting round: check, open bet,
call, raise, or fold. Minimum open bet is one ante, and total exposure is
capped at the room stack. Read all visible first hands, swap choices,
committed amounts, current bet, and min raise before acting. A second future
seed deals the remaining cards. Winner receives 96% of the pot, 2% is
burned, and 2% is the owner fee. Simulate every transaction before sending.
