🔴 CRITICAL

1. Title: Unrestricted updateFairLaunchProperties() Allows Full Protocol Takeover and Fund Theft

---

2. Vulnerability Details:

The function updateFairLaunchProperties() is publicly callable with no access control.

```solidity
function updateFairLaunchProperties(
    FairLaunchProperties memory _fairLaunchProperties
) external returns (bool) {
    fairLaunchProperties = _fairLaunchProperties;
    return true;
}
```
Any user can arbitrarily:

    - Disable or enable the sale.

    - Change tax rate to 100%.

    - Redirect tax to their own address.

    - Modify start and end dates.

This allows full control over all protocol logic and fund flows.

---

3. Validation Steps:

1. Deploy the contract.
2. Call updateFairLaunchProperties() from any EOA.
3. Set:
    - sellTax = 10000
    - sellTaxEnabled = true
    - taxAddress = attacker
4. When any user calls sell():
    - They receive 0 ETH.
    - Attacker receives 100% of ETH.

---

1. POC:

```solidity
hyacinth.updateFairLaunchProperties(
  FairLaunchProperties({
    enabled: true,
    dateProperties: DateProperties(0, type(uint256).max),
    taxProperties: TaxProperties(10000, true, attacker)
  })
);
```
---
🔴 CRITICAL

Title: buy() Function Not Payable Causes Permanent Sale Failure

---

2. Vulnerability Details:

The buy() function uses msg.value but is not marked payable:
```solidity
function buy() public returns (uint saleTokenAmount)
```
Solidity automatically sets msg.value = 0 for non-payable functions.
Therefore:

```solidity
if (ethAmount == 0) revert InvalidAmountError();
```
Always reverts.

---

3. Validation Steps:

   1. Call buy() with ETH.
   2. Transaction reverts.
   3. Sale can never succeed.
---

🔴 CRITICAL

Title: Reentrancy in sell() Allows Full ETH Drain

---

2. Vulnerability Details:

The sell() function sends ETH using low-level .call() without reentrancy protection:

```solidity
(bool successEth, ) = payable(msg.sender).call{value: ethAmount}("");
```
There is:

    No nonReentrant

    No state lock

    No checks-effects-interactions pattern

A malicious contract can reenter sell() recursively and drain all ETH.

---

There is:

    No nonReentrant

    No state lock

    No checks-effects-interactions pattern

A malicious contract can reenter sell() recursively and drain all ETH.

---

**POC**

```solidity
fallback() external payable {
    hyacinth.sell(attackAmount);
}
```
---

🟠 HIGH

1. Title: Price Oracle Fully Manipulable Using Direct ETH and Token Transfers

---

2. Vulnerability Details:

Price is computed as:

```solidity
price = ethBalance * 10^decimals / saleTokenBalance;
```

Anyone can manipulate both:

    Send ETH directly.

    Send tokens directly.

No oracle, no TWAP, no protection.

---

3. Validation Steps:

   1. Attacker sends 1 wei ETH.
   2. Price spikes.
   3. Buys tokens cheaply.
   4. Dumps back at inflated rate.

---

🟠 HIGH

Title: Tax Address Can Be Zero Causing Permanent ETH Burn

---

2. Vulnerability Details:
No validation of:
```solidity
address taxAddress;
```
ETH sent to address(0) is irrecoverable.

---

3. Validation Steps:

   1. Set tax enabled.
   2. Set taxAddress = address(0).
   3. Any sell burns ETH forever.

---

🟡 MEDIUM

Title: Blacklist System Is Non-Functional Due to Missing Role Setup

2. Vulnerability Details:

Uses:
```solidity
hasRole("BLACKLISTED_ROLE", user)
```
But:

   - No role ever granted.
   - No admin role.
   - No setup in constructor.

Blacklist is dead code.

---

3. Validation Steps:

   1. Try to blacklist address.
   2. Impossible – no role admin.
   3. Blacklist logic never activates.

---

🟡 MEDIUM

Title: ERC20 Decimals Assumption Can Break Price Calculations

2. Vulnerability Details:

```solidity
10 ** saleToken.decimals()
```
ERC20 decimals is not standardized.

Tokens with:

    0 decimals

    18 decimals

Break math and pricing.

---

3. Validation Steps:

   1. Deploy token with 0 decimals.
   2. Price math collapses.