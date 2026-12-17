# nsm.shieldedlabs.net

One static page that shows the Zcash NSM Value Balance (ZIP 237) at the chain tip.
It uses the shieldedlabs.net style: tokens, fonts, wordmark and icons come from ShieldedLabs/website (fonts under the SIL OFL, licenses in `fonts/`).

## How it works

The page reads the tip height and the NSM Value Balance from the zecblock API (`/v1/network/accounting`, field `nsmBalanceZat`, from the node's `getblockchaininfo.nsmValueBalanceZat`).
The ZIP 237 seed at NU7 activation (block 3,543,405) is 368.58445520 ZEC. Each block after that adds 60% of its fees (ZIP 235).
From NU8 activation (block 3,685,000) a v7 transaction can also carry a ZIP 233 amount, which the sender removes from circulation by choice.

The two sources come from a second request (`/v1/network/accounting/history?period=1d`): `totals.feesToNsmZat` is the fee removal since NU7, and `zip233.totalZat` with `zip233.transactions` is the voluntary removal since NU8. The page has no transaction parser of its own; v7 parsing is zecblock's.
The page shows the two rows only when seed + fees + voluntary equals `reserve.balanceZat` at the same block. Otherwise it shows one "Removed since NU7" row, balance minus seed.

The page stops with an error from the reissuance height (block 8,939,664), because the balance stops being seed plus removals there.

## Deploy

GitHub Pages serves `main` from the repo root. DNS: `nsm.shieldedlabs.net` CNAME `shieldedlabs.github.io`.
