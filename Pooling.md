##### Table of Contents  
* [Official Pools](#official-chia-pools)  
* [Unofficial Pools](#unofficial-chia-pools)  
* [Flax Pools](#flax-pools)  

# Official Chia Pools

Currently [under development](https://github.com/guydavis/machinaris/issues/131), but available in the [test release](https://github.com/guydavis/machinaris/wiki/Releases).

## Pre-requisites:

In order to join a pool, you need at least 1 mojo (0.000000000001 XCH) Copy your wallet address from the “Wallet” page. Request some mojos from https://faucet.chia.net/

## Setup and Config

Setup and configuration is currently CLI-only. I am looking to automate this through the Machinaris WebUI soon.

When configuring the plotter, please note these important plotting settings, first two are available from the Wallet page.
* farmer_pk: YOUR_FARMER_PUBLIC_KEY (always required)
* pool_pk: YOUR_POOL_PUBLIC_KEY (*comment this out* if portable pool plotting)
* pool_contract_address: YOUR_POOL_CONTRACT_ADDRESS (required if portable pool plotting)

To get your own contract address with your preferred pool, for now enter:

```
docker exec -it machinaris bash
chia plotnft create -u https://my.fave.pool.org -s pool
chia plotnft show
```
Replace above https://my.fave.pool.org with the address of your preferred pool, following their instructions.  

Take the `pool contract puzzle` from the show output above and save it into the Settings | Plotting page as the `pool_contract_address`.  Be sure to comment out the `pool_pk` value as that is for solo-plotting.

## Examples

Machinaris is independent of pooling provider.  The following are provided as examples only and are *NOT* an endorsement.  Select your own preferred pool!

* [Space Pool](https://blog.pool.space/get-an-early-start-with-space-pool-mainnet-8855348826a0) - early setup steps
* [XCH Pool](https://xchpool.org/guide-to-chia-farming/) - early setup steps

# Unofficial Chia Pools
Honestly, I've never used unofficial pools such as Hpool.  However, my understanding from user reports is that any plots created by Machinaris can be used by such unofficial pools to farm.  You may just need to change owner and permissions on the final plots for their farming software to farm the plots.

# Flax Pools
None that I know of.  With a netspace-size currently (2021-07-05) at 20x smaller than Chia's and ETW measured in days, not months, pooling is not as critical for Flax.