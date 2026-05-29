# Bill Payments: Owner Bill Cap

## Overview

Each owner address is limited to `MAX_BILLS_PER_OWNER = 1_000` active bills at any time.
Active means the bill exists in the owner index and has not been archived.

## Why This Exists

Without a cap, a single owner could create unbounded bills, causing the owner index to grow
without limit. This leads to unbounded per-owner storage costs and potential lockout from
contract operations that iterate over owner bills.

## How the Count Is Tracked

The contract maintains a per-owner index stored in instance storage as
`Map<Address, Vec<u32>>`. The length of this vector is the authoritative active bill count
for that owner. It is O(1) to read via `get_owner_bill_count`.

## Cap Enforcement

`create_bill` checks the count before writing any state:

```rust
let owner_bill_count = Self::get_owner_bills(&env, &owner).len();
if owner_bill_count >= MAX_BILLS_PER_OWNER {
    return Err(BillPaymentsError::OwnerBillCapExceeded);
}
```

Error code: `OwnerBillCapExceeded = 18`

## Slot Accounting

| Operation | Effect on active count |
|---|---|
| create_bill | +1 (blocked if at cap) |
| cancel_bill | -1 |
| pay_bill (one-time) | no change |
| pay_bill (recurring) | +1 for spawned bill |
| archive_paid_bills | -N per archived bill |
| restore_bill | +1 (no cap check) |
| bulk_cleanup_bills | no change to active |

## Archiving Frees Slots

`archive_paid_bills(caller, before_timestamp)` moves all paid bills with
`paid_at < before_timestamp` from active into archive storage. Each archived bill
is removed from the active index, reducing the active count. After archiving,
the owner can create new bills up to the cap again.

## Restoring Re-Consumes a Slot

`restore_bill(caller, bill_id)` moves a bill from archive back to active storage.
It calls `index_add_active`, incrementing the owner count. There is no cap check
on restore because the bill already existed and is being reinstated, not newly created.

## Recurring Bill Spawn

When a recurring bill is paid, `pay_bill` spawns the next occurrence. If the owner
is at the cap, the spawn is blocked and `pay_bill` returns `OwnerBillCapExceeded`.
To unblock: archive some paid bills first, then retry the payment.

## Per-Owner Isolation

The cap applies independently per owner address. One owner hitting the cap has no
effect on any other owner.

## Reading the Count

```rust
let count: u32 = client.get_owner_bill_count(&owner);
```

This is an O(1) read from the owner index. It does not scan the full bill map.