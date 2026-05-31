# Sample Output: /qa-checklist

This shows what the output of `/qa-checklist feature/payment-redesign develop` looks like.

---

# QA Checklist: feature/payment-redesign vs develop

## Summary

- Files changed: 23
- Modules affected: Payments, Wallets, Shared/UIComponents
- Overall risk level: **High** (payment flow changes)

---

## Changes by Module

### Payments (risk: critical)

**What changed:** Complete redesign of payment confirmation flow. New 2-step confirmation with PIN/biometric. Updated transaction status polling.

**Files:**
- `L1/Payments/PaymentConfirmationViewController.swift`
- `L1/Payments/PaymentConfirmationViewModel.swift`
- `L1/Payments/PaymentStatusPoller.swift`
- `L1/Payments/Views/PaymentAmountView.swift`
- `L1/Payments/Views/PaymentConfirmButton.swift`

**Test scenarios:**
- [ ] Complete payment with PIN confirmation
- [ ] Complete payment with Face ID confirmation
- [ ] Cancel payment at confirmation step
- [ ] Payment with insufficient balance — error shown
- [ ] Payment timeout (>30s) — proper error handling
- [ ] Network error during payment — retry option shown
- [ ] Double-tap on confirm button — single transaction only

**Regression zones:**
- [ ] Transaction history shows new payment correctly
- [ ] Push notification received for completed payment
- [ ] Balance updates after successful payment

---

### Wallets (risk: high)

**What changed:** Updated balance display format. New "Available for payment" indicator.

**Files:**
- `L1/Wallets/WalletBalanceView.swift`
- `L1/Wallets/WalletDetailsViewModel.swift`

**Test scenarios:**
- [ ] Balance displays correctly with new format (2 decimal places)
- [ ] "Available for payment" shows correct amount
- [ ] Wallet with zero balance — proper empty state
- [ ] Wallet with pending transactions — balance calculation correct

**Regression zones:**
- [ ] Deposit flow still works
- [ ] Withdraw flow still works
- [ ] Currency conversion display

---

### Shared/UIComponents (risk: medium)

**What changed:** New `SecureInputField` component for PIN entry. Updated button styles.

**Files:**
- `L2/UIComponents/SecureInputField.swift`
- `L2/UIComponents/PrimaryButton.swift`
- `L2/UIComponents/Styles/ButtonStyles.swift`

**Test scenarios:**
- [ ] PIN field accepts only digits
- [ ] PIN field masks input after entry
- [ ] Paste into PIN field — handled correctly
- [ ] Primary button new style — visual check all screens

**Regression zones:**
- [ ] Login screen PIN entry (uses same component?)
- [ ] All screens using PrimaryButton — visual regression

---

## Cross-cutting Checks

- [x] Localization — new strings added, check `Localizable.strings`
- [ ] Dark mode — payment confirmation screen
- [ ] iPad — payment flow layout
- [ ] Offline mode — payment initiation blocked with proper message
- [ ] Performance — balance calculation with 50+ transactions

## Security Checks (payment-specific)

- [ ] PIN not logged in console
- [ ] PIN not persisted to disk
- [ ] Transaction amount not modifiable after confirmation screen
- [ ] Session timeout during payment — handled gracefully

## Smoke Test

- [ ] App launches without crash
- [ ] Login / logout works
- [ ] Main tabs load correctly
- [ ] Navigate to Payments tab — no crash
- [ ] Navigate to Wallets tab — balances display
- [ ] No errors in Xcode console

---

## Test Execution Notes

**Priority order:**
1. Payment flow (critical path)
2. Security checks
3. Wallet balance display
4. Cross-cutting checks
5. Smoke test

**Devices to test:**
- iPhone 15 Pro (notch, Face ID)
- iPhone SE (no notch, Touch ID)
- iPad Pro (if iPad supported)

**Test accounts needed:**
- Account with sufficient balance
- Account with zero balance
- Account with pending transactions
