---
pip: 24
title: Carryover of the Unused ARIGATO CREATION Allowance
proposer: CHIBA Masahiro (@nihen)
status: Draft
type: Core
created: 2026-12-30
requires: []
replaces: []
---

## PIP-24: Carryover of the Unused ARIGATO CREATION Allowance

### Abstract

The daily ARIGATO CREATION allowance that a community token does not use expires at the end of the UTC day. This proposal lets the unused allowance accumulate, for guests and for members, up to 30 days. It also lets each community choose the share of the allowance that guests can use (10% by default). The amount of allowance added per day does not change.

### Motivation

1. **Events run out of allowance.** An account is a guest on the UTC day of its first transaction. At a hands-on event every participant is a guest, and all guests together can use only 10% of the daily limit. Once that is used up, ARIGATO CREATION stops for them.
2. **Unused allowance is lost.** On days with few transfers most of the daily limit is not used, and it expires at 00:00 UTC. The actual increase therefore stays below the configured maximum rate.
3. **The guest share is fixed in code.** The share only divides one community's allowance between its guests and its members, so each community should be able to choose it.

Example: for a community token with a supply of 163,960 and a daily rate of 0.2%, the daily limit is about 328 and the guest pool is about 33. Fifty participants would receive about 0.7 each. With 30 days accumulated, the guest pool is about 984, or about 20 each.

### Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" are to be interpreted as described in RFC 2119. Line numbers refer to `peacecoin-protocol/core` at `3d00084`.

#### Terms

All amounts are in raw units. They MUST NOT be stored in display units, which change with decay and rebase.

| Symbol | Meaning |
|---|---|
| `today` | `block.timestamp / 1 days` (UTC day, same as `intervalDaysOf`) |
| `D` | Daily limit: `Math.mulDiv(midnightTotalSupply, maxIncreaseOfTotalSupplyBp, BP_BASE)` (unchanged) |
| `N` | Carryover days: `CARRYOVER_DAYS = 30`, the same for every community token |
| `g` | Daily guest allowance: `Math.mulDiv(D, guestShareBp, BP_BASE)` |
| `d_a` | Daily allowance of member `a`: `Math.mulDiv(dailyAtDayStart, midnightBalance, midnightTotalSupply)`, or 0 when `midnightTotalSupply` is 0. `dailyAtDayStart` is defined under "Storage" |
| Guest | An account on the UTC day of its first transaction (`ArigatoCreation.sol:53`, unchanged) |

#### Parameters

| Parameter | Default | Range | Set by |
|---|---|---|---|
| `guestShareBp` | 1000 (10%) | 0 to 5000 (0% to 50%) | Community token owner |

The default applies to every existing and new community token until its owner sets another value. The number of carryover days is a protocol constant and cannot be changed by a community.

#### Interface

```solidity
uint16 public constant CARRYOVER_DAYS = 30;
uint16 public constant DEFAULT_GUEST_SHARE_BP = 1_000;
uint16 public constant MAX_GUEST_SHARE_BP = 5_000;

error InvalidGuestShareBp(uint16 guestShareBp);

event GuestShareUpdated(uint16 guestShareBp);

/// Only the owner. Reverts when the value is out of range.
function setGuestShareBp(uint16 newGuestShareBp) external;

/// Returns the default when the owner has not set a value.
function guestShareBp() external view returns (uint16);

/// Display amounts usable now, including days not yet accrued in storage. See "View function".
/// `accountAvailable` is the most that `account` can still receive now.
function getArigatoCreationAllowance(address account)
    external
    view
    returns (uint256 totalAvailable, uint256 guestAvailable, uint256 accountAvailable);
```

The signatures of `setTokenSettings`, `getTokenSettings` and `PCEToken.createToken` do not change.

#### Storage

New variables are appended. The existing layout MUST NOT change. An implementation MAY pack the flag, the share and the day numbers. Amounts MUST stay `uint256`: one token is about `1e36` raw units, so `uint128` holds only about 340 tokens.

```solidity
struct ArigatoCarryover {
    bool configured;            // false: use the default
    uint16 guestShareBp;
    uint16 guestShareAtDayStart; // guest share used for today's accrual
    uint256 startDay;           // day of the first accrual after the upgrade
    uint256 lastAccrualDay;     // 0: not started
    uint256 dailyAtDayStart;    // D used for today's accrual
    uint256 available;          // total pool
    uint256 totalAtDayStart;    // total pool right after today's accrual
    uint256 guestAvailable;     // guest pool
    uint256 guestAtDayStart;    // guest pool right after today's accrual
}

struct AccountCarryover {
    uint256 lastAccrualDay;     // 0: not started
    uint256 available;          // member's personal pool
}

ArigatoCarryover internal _arigatoCarryover;
mapping(address => AccountCarryover) internal _accountCarryover;
```

#### Accrual of the total pool and the guest pool

`_beforeTokenTransfer` (`PCECommunityToken.sol:258`) MUST do the following after its existing daily update of `midnightTotalSupply` and before the per-account updates, when `lastAccrualDay != today`.

1. **First accrual** (`lastAccrualDay == 0`): `startDay = today`, `available = max(D - mintedToday, 0)`, `guestAvailable = min(max(g - guestMintedToday, 0), available)`. `mintedToday` and `guestMintedToday` are the existing daily counters without their gas-saving offset of 1 (0 when the counter is 0).
2. **Later accruals**: with `n = min(today - lastAccrualDay, N)`,
   - `available = min(available + D * n, D * N)`
   - `guestAvailable = min(guestAvailable + g * n, g * N, available)`, using the new `available`
3. In both cases, `dailyAtDayStart = D`, `guestShareAtDayStart = guestShareBp()`, `totalAtDayStart = available`, `guestAtDayStart = guestAvailable` and `lastAccrualDay = today`.

`guestAvailable <= available` MUST hold at all times: allowance that members have already used is not carried over for guests.

Additions and multiplications in every accrual and cap in this proposal MUST saturate at `type(uint256).max` instead of reverting, so that an extreme rate cannot block transfers or setting changes. A multiplication followed by a division MUST use a full-precision intermediate product, as `Math.mulDiv` does in the current code; the intermediate product MUST NOT saturate. If the quotient itself exceeds `type(uint256).max`, the result is `type(uint256).max`.

#### Accrual of a member's pool

`_beforeTokenTransferAtAddress` (`PCECommunityToken.sol:278`) MUST do the following after its existing daily update of `midnightBalance`, when the account's `lastAccrualDay != today`.

1. **First accrual of the account**:
   - New account (its first transaction is now): `available = 0`.
   - Existing account, `startDay == today`: `available = d_a`, minus what the account has already received today, down to 0.
   - Existing account, `startDay < today`: `available = d_a * min(today - startDay + 1, N)`. If the account's `lastModifiedMidnightBalanceTime` before this update falls on `startDay`, the account was active on that day before the upgrade, and `available = d_a * min(today - startDay, N)` instead.
2. **Later accruals**: with `n = min(today - lastAccrualDay, N)`, `available = min(available + d_a * n, d_a * N)`.
3. `lastAccrualDay = today`.

#### Limits on one ARIGATO CREATION

The amount calculated from the transfer (`maxIncreaseBp`, `maxUsageBp`, `changeBp` and message length) does not change. The daily limits in `ArigatoCreation.compute` are replaced by these:

| Limit | Current | This proposal |
|---|---|---|
| Community total | `D` per day | `available` |
| All guests | `D / 10` per day | `guestAvailable` |
| One guest | `D / 100` per day | `max(dailyAtDayStart / 100, guestAtDayStart / 50)` per day |
| One member | `D * midnightBalance / midnightTotalSupply` per day | the account's `available`, and `max(dailyAtDayStart, totalAtDayStart) * midnightBalance / midnightTotalSupply` per day |

- Unless the rate changes during the day, `dailyAtDayStart` equals `D`, so the limits of one guest and one member are never lower than today.
- A guest is limited by the community total, all guests and one guest. A member is limited by the community total and one member.
- `D == 0` MUST still result in no ARIGATO CREATION. A rate of 0 therefore stops ARIGATO CREATION at once, even when allowance remains.
- After minting, the minted amount is subtracted from the community total and from either the guest pool (guest) or the account's pool (member). Then `guestAvailable = min(guestAvailable, available)`.
- A guest's minted amount MUST NOT be subtracted from the account's member pool.
- The existing daily counters continue to be updated. The per-account counter is used for the daily limits of one guest and one member. On an account's first day this counter starts at 0 without the offset, so nothing is subtracted from it for a guest.

#### Changing settings

`setGuestShareBp` and `setTokenSettings` MUST perform the daily update and the accrual above with the old values before writing the new values. This step is skipped when `midnightTotalSupplyModifiedTime == 0`, that is, during token creation.

After the new values are written:

- `dailyAtDayStart` is reduced to the new `D`, and `guestShareAtDayStart` to the new guest share, if they are larger.
- `available` and `totalAtDayStart` are reduced to `dailyAtDayStart * N` if they are larger.
- `guestAvailable` and `guestAtDayStart` are reduced to `Math.mulDiv(dailyAtDayStart, guestShareAtDayStart, BP_BASE) * N` if they are larger. `guestAvailable` is then reduced to `available` if it is larger.
- Raising a value MUST NOT add allowance for past days to the total pool or the guest pool. The larger value takes effect from the next day's accrual, for the pools and for the limits of one guest and one member. With the current code, a higher rate takes effect on the same day.

#### View function

`getArigatoCreationAllowance(account)` MUST return the values that would apply if `account` sent a transfer in the current block. The daily update and the accrual are simulated when they have not happened yet today.

- An account without any transaction is treated as a guest.
- Before the first accrual of the token, `startDay` is taken as `today`.
- `accountAvailable` is the smallest of the limits above that apply to the account. It does not include the amount calculated from a transfer.
- When `D == 0`, all three values are 0.

#### Activation

The change is deployed as a new `ArigatoCreation` library and a new community token implementation, and activated by one beacon upgrade through governance. No start date is set. Each community token starts to accumulate on the day of its first transfer or setting change after the upgrade. Allowance that expired before that day is not restored.

### Rationale

- **A cap in days.** Without a cap, a large guest pool would build up in quiet communities and attract loop transfers from newly created accounts. A cap in days scales with the supply and the rate of each community.
- **A rolling window, not a calendar month.** With monthly resets, an event at the start of a month would have almost no carryover.
- **Members are included.** If only guests carried over, the actual increase of ordinary use would still stay below the configured maximum rate. The member's personal limit must also carry over; otherwise members could not use the accumulated total.
- **A daily share for each member.** Today one member's limit is its share of `D`. With only a personal pool, a member who was away for 30 days could take the whole `D` for several days in a community that uses its limit every day. The daily limit keeps each member to its share of the total pool, and is never lower than its share of one day's `D`.
- **Guests carry over only what is unused.** Without `guestAvailable <= available`, the guest pool would keep growing in a community whose members use all of `D`, and guests could then take the members' allowance as well.
- **Community choice for the guest share.** It divides one community's allowance and does not raise the community total.
- **The same number of days for every community.** Unlike the share, more days allow more tokens to be minted in a short period. One protocol constant keeps this limit the same everywhere and keeps the rule simple to explain.
- **One guest's limit follows the pool.** With only the current limit (`D / 100`), fifty guests could use at most `D / 2` in a day, however large the pool is. One fiftieth of the pool serves an event of about 50 people. Using the pool at the start of the day gives early and late participants the same limit. The current limit is kept as the minimum, so the limit of one guest is never lower than today, except on the day a rate is raised.
- **A separate setter.** Keeping `setTokenSettings` and `createToken` unchanged avoids breaking existing applications.

### Backwards Compatibility

- Storage is only appended, so community tokens can be upgraded through the existing beacon.
- Existing function signatures and events do not change.
- Carryover of up to 30 days and the 10% guest share apply to existing community tokens without any action by their owners. An owner cannot turn off carryover alone. The change SHOULD be announced to the communities before activation.
- Allowance that used to expire becomes usable, so the actual increase can be larger than today.
- `ArigatoCreation` is an external library, so a new version MUST be deployed and linked. The runtime bytecode of `PCECommunityToken` MUST fit in the 32,768-byte limit of Polygon PoS. The deployed version 1.0.20 is 28,863 bytes, so the new calculations SHOULD be placed in the library.

### Test Cases

Unless noted, the supply is 50,000 and the daily rate is 0.2%, so `D = 100`. `N = 30`, the guest share is 10%, day 1 is `startDay` with nothing minted before, and the transfer itself asks for more than the limit. Supply growth from minting is ignored; an exact test has to recalculate `D` from the supply of each day.

| Case | Input | Expected |
|---|---|---|
| Days without transfers | Nothing minted on days 1 and 2; a holder of the full supply asks for 250 on day 3 | Total pool 300, minted 250 |
| Next day | The same holder on day 4 | 50 + 100 = 150 |
| Cap | No transfers until day 46 | Total pool 3,000, not 4,600 |
| After using a full pool | 3,000 minted; the next day | 100 |
| Event with a full guest pool | 51 guests on one day, guest pool 300 | 6 for each of the first 50, 0 for the 51st; total pool falls by 300 |
| Guests after full use by members | Members mint 100 on each of days 1 to 30; day 31 | Guest pool 10, not 300 |
| Event with no accumulation | One guest on day 1 | 1, the same as today; the second transfer that day mints 0 |
| Member with 10% of the supply | No transfers on days 1 to 4; transfer on day 5 | 50 |
| Same member, long absence | Balance unchanged for over 30 days | Personal pool 300 |
| Long absence in a busy community | Same member, personal pool 300; the others use all of `D` every day | 10 that day |
| Balance moved away | The member's midnight balance is 0 the next day | Personal pool 0 |
| Guest on the next day | A guest who minted 1 on day 1 holds 50 at midnight | 0.1 as a member on day 2 |
| Existing holder's first transfer | 10% of the supply, first transfer on day 15 | 150 |
| Active before the upgrade on day 1 | 10% of the supply; transfers on day 1 before the upgrade, then on day 2 | 10 |
| Upgrade in the middle of a day | 40 already minted that day | 60 that day, 160 the next day |
| Raising the guest share | Full pools; share 10% to 30% | Pools stay 3,000 and 300; the guest pool is 330 the next day and at most 900 |
| Lowering the guest share | Guest pool 900; share 30% to 10% | The guest pool becomes 300 at once; the total pool does not change |
| Raising the rate tenfold | Full pools; a member with 10% of the supply and no transfers for 30 days | 300 that day, not 3,000 |
| Raising the rate tenfold with nothing accumulated | Total pool 100, guest pool 10; the same member; one guest | 10 for the member and 1 for the guest that day |
| Two changes on one day | Full pools; rate raised tenfold and guest share lowered from 10% to 1%, in either order | The guest pool becomes 30 |
| Lowering the rate to a tenth | Full pools; the same member, already accrued that day | 30 that day, not 300; total pool 300 |
| Rate set to 0 | `maxIncreaseOfTotalSupplyBp = 0` | 0 at once; the total pool and the guest pool become 0 at once |
| Out of range | `guestShareBp` 5,001 | Reverts |
| View, account without a transaction | Guest pool 300 | `accountAvailable` 6 |
| View, before the first accrual | Member with 10% of the supply | `accountAvailable` 10 |
| New community token | `createToken` | Succeeds; no ARIGATO CREATION on the first day, as today |

### Security Considerations

- **More tokens in a short period.** For a constant `D`, the total minted in any `L` consecutive days is at most `D * (N + L - 1)`. In 30 days this is `59 * D`, compared with `30 * D` today. At a rate of 0.2%, a full 30-day pool is 6% of the supply and can be minted in one day. Over a long period the average limit per day stays at `D`.
- **Many new accounts.** Someone who creates many accounts can take the accumulated guest pool; when it is full, 50 accounts are enough. The amount is limited to `g * N` and to the allowance that is still unused. With the defaults and a rate of 0.2%, this is 0.6% of the supply. A higher guest share raises this amount, so a community SHOULD raise it only as far as its events need.
- **Moving a balance between accounts.** Each account accrues from its own midnight balance, and its pool is capped by its current midnight balance. A moved balance starts to accrue at the receiver from the next day and stops at the sender. The same balance does not accrue twice for the same day.
- **Accuracy for days without transfers.** Every change of the raw supply or a raw balance passes through `_update`, which accrues first. On days without a transfer the raw values do not change, so accruing them later gives the same result as accruing them daily. The exception is a rate change: a member's days not yet accrued use the rate in effect on the day they are accrued, which is the new rate from the day after a raise. The total pool, which is accrued with the old rate, limits the total amount, and the member's daily limit keeps the member to its share of that pool.
- **Owner actions.** An owner can change the guest share at any time within the protocol range. Raising it does not add allowance for past days to the guest pool.
- **Overflow and loops.** `maxIncreaseOfTotalSupplyBp` has no upper limit in the current code, so limiting the days to `N` does not by itself rule out an overflow. The calculations saturate, so they do not revert. Accrual takes constant gas regardless of the length of the gap.

### Notes

- **Out of scope:** raising `maxIncreaseOfTotalSupplyBp`, a different number of carryover days, and changing the definition of a guest. They can be proposed after the effect of this change has been observed.
- **Related proposals:** PIP-15, PIP-18 and PIP-19 change the same calculation. This proposal does not depend on them. Whichever is implemented later has to be adapted to the other.
- **Follow-up:** after activation, compare the minted amount with the accrued allowance for each community, for guests and members separately.
