**_WORK IN PROGRESS_**

# Economic Policy: Fees and Mining Reward

## Considerations

Most cryptocurrencies rely on 2 important parameters: fees dictating the cost of transacting and block rewards compensating miners for securing the chain. Rewards also play the important role of being the only source of new money creation: the total amount of tokens in existence is the sum of every reward since the genesis block.

No cryptocurrency so far has established a fee market that would allow to fully compensate for block rewards. Even bitcoin, with its fees significantly raising (as of Oct. 2016), is still far from reaching that goal. Given the current block space supply, bitcoin fees would have to raise by at least an order of magnitude, reaching $4 USD. Even then, the stability of the currency when mining is only payed out in fee is questionable [1]. We also note that the security provided by a large hashrate is desirable to all participants in a cryptocurrency's economy, and not only to active transactors.

For all these reasons we favor a _constant reward_ over time, remarking that it asymptotically leads to zero dilution [2].

However, any cryptocurrency needs to protect itself against malicious spamming attacks that would flood the network and bloat storage. Proof of work is an efficient and elegant way to do so but difficult to adopt due to the complex computing ecosystem a cryptocurrency evolves in (from mobile wallets to cheap super-computing). So transaction fees remain the simplest way to protect a blockchain against malicious spam.

By acknowledging that _transaction fees only act as spam prevention_ we gain a framework to gauge how they should be priced: proportionately to the cost incurred by the network when accepting and safekeeping the transaction.

[1] http://randomwalker.info/publications/mining_CCS.pdf
[2] By introducing new currency, each block reward dilutes all existing participants, 