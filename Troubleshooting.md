# Wallet won't sync
In Windows take the following steps.
Close CoinyeCoin and allow a few seconds for processes to terminate.
1. Navigate to your CoinyeCoin roaming directory (C:\Users\USERNAME\AppData\Roaming\CoinyeCoin)
2. Delete your blocks, chainstate, database folders; as well as blkindex.dat - DO NOT DELETE wallet.dat
Restart CoinyeCoin, it will connect to nodes and begin downloading the blockchain again.  Sometimes, for whatever reason things can be wonky.  Do not distress!  If this fix doesn't work, submit a bug request and be sure to capture what is in your debug.log file.