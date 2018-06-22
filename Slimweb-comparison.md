_This is a draft, it may contain errors. Please review!_

***




| Technology | Standard browser           | Publishing cost   | Anonymity | Censorship resistance 
| -----------|---------------             | ------            | ---------------| ------------- |
| _Slimweb_ (Web2Web)   | Yes, decentralized gateways| Free[1] / Reward for swarm | Via Tor | Basic (BitTorrent swarm) |
| [Shift](https://shiftnrg.org)      | Yes, centralized/decentralized DNS gateway[3]   | Reward for IPFS pinning  | Via Tor        | No (censorship by swarm operators)
| [Substratum](https://substratum.net) | Yes, centralized DNS gateway| Reward for "node" (per page-view) | Yes (tor-like protocol?) | No (censorship by community governance)
| [Tron](https://tron.network)       | ?                          | Reward for IPFS pinning?  | ?  | ?
| [MaidSafe](https://maidsafe.net)   | No                         | Reward for "vault" swarm  | Yes (own protocol)| Strong (Own protocol) |
| [Datacoin](https://datacoin.info)   | Potentially                | Free[1]             | Via Tor        | Strong (blockchain) 
| [Steem](https://steem.io)      | Yes, decentralized gateways  | Free[2]           | Via Tor        | Strong (blockchain) 
| [ZeroNet](https://zeronet.io)    | No (third-party software)    | Free             | Via Tor       | Basic (BitTorrent swarm)
| [Beaker](https://beakerbrowser.com)     | No (third-party browser)     | Free             | ?             | ? 
| [Freenet](https://freenetproject.org)    | No (third-party software)    | Free             | Yes (own protocol) | Strong (Own protocol)

[1] - mandatory small transaction fee for inscription
[2] - mandatory account creation fee, partially sponsored by project creators
[3] - only publishers using the "official" gateway can use all features 


| Technology | Base technology  | Blockchain usage       | Storage     |
| -----------|---------------   | ------                 | ------------     |
| Slimweb (Web2Web) | BitTorrent (WebTorrent)   | Identifier, data integrity, payment | Own device/Bittorrent swarm, server, blockchain (planned) |
| Shift      | IPFS             | Identifier, payment    | private IPFS swarm |
| Substratum | own protocol     | Payment                | node swarm |
| Tron       | IPFS             | Identifier, payment, smart contracts | IPFS swarm |
| MaidSafe   | own protocol (SAFE)    | Identifier, domain | node swarm |
| Datacoin   | pure blockchain  | Storage                 |  Blockchain |
| Steem      | pure blockchain  | Storage, payment/monetization | Blockchain |
| ZeroNet    | BitTorrent       | No blockchain  | Own device/Bittorrent swarm |
| Beaker     | Dat protocol     | No blockchain  | Own device/Dat swarm |
| Freenet    | own protocol     | No blockchain  | Freenet anonymized swarm |