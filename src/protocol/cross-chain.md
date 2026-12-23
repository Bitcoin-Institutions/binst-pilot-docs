# State Across Several L2s

*Status: proposed. Nothing on this page is deployed. The pilot uses one L2.*

## Problem

An institution may wish to use several networks, or to consult on one network the state of a process executed on another. Two questions must be separated:

- **Reading.** How does a contract or client on network *B* learn the state of an instance on network *A*?
- **Writing.** Can a process advance on more than one network without executing a step twice?

## Reading

Because identity and definitions are on Bitcoin, only execution state needs to be communicated. The options differ in whom the reader must trust.

| Method | Trust | Latency | Availability |
|---|---|---|---|
| Client reads both networks | The node of each network | Immediate | Available today, in a client only |
| Contract on *B* verifies *A*'s proof, published on Bitcoin | *A*'s proof system, and a verifier for it on *B* | Hours | Not implemented |
| Messaging protocol | The protocol's verifier set | Minutes | Depends on the networks supported |
| Statement signed by the institution | The institution's key | Immediate | Not implemented |

Among messaging protocols, LayerZero was considered in earlier editions. According to its documentation on 23 December 2026 it supports the mainnets of Citrea, Rootstock, Hemi, Starknet and Core. It no longer lists testnets for Citrea or Rootstock, and during 2026 it withdrew support for BOB, GOAT, Merlin, Bitlayer and Botanix. A design that depends on it could not be tested on the networks that the pilot uses, and support for a given network should not be assumed to persist.

## Writing

**Rule in force: one writer.** An instance is created, executed and completed on one network. This is a consequence of its being a single contract, and it is safe because no other contract claims to hold the same state.

A relaxation of the rule has been drafted: an instance would be registered on several networks, and the right to execute the next step would be handed over explicitly from one to another, so that at any moment one network is entitled to write. The draft requires new contracts and has been tested on simulated chains only. It has one known limitation: if the source network is rolled back after a hand-over and the signer signs again for the earlier turn, a step can be repeated.

The draft has not been adopted. The rule of one writer remains in force.
