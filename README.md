<p align="center"><img src="assets/nerith-banner.jpg" alt="A sleeping marble goddess lying in still water while a gold line runs level from the setting sun to the moon"></p>

The weekend anchor for tokenized stocks on Robinhood Chain. The exchange sleeps from Friday at 4pm to Monday at 9:30am; the price keeps trading on stock perps. Nerith brings that price on-chain every two hours, open to challenge, and lets a pool charge the bot that waits for Monday for the gap it closes.

[Site](https://nerith.xyz) · [X](https://x.com/nerithhq) · [Code](https://github.com/nerithhq/nerith) · [Contracts](https://robinhoodchain.blockscout.com/address/0x99021Da57717fFB6189ABF1723Ee199dBe79FD02) · [Backtest data](https://github.com/nerithhq/nerith/blob/main/data/backtest.json)

| Part | What it does | What it never does |
|---|---|---|
| MarketClock | Holds every NYSE session as open and close timestamps, so contracts agree on open, overnight and weekend | Rewrite the past: sessions can only be appended |
| KedgeOracle | A reporter locks the stock and its value in USDG at the price they post; a challenger trades against that bundle and posts a bigger one | Take a price nobody could challenge: every report sits open for 15 minutes |
| KedgePool | Constant-product pool whose fee adds most of the gap to the anchor, and a volatility band while the market is shut | Charge the gap to a trade that moves away from the anchor |

**Where it stands**

- Live on Robinhood Chain mainnet for TSLA, with the official Robinhood TSLA token and USDG. All three contracts source-verified (Sourcify exact match): MarketClock [`0x1E55…9793`](https://robinhoodchain.blockscout.com/address/0x1E553e983b88C82230495Ce7339BEB2A99739793), KedgeOracle [`0x9902…FD02`](https://robinhoodchain.blockscout.com/address/0x99021Da57717fFB6189ABF1723Ee199dBe79FD02), KedgePool [`0x1F30…Cf6b`](https://robinhoodchain.blockscout.com/address/0x1F304266b782D6E96727B742722bb3fd4F8FCf6b). The contract names come from the working name, Kedge
- A keeper reports the TSLA anchor every two hours while NYSE is closed: the xyz:TSLA perp mid on Hyperliquid, adjusted by its basis at the last close
- Backtested on 27 real weekends of TSLA, NVDA and SPY: weekend LP loss to arbitrage cut by 48 %, 33 % and 49 % against a flat 0.30 % pool, at an average weekend fee of 0.6 to 1.1 %
- The pool holds no liquidity yet, and the report bundle is small (0.01 TSLA), so the anchor is cheap to move until both grow. Not audited. Nothing here is investment advice

**Logo**

| File | |
|---|---|
| [nerith-logo.png](logo/nerith-logo.png) | 1024×1024, transparent |
| [nerith-logo-512.png](logo/nerith-logo-512.png) | 512×512, transparent |
| [nerith-avatar.png](logo/nerith-avatar.png) | 1024×1024, on black |
| [nerith-avatar-500.png](logo/nerith-avatar-500.png) | 500×500, on black, under 1 MB |
