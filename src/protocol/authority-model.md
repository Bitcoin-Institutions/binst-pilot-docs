# Control of an Institution

## Definition

The holder of an institution is the party able to spend the unspent output that carries its inscription. Control follows the output. There is no registry, no administrator account and no key fixed at creation.

This choice gives P3 its strength: exclusivity and transfer are enforced by Bitcoin's rules on spending outputs. It also determines its main risk, since the same rules apply to a mistaken spend.

## What the holder can do

| Action | Requires | Enforced by |
|---|---|---|
| Publish a process definition | Spending the output in the definition's reveal | Bitcoin signature; Ordinals parent-child rule |
| Transfer the institution | Spending the output to another address | Bitcoin signature |
| Bind an issuer key for roles | A BIP-322 signature for the address that holds the output | Verification by the client |

## What the holder cannot do today

| Action | Reason |
|---|---|
| Restrict who creates instances of its definitions | The factory is open |
| Restrict who executes a step, or halt an instance | The contract has no access control |
| Withdraw a definition | Inscriptions cannot be deleted. A convention for marking one obsolete has not been defined |
| Amend the institution's name or declared key | The body of an inscription does not change. A convention for amendments has not been defined |

The holder therefore controls identity and definitions, and does not control execution. Descriptions of the L2 contracts as "delegates that obey the Bitcoin key" describe an objective, not the pilot.

## The declared admin key

The institution's body contains `admin`, a 32-byte x-only public key. The field has three limits.

1. **It is not proved for new inscriptions.** Since 17 November 2026 the reveal is signed by a one-time key generated in the page, not by the key in `admin`. The commit is funded by a wallet, but nothing in the inscription shows that the declared key consented. An institution can be inscribed with another party's key. In earlier inscriptions made with the application, the reveal carries a signature by the key in the script leaf, which a reader can compare with `admin`.
2. **It does not follow transfers.** After the inscription moves, `admin` still names the original key.
3. **It is not consulted for control.** The application determines the holder from the output. It uses `admin` to derive an address at which to look for definitions.

A reader who needs the controlling key must read the current output. Whether the creation of an institution should include a proof by the declared key is an [open question](./open-questions.md).

## Failure of each element

| Event | Effect on control | Recovery |
|---|---|---|
| The L2 becomes unavailable | None | See [Changing the Execution Layer](./flow-switching-l2s.md) |
| The holder's key is lost | Control is lost permanently | None in the pilot. A spending policy with a second path could provide one |
| The holder's key is stolen | The thief can transfer the institution | None in the pilot |
| The output is spent by accident | Control passes to whoever receives the satoshi, or it is lost to fees | Only with the cooperation of the recipient |

[Loss and Recovery](../bitcoin/degradation.md) treats these cases in detail.
