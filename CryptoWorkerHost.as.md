### CryptoWorkerHost

The CryptoWorkerHost provides a functional interface to the CryptoWorker.

The CryptoWorker may either be operated as a single or a multi-threaded process by the host. The effective number of CryptoWorkerHost instances you can create depends on the host hardware and operating system. Where multi-threading is not available or is disabled, the CryptoWorker operates on the main thread and is therefore not suitable for use with high CB lengths.

All commands and option updates sent from the host to the CryptoWorker are assumed to be asynchronous (events). For ease of use the synchronous, direct, or single-threaded mode also dispatches events rather than returning results directly.

#### Instantiating CryptoWorkerHost

Creating a managed CryptoWorker instance is as simple as creating a new CryptoWorkerHost instance.

`var workerHost:CryptoWorkerHost=new CryptoWorkerHost(true);`

The optional parameter allows you to explicitly disable multi-threading. If multi-threading isn't available on the host hardware this value always defaults to false.

Note that the CryptoWorker.swf file referenced by the CryptoWorkerHost class must be a valid SWF built from the CryptoWorker project. With some modifications to the CryptoWorkerHost this file may also be loaded at runtime but this is not currently supported.

#### Using CryptoWorkerHost

The CryptoWorkerHost includes functions that are closely associated with ones in the CryptoWorker. All functions are invoked asynchronously which means that an event listener is required in order to process responses. Additionally, the CryptoWorker may report debugging or progress throughout and between requests.

The CryptoWorkerHost is responsible for queueing requests when its associated CryptoWorker is busy. Invoking multiple functions immediately must be done with care to ensure that any registered event listeners are capable of dealing with multiple responses from the CryptoWorker. For example, if two discrete functions are invoked sequentually via the CryptoWorkerHost, the registered event listener must be able to deal with both results. Removing an event listener between the invocations may result in a race condition and unexpected results. A better approach is to invoke a discrete function and wait for the response before removing the existing listener, adding a new one, and invoking the next function. An even better approach is to use multiple CryptoWorkerHost instances to carry out multiple discrete operations.

The CryptoWorkerHost doesn't attempt to do any load balancing between itself and other instances so it's advisable to spread requests among available CryptoWorkerHost instances. For example, the functions generateRandom, generateRandomPrime, and generateRandomSRAKey may be distributed among three CryptoWorkerHost instances like this:
	
`var workerHost1:CryptoWorkerHost=new CryptoWorkerHost(true);`<br />
`var workerHost2:CryptoWorkerHost=new CryptoWorkerHost(true);`<br />
`var workerHost3:CryptoWorkerHost=new CryptoWorkerHost(true);`<br />
`workerHost1.addEventListener(CryptoWorkerHostEvent.RESPONSE, this.onGenerateRandom);`<br />
`workerHost2.addEventListener(CryptoWorkerHostEvent.RESPONSE, this.onGenerateRandomPrime);`<br />
`workerHost3.addEventListener(CryptoWorkerHostEvent.RESPONSE, this.onGenerateRandomSRAKey);`<br />
`workerHost1.generateRandom(2048);`<br />
`workerHost2.generateRandomPrime(2048);`<br />
`workerHost3.generateRandomSRAKey(null, false, 2048);`

All three functions are generating 2048-bit values which will require some time to compute. By creating three instance of CryptoWorkerHost we are distributing the discrete function calls evenly between the workers. Instead
of being processed sequentially the requets are fulfilled concurrently and in a shorter amount of time.

Even if using the single-threaded model of operation an application will benefit from this approach by allowing three different event listeners to handle the three discrete calls rather than relying on a single handler.

#### Troubleshooting CryptoWorkerHost

**Problem: CryptoWorker doesn't respond**

One of the most common problems encountered with the CrytpoWorkerHost is a seemingly unresponsive CryptoWorker. Various commands may be issued to the CryptoWorker without error but no response will be received. Additional symptoms may include missing startup status messages (indicating the readiness of the CryptoWorker), and other expected but missing behaviours.

_Solution 1_: Adobe's implementation of Workers appears to conflict with their runtime debugging system. If the CryptoWorker is compiled in "Debug" mode it will not be able to establish communication with the host. Recompile the CryptoWorker in "Release" mode to fix the problem.

_Solution 2_: If you've made changes to the CryptoWorker is't possible that it may be experiencing runtime errors which are not reported from workers. Try fixing the CrytpoWorker in isolation first and then use the CryptoWorkerHosts's debug events (CryptoWorkerHostEvent.DEBUG) to continue debugging in the host.

_Solution 3_: The CryptoWorker may simply be busy with a lengthy operation. Enable progress reporting and listen to the progress events (CryptoWorkerHostEvent.PROGRESS) from the host to monitor the operation. Some operations will report numeric or percentage based progress but where such calculations are not possible a brief "still working" progress is reported at regular intervals.

Source code and inline documentation: https://github.com/monicanagent/cypherpoker/blob/master/Libraries/P2P3/P2P3E/src/p2p3/workers/CryptoWorkerHost.as