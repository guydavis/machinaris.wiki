*Start a [Discussion](https://github.com/guydavis/machinaris/discussions) or join our [Discord](https://discord.gg/mX4AtMTt87) for support and to help out.*

The Summary table shows a terse display of each blockchain being farmed.  Columns include:
* Blockchain: The name of the blockchain such as 'chia', 'flax', etc.
* Status: The state of your blockchain such as Synced, Syncing, Not Synced, Offline, etc.
* Height: The current height of the blockchain in your local database file.
* Plots: The total count of plots you are farming on this blockchain.
* Workers: The number of online workers (out of total) either farming or harvesting your plots.  Note, a fullnode is also included in this count, but plotter-only workers are not included.
* Max Resp.: The maximum harvester response time to a blockchain challenge in seconds in **recent** challenges (past minutes).  See Alerts page for longer time periods.
* Partials: The number of partial proof submissions to your pools in the past day, on a per hour basis.
* ETW: The estimated time to win a block, based on your plot count and the current netspace of the blockchain.  Emphasis on **estimated**.
* Effort: The current effort spent to farm a block.  Time since last block (else oldest plot) over the current "Estimated Time to Win" as a percentage.
* Wallet: The sum of blockchain coins in your wallet plus any in your cold wallets.
* EDV: Estimated daily value of coins farmed given your total plots size, the blockchain netspace, rewards per block, and blocks per day.
* EDV (fiat$): Using recent coin price in $USD from [AllTheBlocks](https://alltheblocks.net) if available, converts your EDV to **ESTIMATED** value fiat value, based on [CoinGecko exchange rates](https://www.coingecko.com/) of your local currency to $USD.  This estimate is **not a guaranteed value** as the true value is only known when you sell on an exchange.

Learn more about Machinaris on the [home page of the wiki](https://github.com/guydavis/machinaris/wiki).