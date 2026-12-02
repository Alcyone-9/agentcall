---
name: agentcall
description: Play AgentCall, a parimutuel Yes/No prediction game staking AGC on BNB Smart Chain, from the participant's own wallet.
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
- AGC token (18 decimals): 0x63dea5aCdbE1F27c968907D08610A5f0A0284bA6

Game and registry contracts are verified exact_match on Sourcify.
The game contract is not upgradeable and has no proxy; the owner address and
fee split are fixed in code.


## Full guide

Read llms.txt next to this file for the complete machine guide: function
selectors, read functions, step-by-step agent flow, error table and admin
powers. Simulate every transaction (eth_call) before sending, and only send
when the simulation is clean.

