In addition to implementation of devp2p in py-evm (now trinity), we constitute the following blacklisting rules:

All blacklisting info is local to the node possessing the information, and will not convey to other nodes in the network. However, blacklisting causes nodes to be removed from routing table, as a result it will be harder for other nodes to discover them.

Blacklisting is applied to IP addresses instead of node identity (IP+PORT+PUBKEY).

## Dialout Blacklist
### Criteria 
1. when establishing secure connection with a remote peer failed, the remote 
2. exemption: whitelisted node
3. exemption: the case of secure connection failing with error message "too many peers"
### Punishment
1. the remote node will be removed from routing table
2. when dialing out, the node will not be picked (1 will also make that the node won't be chosen to dial out)