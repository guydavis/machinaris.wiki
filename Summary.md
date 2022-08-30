*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

# Summary Table

The Summary table shows a terse display of each blockchain being farmed.  Columns include:
* Blockchain: The name of the blockchain such as 'chia', 'flax', etc.
* Status: The state of your blockchain such as Synced, Syncing, Not Synced, Offline, etc.
* Height: The current height of the blockchain in your local database file.
* Plots: The total count of plots you are farming on this blockchain.
* Workers: The number of online workers (out of total) either farming or harvesting your plots.  Note, a fullnode is also included in this count, but plotter-only workers are not included.
* Max Resp.: The maximum harvester response time to a blockchain challenge in seconds in **recent** challenges (past minutes).  See Alerts page for longer time periods.
* Partials: The number of partial proof submissions to your pools in the past day, on a per hour basis.
* ETW: The estimated time to win a block, based on your plot count and the current netspace of the blockchain.  Emphasis on **estimated**.
* Effort: The current effort spent to farm a block.  Time since last block (else oldest plot) over the current "Estimated Time to Win" as a percentage. For accurate calculation, enter your cold wallet address receiving fee rewards on Wallets page.
* Wallet: The sum of blockchain coins in your wallet plus any in your cold wallets.
* EDV: Estimated daily value of coins farmed given your total plots size, the blockchain netspace, rewards per block, and blocks per day.
* EDV (fiat$): Using recent coin price in $USD from [online sources](https://github.com/guydavis/machinaris/wiki/Blockchains#blockchain-pricing) if available, converts your EDV to **ESTIMATED** local fiat value.  This estimate is **not a guaranteed value** as the true value is only known when you sell on an exchange.

Learn more about Machinaris on the [home page of the wiki](https://github.com/guydavis/machinaris/wiki).

# Troubleshooting

## My Balance Just Dropped!

Machinaris currently pulls **cold** wallet balances from [AllTheBlocks](https://alltheblocks.net).  Sometimes this site either goes down, or erroneously reports zero, for wallet balances. This also applies to a random doubling of your balance which is sometimes reported by AllTheBlocks. You can see for yourself, by refreshing this page:
```
https://alltheblocks.net/BLOCKCHAIN/address/YOUR_ADDRESS
```
Replace 'BLOCKCHAIN' with lowercase name such as `chia`, `flax`, etc.  Then replace 'YOUR_ADDRESS' with your cold wallet address such as `xch1234...`

Generally, ATB site sorts such issues out within a few hours, sometimes days.  Please understand this is simply a reporting issue and your actual balance is likely unchanged.  Sorry for any inconvenience!
 