##### Table of Contents  
* [Official Pools](#official-chia-pools)  
* [Unofficial Pools](#unofficial-chia-pools)  
* [Flax Pools](#flax-pools)  

# Official Chia Pools

Currently [under development](https://github.com/guydavis/machinaris/issues/131), but available in the [test release](https://github.com/guydavis/machinaris/wiki/Releases). Check out this [list of pools](https://chiapool.directory/) to compare.

## Pre-requisites:

In order to join a pool, you need at least 1 mojo (0.000000000001 XCH) Copy your wallet address from the “Wallet” page. Request [some mojos from a faucet](https://faucet.chia.net/).

## Setup and Config

View the 'Settings | Pools' page to change your Chia pools selection.  

![Settings](https://raw.githubusercontent.com/guydavis/machinaris-unraid/master/docs/img/chia_pools_settings.png)

Initially, you are self-pooling.  To join a pool and create portable plots, select your [preferred pool](https://chiapool.directory/).  When ready, enter your selected pool's URL into the form shown above, and select the 'Connect to pool' option.  Then click Save and confirm the transaction.

Depending on how quickly the transaction to join the pool propagates on the blockchain, you may need to refresh the page every few minutes, until you see a successful PlotNFT created, joined to your pool.

When ready, switch to the Settings | Plotting page, and note that the following public keys should have been auto-populated into the plotman.yaml.

When configuring the plotter, please note these important plotting settings, first two are available from the Wallet page.
* farmer_pk: YOUR_FARMER_PUBLIC_KEY (always required)
* pool_pk: YOUR_POOL_PUBLIC_KEY (*comment this out* if portable pool plotting)
* pool_contract_address: YOUR_POOL_CONTRACT_ADDRESS (required if portable pool plotting)




# Unofficial Chia Pools
Honestly, I've never used unofficial pools such as Hpool.  However, my understanding from user reports is that any plots created by Machinaris can be used by such unofficial pools to farm.  You may just need to change owner and permissions on the final plots for their farming software to farm the plots.

# Flax Pools
None that I know of.  With a netspace-size currently (2021-07-05) at 20x smaller than Chia's and ETW measured in days, not months, pooling is not as critical for Flax.