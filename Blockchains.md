The blockchain (and wallet) databases are 

## Blockchain Sync

## Blockchain Import

Alternatively, for users migrating to Machinaris from another Chia installation, it is possible to use your synced blockchain database instead.  After initially launching Machinaris the first time, just stop the `machinaris` container and then:
```
rm -rf ~/.machinaris/mainnet/
cp /path/to/your/mainnet  ~/.machinaris/
```
Then start the Machinaris container again.  The Chia farming services will use the blockchain and wallet dbs that you have copied over above, also saving days of syncing time.

## Blockchain Download

sljdfksdf