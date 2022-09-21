Machinaris includes the excellent [Forktools](https://github.com/Qwinn1/forktools) command-line tools inside each fork container.  To tune your blockchain, update the configuration per worker on the "Settings | Tools" page and click 'Save'.  The Forktools settings will be automatically applied and the blockchain restarted in the container.  Please allow 15 minutes for everything to get going again after a configuration change.

## Target Peer Count

For example, don't change `target_peer_count` directly in the blockchain's config.yaml file.  Instead change `SETFNTARGETPEERCOUNT` on the "Settings | Tools" page. 

Why would I want to change my Target Peer Count?
* Sometimes syncing your blockchain and wallet can take a long time.  If you increase this number to 160 and add as many peer connections as you can find at [AllTheBlocks](https://alltheblocks.net/), [XCHForks](https://xchforks.com), etc... then you *may be able* to increase your sync speed.
* Whenever Chia has a [Dust Storm](https://www.reddit.com/r/chia/comments/qjwyhd/update_from_chia_network_on_the_dust_storm/), then your fullnode may fall out of Farming status, back into Syncing against a number of weak peers.  In that case, you *may want to decrease* your target peer count to 20 or less, then disconnect straggling peers from the Connections page.

## Skip Forktools
Forktools is applied when the container launches, which means a restart of farming services occurs shortly after the container is started.  If you DO NOT want to use Forktools, then you can set env var: `forktools_skip_build` with value `true`.