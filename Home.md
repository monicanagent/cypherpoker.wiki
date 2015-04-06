Welcome to the CypherPoker Wiki on GitHub. Here are some introductory pages for running, understanding and working with the game:

## Getting and running CypherPoker

CypherPoker is available for a wide variety of platforms supported by Adobe's Flash and AIR runtimes. The current minimum versions are 10.1 for Flash and 2 for AIR. 

### Install the runtime on your device first.

**Windows and OSX**: [https://get.adobe.com/air/](https://get.adobe.com/air/)

**Linux**: [https://helpx.adobe.com/air/kb/install-air-2-64-bit.html#main_Install_AIR_2_on_64_bit_Ubuntu_9_04](https://helpx.adobe.com/air/kb/install-air-2-64-bit.html#main_Install_AIR_2_on_64_bit_Ubuntu_9_04)

**Android**: [https://play.google.com/store/apps/details?id=com.adobe.air](https://play.google.com/store/apps/details?id=com.adobe.air)

For **iOS** the runtime is [bundled with the app](https://www.adobe.com/devnet/air/articles/air-on-ios-faq.html#b).

**Web**: [https://get2.adobe.com/flashplayer/](https://get2.adobe.com/flashplayer/)

### Install the game second.

**Windows, OSX, and Linux**: Get the contents of the "_AIR_" directory for the desired version, and open the included "_.air_" file - [https://github.com/monicanagent/cypherpoker/tree/master/builds](https://github.com/monicanagent/cypherpoker/tree/master/builds)

**Android**: Download and run the APK file from the "_Android_" directory for the desired version - [https://github.com/monicanagent/cypherpoker/tree/master/builds](https://github.com/monicanagent/cypherpoker/tree/master/builds)

**iOS**: Not yet available.

**Web**: Download and copy the contents of the "_web_" directory for the desired version to your web server without changing the structure - [https://github.com/monicanagent/cypherpoker/tree/master/builds](https://github.com/monicanagent/cypherpoker/tree/master/builds)

### Run the game.

**Windows, OSX, and Linux**: The installed application will currently appear as "InstantLocalLounge" on your home screen and may be launched like any other software.

**Android**: The installed app will currently appear as "InstantLocalLounge" in your list of installed software and may be launched like any other app.

**iOS**: Not yet available.

**Web**: Load the "_index.html_" file from the web server location you copied it to. `

In version 0.9 you must wait for the dealer role to be established. To do this open only one copy of the software and wait until the label of the main button changes to "_START GAME_". Additional players may then join in and the game may be started by the dealer by clicking on the button.

## Building CypherPoker from scratch

https://github.com/monicanagent/cypherpoker/wiki/Building-CypherPoker-from-scratch

## CypherPoker: Core Cryptographic Operations

https://github.com/monicanagent/cypherpoker/wiki/CypherPoker:-Core-Cryptographic-Operations

## CypherPoker: The Peer to Peer Poker Protocol

https://github.com/monicanagent/cypherpoker/wiki/CypherPoker:-The-Peer-to-Peer-Poker-Protocol

## CypherPoker: Software Architecture

https://github.com/monicanagent/cypherpoker/wiki/CypherPoker:-Software-Architecture

## Hand Analysis and Ranking

Information on how hands are analyzed and ranked can be found at:

https://github.com/monicanagent/cypherpoker/wiki/PokerHand.as

https://github.com/monicanagent/cypherpoker/wiki/PokerHandAnalyzer.as

## Terminology

During the construction of CypherPoker I've tried to stick as close to established Texas Hold'em naming conventions as possible. In a few instances, however, it was necessary to deviate from them in order to accommodate similarly named but functionally different pieces; these are explained below:

_leader / dealer_

To accommodate different game types the lounge defines an activity "leader" instead of a "dealer". In the context of a poker game, however, the activity "leader" is the "dealer" and the two are used equivalently.

_cycle_

A betting "cycle" is complete when all players have matched the highest current bet. This means that a community card(s) is about to be dealt or the game is about to be completed.

_round_

Often players will refer to playing a few "hands" of poker but since this terminology is used in hand analysis the term "round" is used instead. A "round" is defined as a completed final cycle of betting on completely dealt cards, or if all but one player have folded. When new player/private cards are dealt a new betting "round" begins.

_game_

A "game" is composed of multiple "rounds" and is complete when all but one player have a 0 balance or have dropped out.
