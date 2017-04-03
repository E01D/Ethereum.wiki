# Geth & Smart Contract Troubleshooting

This is where I will post problems & solutions I run across when creating Smart Contracts with Solidity, Geth, and Nethereum. Feel free to add to the list, but please keep the heading sections in numerical order. If my solution did not work for you, please let me know at bennett.farley@e01d.com and I might be able to help you out! Good luck developers!

## Problem 1: Geth Stuck at "starting server"

I have had this problem for a couple weeks, but basically your Command Prompt will not initialize past "Starting Server" and Geth will throw several errors in the logs. I tried reinstalling Geth, deleting and adding firewall ports, but finally I read a Stackoverflow article that fixed the issue. Here is what would happen if I just started Geth normally:

```
C:\Users\Bennett Farley\Desktop\geth-alltools-windows-amd64-1.5.9-a07539fb (1)\geth-alltools-windows-amd64-1.5.9-a07539fb>geth.exe
I0403 11:00:24.504329 node/config.go:445] Failed to start Ledger hub, disabling: libusb: not found [code -5]
I0403 11:00:24.505333 cmd/utils/flags.go:613] WARNING: No etherbase set and no accounts found as default
I0403 11:00:24.506334 ethdb/database.go:83] Allotted 128MB cache and 1024 file handles to C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:00:24.557703 ethdb/database.go:176] closed db:C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:00:24.558682 node/node.go:176] instance: Geth/v1.5.9-stable/windows/go1.7.4
I0403 11:00:24.558682 ethdb/database.go:83] Allotted 128MB cache and 1024 file handles to C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:00:24.584751 eth/backend.go:187] Protocol Versions: [63 62], Network Id: 1
I0403 11:00:24.584751 eth/backend.go:215] Chain config: {ChainID: 1 Homestead: 1150000 DAO: 1920000 DAOSupport: true EIP150: 2463000 EIP155: 2675000 EIP158: 2675000}
I0403 11:00:24.585753 core/blockchain.go:219] Last header: #6 [1f1aed8e…] TD=120116547579
I0403 11:00:24.585753 core/blockchain.go:220] Last block: #6 [1f1aed8e…] TD=120116547579
I0403 11:00:24.586756 core/blockchain.go:221] Fast block: #6 [1f1aed8e…] TD=120116547579
I0403 11:00:24.586756 p2p/server.go:340] Starting Server
``` 
The Command Prompt would just sit here. Instead, type ```geth --nat=none```.

The Prompt will now be fixed and should look like this:
``` 
C:\Users\Bennett Farley\Desktop\geth-alltools-windows-amd64-1.5.9-a07539fb (1)\geth-alltools-windows-amd64-1.5.9-a07539fb>geth --nat=none
I0403 11:02:35.469568 node/config.go:445] Failed to start Ledger hub, disabling: libusb: not found [code -5]
I0403 11:02:35.469568 cmd/utils/flags.go:613] WARNING: No etherbase set and no accounts found as default
I0403 11:02:35.471551 ethdb/database.go:83] Allotted 128MB cache and 1024 file handles to C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:02:35.528701 ethdb/database.go:176] closed db:C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:02:35.530718 node/node.go:176] instance: Geth/v1.5.9-stable/windows/go1.7.4
I0403 11:02:35.532724 ethdb/database.go:83] Allotted 128MB cache and 1024 file handles to C:\Users\Bennett Farley\AppData\Roaming\Ethereum\geth\chaindata
I0403 11:02:35.559298 eth/backend.go:187] Protocol Versions: [63 62], Network Id: 1
I0403 11:02:35.560308 eth/backend.go:215] Chain config: {ChainID: 1 Homestead: 1150000 DAO: 1920000 DAOSupport: true EIP150: 2463000 EIP155: 2675000 EIP158: 2675000}
I0403 11:02:35.563310 core/blockchain.go:219] Last header: #6 [1f1aed8e…] TD=120116547579
I0403 11:02:35.563310 core/blockchain.go:220] Last block: #6 [1f1aed8e…] TD=120116547579
I0403 11:02:35.565326 core/blockchain.go:221] Fast block: #6 [1f1aed8e…] TD=120116547579
I0403 11:02:35.567320 p2p/server.go:340] Starting Server
I0403 11:02:35.607873 p2p/discover/udp.go:227] Listening, enode://be9a5dc4b43b94566f7037ac63c1c53bd942096ce4a24c89b58380515ad17938cbafcfc18ed9092d6d774f506069c85da692a13ca3228c701451991b49040eb6@[::]:30303
I0403 11:02:35.608873 p2p/server.go:608] Listening on [::]:30303
I0403 11:02:35.609868 node/node.go:341] IPC endpoint opened: \\.\pipe\geth.ipc
```