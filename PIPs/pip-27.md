---
pip: 27
title: Polygon PCE as a Bridged Representation of the New PCE
proposer: CHIBA Masahiro (@nihen)
status: Draft
type: Core
created: 2026-12-11
requires: [23]
replaces: []
---

## PIP-27: Polygon PCE as a Bridged Representation of the New PCE

> **Draft placeholders.** Values written as `[TBD: ...]` are not decided yet. They MUST be filled in, and this notice removed, before the PIP leaves Draft.

### Abstract

This proposal makes the new PCE on Ethereum (PIP-23) the source token, and makes the existing PCE on Polygon its bridged representation, without changing the Polygon address or moving any community token. PCE burned on Polygon is minted on Ethereum in the same amount, and PCE burned on Ethereum is minted on Polygon, through a bridge with DAO-set rate limits. Every minting path other than the bridge is closed on Polygon, and on Ethereum only the bridge and a passed DAO proposal can mint.

### Motivation

1. **The two PCE tokens are unrelated.** The PCE on Polygon (`0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`) is where communities, community tokens and ARIGATO CREATION run, but its supply has no relation to the PCE on Ethereum. PIP-23 treated it as a test issuance and left a bridge to a separate PIP (PIP-23, Backwards Compatibility).
2. **Value created on Polygon cannot reach Ethereum.** PCE that holders obtain on Polygon, including PCE returned from community tokens whose value grew by ARIGATO CREATION, cannot be moved to the new PCE, where DAO voting and markets are.
3. **Minting on Polygon is not limited.** The Polygon PCE has an owner-only `mint` and a `deposit` callable by `polygonChainManager`. On 2026-10-27 it was decided that minting by hand is closed. If Polygon PCE is bridged one to one, any PCE minted improperly on Polygon would become new PCE on Ethereum; this has to be blocked (2026-10-27 meeting).

### Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" are to be interpreted as described in RFC 2119.

#### 1. Terms

- **New PCE**: `0x403F8367d6a00218C9d966DA65adC37e06a188D4` on Ethereum (PIP-23), owner: Ethereum Timelock `0x208983f723245C765b4F9E57FAaB2633c9DDaC6B`.
- **Polygon PCE**: `0xA4807a8C34353A5EA51aF073175950Cb6248dA7E` on Polygon PoS, a UUPS proxy (`PCEToken`) owned by the DAO executor on Polygon, which carries out Ethereum DAO decisions relayed by Wormhole (`GovernanceReceiver`).
- **Bridge**: the contract on each chain that is allowed to mint and burn PCE for cross-chain transfers. The first candidate is Wormhole Native Token Transfers (NTT), in burning mode on both chains, because the DAO already uses Wormhole to relay governance to Polygon. The final choice is fixed by the passed proposal, after an audit.
- **DAO**: the Ethereum Governor and Timelock. On Polygon, the DAO acts through `GovernanceReceiver`.

#### 2. Token changes

Both tokens are upgraded in place. Their addresses, balances, allowances, community-token registrations and deposits are not changed. Both MUST implement:

```solidity
interface IBridgeablePCE {
    /// @notice Mints `amount` to `to`. Only the bridge. Subject to the mint rate limit.
    function bridgeMint(address to, uint256 amount) external;

    /// @notice Burns `amount` from `from`. Only the bridge, which MUST hold an allowance
    ///         from `from` or be `from`'s caller as defined by the bridge.
    function bridgeBurn(address from, uint256 amount) external;

    /// @notice Sets the bridge. onlyOwner (DAO).
    function setBridge(address newBridge) external;

    /// @notice Sets the mint rate limit. onlyOwner (DAO).
    function setMintLimit(uint256 limitPerWindow) external;

    function bridge() external view returns (address);
    function mintLimit() external view returns (uint256);
    /// @notice Amount the bridge can still mint now.
    function availableMint() external view returns (uint256);

    event BridgeSet(address indexed oldBridge, address indexed newBridge);
    event MintLimitSet(uint256 oldLimit, uint256 newLimit);
    event BridgeMinted(address indexed to, uint256 amount);
    event BridgeBurned(address indexed from, uint256 amount);

    error NotBridge();
    error MintLimitExceeded(uint256 requested, uint256 available);
}
```

- `bridgeMint` and `bridgeBurn` MUST revert with `NotBridge()` unless `msg.sender == bridge()`.
- `bridgeMint` MUST revert with `MintLimitExceeded` if `amount > availableMint()`.
- `setBridge` and `setMintLimit` MUST be onlyOwner. The owner is the DAO on each chain. No other account MAY hold these rights.
- New state MUST use ERC-7201 namespaced storage, and each upgrade MUST pass the OpenZeppelin upgrades validator against the current implementation.
- If the chosen bridge needs a different function name (for example NTT's `mint(address,uint256)` and `burn(uint256)`), the token MAY expose that name instead, with the same access control and limit.

**Rate limit.** The mint limit is a rolling window of `[TBD: WINDOW, e.g. 24 hours]`. `availableMint()` refills linearly from the amount used up to `mintLimit()` over the window (the same model as NTT's rate limiter). `mintLimit() == 0` stops bridge minting. When the bridge itself provides an inbound rate limit, both limits apply, and both are set by the DAO.

#### 3. Polygon PCE: closing other minting paths

The Polygon PCE upgrade MUST remove, or make always revert:

1. `mint(address,uint256)` (owner-only minting by hand);
2. `deposit(address,bytes)` (the legacy `polygonChainManager` path), and `polygonChainManager` MUST be cleared.

After the upgrade, `bridgeMint` is the only way to increase the Polygon PCE total supply. Transfers of PCE into and out of community tokens (`swapToLocalToken`, `swapFromLocalToken` and their variants) move existing PCE and are not changed. `withdraw(uint256)` MAY be kept as a plain burn.

#### 4. New PCE (Ethereum)

The new PCE is upgraded to implement `IBridgeablePCE`. `distribute` (PIP-23) is kept and still needs a passed DAO proposal. After this PIP, new PCE is minted only by `distribute` or by `bridgeMint`. `bridgeMint` and `bridgeBurn` MUST update ERC-5805 vote checkpoints in the same way as any other mint or burn.

No new PCE is minted up front to back the existing Polygon supply. New PCE is minted only when PCE is burned on Polygon.

#### 5. Transfer flows

- **Polygon → Ethereum.** The holder sends `amount` through the bridge on Polygon. The bridge burns `amount` of Polygon PCE. After the message is attested, the bridge on Ethereum calls `bridgeMint(recipient, amount)` on the new PCE.
- **Ethereum → Polygon.** The bridge burns `amount` of new PCE on Ethereum and calls `bridgeMint(recipient, amount)` on Polygon PCE.
- Amounts are in the smallest unit; both tokens have 18 decimals, so no conversion and no rounding occur. A transfer that exceeds the destination limit MUST NOT be lost: it is queued by the bridge or reverts at the source, and the user MUST be able to complete or recover it.
- PCE obtained on Polygon by any means, including PCE returned from community tokens after ARIGATO CREATION, MAY be bridged.

#### 6. Parameters

All are set by the DAO, and changed only by a DAO proposal:

| Parameter | Chain | Value |
|---|---|---|
| Bridge implementation | both | `[TBD: Wormhole NTT, burning mode, after audit]` |
| `mintLimit` (Ethereum) | Ethereum | `[TBD]` PCE per window |
| `mintLimit` (Polygon) | Polygon | `[TBD]` PCE per window |
| Window | both | `[TBD]` |
| Bridge outbound / inbound limits | both | `[TBD]` |
| Bridge pauser (stop only, no mint) | both | `[TBD: none, or a named multisig]` |

#### 7. Execution

1. The upgraded implementations and the bridge contracts are deployed, verified, and audited by `[TBD: auditor]`. The audit report MUST be published before the DAO proposal is created.
2. One DAO proposal on Ethereum (a) upgrades the new PCE and sets its bridge and limit, and (b) sends a Wormhole governance message that upgrades Polygon PCE, closes the paths in Specification 3, and sets its bridge and limit.
3. Until both chains are configured, `mintLimit` MUST be `0` on both chains, so no bridge mint can happen in a half-configured state. Limits MAY be raised in the same proposal only if both sides are set in it.

### Rationale

- **Upgrade in place, no token migration.** Community tokens hold PCE deposits and are registered in the Polygon PCE. Replacing the token would require moving every deposit and registration. Upgrading keeps the address and all state.
- **Ethereum as the source.** DAO voting and markets use the new PCE, and PIP-23 already put it under DAO control.
- **Burn and mint on both sides, no lockbox.** A lockbox on Ethereum would require new PCE to be minted up front to cover the Polygon supply. Burn and mint creates new PCE only when Polygon PCE is destroyed, so the total of both chains never grows by bridging.
- **No up-front issuance.** The existing Polygon supply was treated as a test issuance by PIP-23 and is not counted in any distribution. It becomes new PCE only when holders bridge it, within the rate limit.
- **Rate limit on mint.** One-to-one bridging means that an improper mint on Polygon, a bridge defect or a forged message would create new PCE. A limit per window bounds the loss and gives the DAO time to react. Because the limit is a DAO parameter, it can be raised as use grows.
- **Wormhole NTT as the first candidate.** The DAO already relies on Wormhole Guardians for governance on Polygon, so NTT adds no new trust party. NTT supports burning mode and per-window rate limits with queuing. Other bridges are not excluded; the audit and vote decide.
- **Closing hand minting.** Decided on 2026-10-27. Without it, the rate limit would be the only defense against the owner minting on Polygon.

### Backwards Compatibility

- **Polygon PCE.** Address, balances, community tokens, swaps and ARIGATO CREATION are unchanged. `mint` and `deposit` stop working. No production flow depends on them other than minting by hand; any off-chain tool that calls them MUST be updated.
- **New PCE.** `distribute`, `closeDistribution`, votes and `permit` are unchanged. The total supply can now also change by `bridgeMint` and `bridgeBurn`.
- **PIP-23.** PIP-23 counted the Polygon PCE as a test issuance. This PIP does not change the PIP-23 distribution. Polygon PCE becomes new PCE only through the bridge, one to one. `closeDistribution()` (PIP-23) closes only `distribute`; bridge minting continues after it.
- **Additional issuance (PIP-26, draft).** PIP-26 mints new PCE through `distribute`. The two are independent. Supply counted for PIP-26 SHOULD state that bridged supply is separate.
- **ARIGATO CREATION carryover (draft, number not yet assigned).** The carryover changes how much community-token value is created on Polygon. That value can reach Ethereum only through this bridge, so the bridge rate limit also bounds how fast it does.
- **Governance relay.** `GovernanceSender` and `GovernanceReceiver` are unchanged. NTT uses its own contracts and emitter.

### Test Cases

Let `L` be the Ethereum `mintLimit`, set to 1,000,000 PCE in these tests.

1. A holder burns 100 PCE on Polygon; after attestation, the recipient's new PCE balance and `totalSupply()` both increase by exactly `100e18`. Polygon `totalSupply()` decreases by `100e18`.
2. The reverse transfer of 100 PCE restores both total supplies.
3. With `availableMint() == L`, a transfer of `L` succeeds; an immediate second transfer of 1 wei exceeds the limit and is queued or reverts, and is not lost.
4. Half a window later, `availableMint()` is `L/2` (linear refill).
5. `bridgeMint` from any account other than the bridge reverts with `NotBridge()`, including the owner.
6. On upgraded Polygon PCE, `mint(to, x)` and `deposit(user, data)` revert for every caller.
7. `setBridge` and `setMintLimit` from any account other than the owner revert with `OwnableUnauthorizedAccount`.
8. `setMintLimit(0)` makes every `bridgeMint` revert.
9. After `closeDistribution()`, `distribute` reverts and `bridgeMint` within the limit still succeeds.
10. A recipient that delegated to itself has `getVotes` increased by the bridged amount on Ethereum.
11. On a Polygon fork, a community token's PCE deposit, `swapToLocalToken`, `swapFromLocalToken` and ARIGATO CREATION give the same results before and after the upgrade.
12. A forged message not attested by the bridge does not mint on either chain.

### Security Considerations

- **Improper mint on Polygon.** Closing `mint` and `deposit` MUST be in the same upgrade that enables the bridge. The rate limit MUST be set so that one window's loss is acceptable to the DAO.
- **Bridge compromise.** If the bridge or its attesters are compromised, PCE can be minted up to the limit per window on each chain. Monitoring of `BridgeMinted` against source burns SHOULD be in place, and the DAO SHOULD be able to set the limit to `0` (pause). Because the Ethereum Timelock cannot cancel and takes about six days, a stop-only pauser role MAY be granted to a named multisig; that role MUST NOT be able to mint, unpause with a higher limit, or upgrade.
- **Upgrade power.** The DAO can upgrade both tokens and change the bridge. This is the same trust as in PIP-23.
- **Half configuration.** Specification 7.3 prevents a state where one side can mint while the other side cannot burn.
- **Votes.** Bridged PCE becomes voting power on Ethereum. The rate limit also bounds how fast voting power can grow through the bridge, including from the existing Polygon supply.
- **Audit.** The token upgrades and the bridge configuration MUST be audited before the DAO proposal.

### Notes

- **Implementation.** peacecoin-protocol/core, branch `feature/polygon-pce-bridge` (in progress).
- **Sources.** 2026-10-27 meeting (closing hand minting; one-to-one bridge guarantee must be protected from improper Polygon minting). 2026-11-18 meeting (Polygon PCE is not counted in the new PCE distribution).
- **Out of scope.** Choice of numeric limits (left to the DAO), bridges to other chains, liquidity on Polygon, and the community-token-to-PCE swap ratio cap.
