---
pip: 27
title: Polygon PCE as a Bridged Representation of the New PCE
proposer: CHIBA Masahiro (@nihen)
status: Draft
type: Core
created: 2026-12-11
requires: [23, 26]
replaces: []
---

## PIP-27: Polygon PCE as a Bridged Representation of the New PCE

> **Draft placeholders.** Values written as `[TBD: ...]` are not decided yet. They MUST be filled in, and this notice removed, before the PIP leaves Draft.

### Abstract

This proposal makes the new PCE on Ethereum (PIP-23) the source token, and makes the existing PCE on Polygon its bridged representation, without changing the Polygon address or moving any community token. PCE burned on Polygon is minted on Ethereum in the same amount, and PCE burned on Ethereum is minted on Polygon, through a bridge without mint/burn rate limits. Supply adjustment is assigned to the ARIGATO CREATION algorithm on Polygon, not to bridge caps. PIP-26 additional issuance and `closeDistribution()` MUST be completed before the bridge upgrade is initialized. This upgrade permanently disables `distribute`; after the upgrade, only the bridge can mint on either chain.

### Motivation

1. **The two PCE tokens are unrelated.** The PCE on Polygon (`0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`) is where communities, community tokens and ARIGATO CREATION run, but its supply has no relation to the PCE on Ethereum. PIP-23 treated it as a test issuance and left a bridge to a separate PIP (PIP-23, Backwards Compatibility).
2. **Value created on Polygon cannot reach Ethereum.** PCE that holders obtain on Polygon, including PCE returned from community tokens whose value grew by ARIGATO CREATION, cannot be moved to the new PCE, where DAO voting and markets are.
3. **Legacy manual minting paths remain open on Polygon.** The Polygon PCE has an owner-only `mint` and a `deposit` callable by `polygonChainManager`. On 2026-10-27 it was decided that minting by hand is closed. If Polygon PCE is bridged one to one, any PCE minted improperly on Polygon would become new PCE on Ethereum; this has to be blocked (2026-10-27 meeting).

### Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" are to be interpreted as described in RFC 2119.

#### 1. Terms

- **New PCE**: `0x403F8367d6a00218C9d966DA65adC37e06a188D4` on Ethereum (PIP-23), owner: Ethereum Timelock `0x208983f723245C765b4F9E57FAaB2633c9DDaC6B`.
- **Polygon PCE**: `0xA4807a8C34353A5EA51aF073175950Cb6248dA7E` on Polygon PoS, a UUPS proxy (`PCEToken`) owned by Polygon Timelock `0x8B62168e92E47AACfD5ae01b2f29cf9EFDBdA3E7`, which executes Ethereum DAO decisions relayed by Wormhole through `GovernanceReceiver`.
- **Bridge**: the contract on each chain that is allowed to mint and burn PCE for cross-chain transfers. The first candidate is Wormhole Native Token Transfers (NTT), in burning mode on both chains, because the DAO already uses Wormhole to relay governance to Polygon. The final choice is fixed by the passed proposal, after an audit.
- **DAO**: the Ethereum Governor and Timelock. On Polygon, the DAO acts through `GovernanceReceiver`.

#### 2. Token changes

Both tokens are upgraded in place. Their addresses, balances, allowances, community-token registrations and deposits are not changed. Both MUST implement this NTT-compatible ABI:

```solidity
interface IBridgeablePCE {
    function initializeBridge(address manager) external;
    function mint(address to, uint256 amount) external;
    function burn(uint256 amount) external;

    function setMinter(address newMinter) external;
    function setPauser(address newPauser) external;
    function pauseBridge() external;
    function resumeBridge() external;

    function minter() external view returns (address);
    function pauser() external view returns (address);
    function bridgePaused() external view returns (bool);

    event NewMinter(address previousMinter, address newMinter);
    event NewPauser(address previousPauser, address newPauser);
    event BridgePaused(address caller);
    event BridgeResumed(address caller);

    error BridgeNotInitialized();
    error CallerNotMinter(address caller);
    error InvalidBridgeManager(address manager);
    error BridgeIsPaused();
    error ZeroBridgeAmount();
}
```

- `initializeBridge` MUST be an owner-only `reinitializer(2)`, called atomically through `upgradeToAndCall`. `bridgePaused()` starts at `true`, even with a configured Manager; the initial pauser is the zero address. The owner activates the bridge separately through `resumeBridge()` only after the checks in Specification 7.
- Before initialization, `mint` and `burn` MUST revert with `BridgeNotInitialized`. Afterwards, `mint` and `burn` MUST accept only direct calls from the nonzero `minter`, otherwise reverting with `CallerNotMinter(msg.sender)`. In particular, Polygon MUST use raw `msg.sender`, not the `NativeMetaTransaction` suffix or `_msgSender()`, for bridge authorization.
- For a user-initiated transfer, the Manager MUST first use `transferFrom(user, manager, amount)` with the user's allowance, then call `burn(amount)` to burn its own balance. The token does not expose `bridgeBurn(from, amount)`.
- Authorized `mint` and `burn` calls while paused MUST revert with `BridgeIsPaused`. When active, zero amounts MUST revert with `ZeroBridgeAmount`. There are no bridge mint/burn caps, token buckets or refill periods. Existing token arithmetic and ERC20Votes supply constraints remain unchanged.
- `setMinter`, `setPauser` and `resumeBridge` MUST be owner-only (the DAO Timelock on each chain). A nonzero Manager MUST be a contract other than the token itself, with `token()` equal to the token and `mode() == 1` (burning). Zero revokes the minter. These ABI checks do not prove code or peer safety; the deployed Manager MUST separately be audited and DAO-owned.
- The DAO appoints, replaces or revokes the stop-only role through `setPauser`; zero revokes it. `pauseBridge()` accepts the owner or the pauser and sets `bridgePaused()` to `true`, stopping **both** mint and burn without stopping ordinary token transfers. Pauser authentication MUST use raw `msg.sender`. This role grants no mint, burn, upgrade, role-change or resume authority. Only the owner can resume through `resumeBridge()`, which requires a nonzero minter. Role changes MUST NOT clear a pause. Pausing and resuming emit `BridgePaused` and `BridgeResumed`, respectively.
- New state MUST use ERC-7201 namespaced storage. Each upgrade MUST pass the OpenZeppelin upgrades validator against the current implementation. The bridge namespace has not been deployed and may be redesigned for the pause flag and roles; the existing `PCEToken` and `PCEMainnetToken` layouts MUST NOT change.
- Minting and burning emit the standard ERC-20 `Transfer` events from or to the zero address. There are no `BridgeMinted` or `BridgeBurned` events. Monitoring MUST also track `NewMinter`, `NewPauser`, `BridgePaused` and `BridgeResumed`.

**No bridge caps.** Neither token enforces a bridge rate limit or cumulative bridge issuance cap. Supply is to be adjusted by the ARIGATO CREATION algorithm on Polygon. This proposal does not change that algorithm or add PCE minting to community-token redemption: existing redemption still transfers deposited PCE and reverts on insufficient reserves. The selected NTT Manager MUST also operate without rate limiting; its release and configuration MUST be verified and integration-tested before activation. Token-side removal alone does not establish this for an external Manager.

**Pause and recovery.** Both directions stop together on each token. A pause does not expire. Before resuming, operators MUST reconcile pending transfers, refunds and both deployed configurations. Cross-chain pause and resume are not atomic; a destination pause can delay delivery or a source pause can delay refunds. The selected bridge MUST preserve retryability in both cases.

#### 3. Polygon PCE: closing other minting paths

The Polygon PCE upgrade MUST replace owner-only `mint(address,uint256)` with the bridge-only `mint` described above. The owner has no direct mint authority.

`deposit(address,bytes)`, `withdraw(uint256)` and `burnFrom(address,uint256)` MUST always revert with `LegacyBridgeDisabled`. The stored `polygonChainManager` address is retained for storage compatibility but has no deposit authority. `burn(uint256)` is bridge-only, not a public holder burn.

After the upgrade, `mint` called by the registered Manager is the only way to increase the Polygon PCE total supply. Transfers of PCE into and out of community tokens (`swapToLocalToken`, `swapFromLocalToken` and their variants) move existing PCE and are not changed.

#### 4. New PCE (Ethereum)

The new PCE is upgraded to implement `IBridgeablePCE`. Following the 2026-10-27 decision that PIP-26 is the last manual additional issuance, PIP-26 execution and `closeDistribution()` completion MUST precede bridge initialization. `initializeBridge` reverts with `DistributionMustBeClosed` while distribution is open. This upgrade permanently disables `distribute`, which always reverts with `DistributionIsClosed`, including calls by the DAO. Only the registered Manager can call `mint`; `mint` and `burn` MUST update ERC-5805 vote checkpoints. Votes, permit nonces and existing balances are retained.

No new PCE is minted up front to back the existing Polygon supply. New PCE is minted only when PCE is burned on Polygon.

#### 5. Transfer flows

- **Polygon → Ethereum.** The holder sends `amount` through the bridge on Polygon. The bridge burns `amount` of Polygon PCE. After the message is attested, the bridge on Ethereum calls `mint(recipient, amount)` on the new PCE.
- **Ethereum → Polygon.** The bridge burns `amount` of new PCE on Ethereum and calls `mint(recipient, amount)` on Polygon PCE.
- Both tokens have 18 decimals, but NTT represents transfer amounts with at most **8 decimals**. Transfers MUST be positive multiples of `10^10` token wei (`0.00000001 PCE`). The reviewed NTT version rejects an amount containing dust with `TransferAmountHasDust`; the entire source transaction, including its burn, reverts. A UI MAY offer explicit rounding down before submission, leaving the unsent remainder in the user's wallet. Neither side may round a mint up. See [TrimmedAmount](https://github.com/wormhole-foundation/native-token-transfers/blob/5e56c0a0bfce0b3705cc2c1beaffca83dfec5341/evm/src/libraries/TrimmedAmount.sol) and [NttManager](https://github.com/wormhole-foundation/native-token-transfers/blob/5e56c0a0bfce0b3705cc2c1beaffca83dfec5341/evm/src/NttManager/NttManager.sol).
- A transfer blocked by a pause MUST remain recoverable. A source-side token burn failure MUST revert the whole send. If destination `mint` fails after the source burn, the destination transaction MUST revert without consuming the message or queue item, permitting a later retry; it cannot retroactively revert the source transaction. NTT queues and outbound cancellation refunds MUST be tested with the selected release. Refunds can also wait for the source owner to resume the bridge.
- PCE obtained on Polygon by any means, including PCE returned from community tokens after ARIGATO CREATION, MAY be bridged. The existing 11 million Polygon PCE remains eligible for one-to-one transfer to Ethereum, without a bridge cap or an up-front Ethereum issuance.

#### 6. Parameters

All are set by the DAO. Only the DAO changes roles or resumes the bridge; the appointed token pauser may only stop mint and burn through `pauseBridge()`.

| Parameter | Chain | Value |
|---|---|---|
| Bridge implementation | both | `[TBD: audited Wormhole NTT release/commit, burning mode without rate limiting]` |
| Initial token pause state | both | `bridgePaused() == true`; separate owner activation after both chains are configured |
| Token pauser (stop only) | each chain | `[TBD: named multisig address]`, appointed before activation |

#### 7. Execution

1. PIP-26 additional issuance MUST be executed before closing distribution. The upgraded implementations and bridge contracts MUST be deployed, verified and audited by `[TBD: auditor]`. Publish the audit before creating the bridge DAO proposal. Proposal preparation MUST check the chain-specific implementation runtime against reviewed build artifacts, including UUPS immutables; Polygon `version()` MUST be `1.0.19` for this upgrade. Legacy Polygon upgrade scripts MUST reject bridge proxies rather than redeploy `PCEToken` over them.
2. The configuration proposal upgrades both chains with **`bridgePaused() == true`**. On Ethereum, call `closeDistribution()` before `upgradeToAndCall(..., initializeBridge(...))`; these may be ordered in the same local Timelock batch after PIP-26 has completed. Configure the Manager and pauser on each chain. Polygon execution uses the existing Sender → Wormhole → Receiver → Polygon Timelock route. One Ethereum proposal does not make these chain executions atomic; this proposal MUST NOT call `resumeBridge()`.
3. Confirm completion on **both chains** from on-chain state: implementations, closed legacy paths, distribution closure, DAO owners, Managers, pausers, reciprocal peers, finality, absence of Manager rate limiting and paused tokens. A pending or failed Polygon relay/Timelock execution MUST block activation.
4. Only after those checks may a **separate activation stage** begin. Each chain's owner calls `resumeBridge()`. Confirm `bridgePaused() == false` and the intended nonzero Manager on both chains before exposing user transfers. Activation is still asynchronous; readiness MUST NOT be inferred from proposal approval or Ethereum execution alone. A single pause flag cannot enable receiving separately from sending. Transfers initiated on the first resumed chain can therefore remain in flight until the other chain resumes; retry behavior MUST be tested with the selected NTT release. Reconcile pending transfers and refunds before every restart, and verify both configurations after role changes or an emergency pause.

### Rationale

- **Upgrade in place, no token migration.** Community tokens hold PCE deposits and are registered in the Polygon PCE. Replacing the token would require moving every deposit and registration. Upgrading keeps the address and all state.
- **Ethereum as the source.** DAO voting and markets use the new PCE, and PIP-23 already put it under DAO control.
- **Burn and mint on both sides, no lockbox.** A lockbox on Ethereum would require new PCE to be minted up front to cover the Polygon supply. Burn and mint creates new PCE only when Polygon PCE is destroyed, so the total of both chains never grows by bridging.
- **No up-front issuance.** The existing Polygon supply was treated as a test issuance by PIP-23 and is not counted in any distribution. The existing 11 million Polygon PCE can become new PCE one to one when holders bridge it, without a bridge cap.
- **No bridge rate limits.** Supply is to be adjusted by the ARIGATO CREATION algorithm on Polygon, rather than by mint/burn caps on the bridge. The bridge transfers PCE one to one. If the bridge is compromised, the pauser stops it. This choice provides no rate-based bound on improper issuance before the stop takes effect; the supply algorithm is not a defense against a compromised Manager.
- **Wormhole NTT as the first candidate.** The DAO already relies on Wormhole Guardians for governance on Polygon, so NTT adds no new trust party. The selected NTT release must support the required burning-mode operation without rate limiting. Other bridges are not excluded; the audit and vote decide.
- **Closing hand minting.** Decided on 2026-10-27. Polygon owner minting is removed; Ethereum `distribute` is permanently disabled only after PIP-26 and distribution closure. This prevents either old manual path from bypassing bridge-only mint authority.

### Backwards Compatibility

- **Polygon PCE.** Address, balances, community tokens, swaps and ARIGATO CREATION are unchanged. The `mint` selector remains but is Manager-only; `burn` is also Manager-only. `deposit`, `withdraw` and `burnFrom` always revert. Existing integrations using these paths MUST be updated. The nonzero legacy `polygonChainManager` value does not retain authority.
- **New PCE.** `distribute` is permanently disabled. `closeDistribution` remains closed; votes and `permit` are preserved. Total supply changes through Manager-only `mint` and `burn`.
- **PIP-23.** PIP-23 counted the Polygon PCE as a test issuance. This PIP does not change the PIP-23 distribution. Polygon PCE becomes new PCE only through the bridge, one to one. `closeDistribution()` (PIP-23) closes only `distribute`; bridge minting continues after it.
- **Additional issuance (PIP-26, draft).** PIP-26 mints new PCE through `distribute` and MUST complete before this upgrade and `closeDistribution()`. The two proposals are therefore execution-order dependent. Supply counted for PIP-26 SHOULD state that bridged supply is separate.
- **ARIGATO CREATION carryover (draft, number not yet assigned).** The carryover changes how much community-token value is created on Polygon. PCE redeemed from that value can reach Ethereum through this bridge without a bridge rate limit. This proposal does not change the algorithm or guarantee redemption beyond deposited PCE reserves.
- **Governance relay.** `GovernanceSender` and `GovernanceReceiver` are unchanged. NTT uses its own contracts and emitter.

### Test Cases

Token unit tests may use 1 wei; NTT integration tests MUST use aligned transfer amounts. There is no bridge-cap test parameter.

1. A holder burns 100 PCE on Polygon; after attestation, the recipient's new PCE balance and `totalSupply()` both increase by exactly `100e18`. Polygon `totalSupply()` decreases by `100e18`.
2. The reverse transfer of 100 PCE restores both total supplies. The existing 11 million Polygon PCE can also be bridged one to one without up-front Ethereum issuance.
3. Repeated large Manager mint/burn calls succeed without waiting for time to pass. Token-side tests include amounts above `uint128`; existing token arithmetic constraints still apply. No rate-limit state, configuration ABI, events or errors remain.
4. Initialization leaves the token paused even with a configured Manager and preserves balances and supply. No mint/burn succeeds until the owner explicitly resumes. Role changes and elapsed time never clear the pause.
5. Non-Manager calls to `mint` and `burn`, including owner calls, revert with `CallerNotMinter`. Polygon meta-transactions cannot impersonate the Manager or pauser.
6. Polygon `deposit`, `withdraw` and `burnFrom` revert for every caller, including the stored legacy manager and approved spenders. Registered Manager calls to `mint` and `burn` succeed when unpaused.
7. Non-owner calls to `setMinter`, `setPauser` and `resumeBridge` revert with `OwnableUnauthorizedAccount`. Reject a nonzero Manager with the wrong token, wrong mode, no code, or the token's own address. A zero minter prevents activation.
8. `pauseBridge()` by the pauser or owner sets `bridgePaused()` to `true`; authorized mint/burn then revert with `BridgeIsPaused`. Ordinary token transfers still work. An unrelated account cannot pause. The pauser cannot resume, change roles, mint, burn or upgrade. Rotation and revocation remove the previous pauser's permission.
9. Bridge initialization before distribution closure fails atomically. After PIP-26 and `closeDistribution()`, initialization succeeds; `distribute` always reverts, while Manager minting succeeds after owner activation.
10. A recipient that delegated to itself has `getVotes` increased by the bridged amount on Ethereum; permit nonces and prior vote checkpoints survive the upgrade.
11. On a Polygon fork, a community token's PCE deposit, `swapToLocalToken`, `swapFromLocalToken` and ARIGATO CREATION give the same results before and after the upgrade.
12. A forged message not attested by the bridge does not mint on either chain. Validate peer, replay and retry behavior with the actual selected NTT release, not only a token-call harness.
13. In both directions, `10^10` wei and `100e18` transfer exactly. `1` wei, `10^10 - 1` and `10^10 + 1` wei are rejected as dust with no balance or supply change. UI rounding, if offered, submits only the aligned amount and leaves the remainder unsent.
14. A source-side paused burn reverts the whole send, including `transferFrom` and allowance use. A destination-side paused mint or source-side paused refund remains retryable after owner resumption, without duplicate issuance. Validate the full message/retry path with the selected NTT release.
15. Proposal preparation rejects wrong-chain, legacy, wrong-version or runtime-mismatched implementations. Legacy upgrade entry points reject bridge proxies before reading a key or broadcasting.
16. OpenZeppelin validation confirms compatibility with the deployed pre-bridge storage layouts. Bridge role and pause state use the ERC-7201 namespace; existing token state is preserved.
17. Delay or fail Polygon configuration execution and verify activation is withheld. Keep both tokens paused until both configurations are verified; do not expose user transfers until both owner resumptions are confirmed. Verify recovery of any transfer initiated during asynchronous activation.

### Security Considerations

- **Improper mint on Polygon.** Closing owner mint and legacy deposit authority MUST be part of the bridge upgrade. Only the registered Manager may mint; the DAO owner cannot mint directly.
- **Bridge compromise.** There are no mint/burn rate limits or rate-based loss bounds. Supply adjustment belongs to the ARIGATO CREATION algorithm on Polygon, but that algorithm does not constrain a compromised Manager's token calls. Improper issuance before an effective pause is not bounded by a bridge cap. Monitor standard zero-address `Transfer` events against source burns and NTT message identifiers, and monitor role/pause/resume changes. The DAO MUST appoint a named token pauser before activation so stopping does not wait for a governance vote, Timelock or cross-chain relay. On compromise, the pauser calls `pauseBridge()` to stop both directions; **any** restart through `resumeBridge()` requires the owner. Pause each chain separately and verify completion on both. Pausing mint can also delay in-flight transfers and refunds; reconcile them and resolve the cause before resuming.
- **Upgrade power.** The DAO can upgrade both tokens and change the bridge. This is the same trust as in PIP-23.
- **Half configuration.** Specification 7 requires confirmed configuration on both chains before separate owner activation, and confirmed resumptions before exposing user transfers. Temporary in-flight transfers during asynchronous activation must remain recoverable. Neither a single proposal nor an Ethereum execution receipt proves Polygon completion.
- **Votes.** Bridged PCE becomes voting power on Ethereum. The bridge does not limit how fast voting power can grow, including from the existing 11 million Polygon PCE. Existing ERC-5805 checkpoint and governance snapshot rules still apply.
- **Audit.** The token upgrades and the bridge configuration MUST be audited before the DAO proposal.

### Notes

- **Implementation.** peacecoin-protocol/core, branch `feature/polygon-pce-bridge`: `PCETokenBridge`, `PCEMainnetTokenBridge` and `NTTBridgeControl`. The core tests cover the token side and a call-sequence harness; actual NTT message, queue and precision integration tests remain a pre-deployment requirement.
- **Sources.** 2026-10-27 meeting (closing hand minting; one-to-one bridge guarantee must be protected from improper Polygon minting). 2026-11-18 meeting (Polygon PCE is not counted in the new PCE distribution). 2026-12-11 decision (remove bridge rate limits; assign supply adjustment to Polygon ARIGATO CREATION; retain the stop-only pauser).
- **Out of scope.** Changes to the ARIGATO CREATION algorithm, bridges to other chains, liquidity on Polygon, and the community-token-to-PCE swap ratio cap.
