Project file: **/Libraries/P2P3/CryptoWorker/CryptoWorker.as3proj**

The following classes form the core of the extended SRA cryptosystem encapsulated in a concurrent process (Worker). Although the cryptosystem may be used in a non-concurrent process, this is likely to produce a script timeout exception at high CB lengths and is therefore not recommended.

The compiled cryptosystem is required by a number of parent modules and will cause compile-time errors if missing or corrupted.

IMPORTANT: An undocumented problem exists when compiling Workers in debug mode so be sure to select "Release" from the configuration pulldown at the top of the FlashDevelop window before compiling.

**CLASSES**

Main.as - /Libraries/P2P3/CryptoWorker/src/crypto/Main.as

[RNG](https://github.com/monicanagent/cypherpoker/wiki/RNG.as) - /Libraries/P2P3/CryptoWorker/src/crypto/RNG.as

[BigInt](https://github.com/monicanagent/cypherpoker/wiki/BigInt.as) - /Libraries/P2P3/CryptoWorker/src/crypto/math/BigInt.as

[EulerTotient](https://github.com/monicanagent/cypherpoker/wiki/EulerTotient.as) - /Libraries/P2P3/CryptoWorker/src/crypto/math/EulerTotient.as

[CryptoWorkerCommand](https://github.com/monicanagent/cypherpoker/wiki/CryptoWorkerCommand.as) - /Libraries/P2P3/P2P3E/src/p2p3/workers/CryptoWorkerCommand.as

[WorkerMessage](https://github.com/monicanagent/cypherpoker/wiki/WorkerMessage.as) - /Libraries/P2P3/P2P3E/src/p2p3/workers/WorkerMessage.as

[ISRAKey](https://github.com/monicanagent/cypherpoker/wiki/ISRAKey.as) - /Libraries/P2P3/CryptoWorker/src/crypto/interfaces/ISRAKey.as

[SRAKey](https://github.com/monicanagent/cypherpoker/wiki/SRAKey.as) - /Libraries/P2P3/CryptoWorker/src/crypto/SRAKey.as

[SRA](https://github.com/monicanagent/cypherpoker/wiki/SRA.as) - /Libraries/P2P3/CryptoWorker/src/crypto/SRA.as