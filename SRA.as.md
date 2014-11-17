Contains the core cryptographic operations of the extended SRA cryptosystem. The SRA class makes use of: [RNG](https://github.com/monicanagent/cypherpoker/wiki/RNG.as), [BigInt](https://github.com/monicanagent/cypherpoker/wiki/BigInt.as), [EulerTotient](https://github.com/monicanagent/cypherpoker/wiki/EulerTotient.as), and [SRAKey](https://github.com/monicanagent/cypherpoker/wiki/SRAKey.as).

The SRA class may be be used in single-threaded environments but will likely produce script timeout errors at higher CB lengths.

Source code and inline documentation: https://github.com/monicanagent/cypherpoker/blob/master/Libraries/P2P3/CryptoWorker/src/crypto/SRA.as