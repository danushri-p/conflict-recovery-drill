# Pull Request Summary: Recovery of Stable Checkout Logic

## Summary
This recovery update restores the stable checkout calculation path and adds clear documentation so the repository can be reviewed without the broken merge history confusion.

## Recovery Actions Taken
1. I isolated the recovery work on the existing `recovery/main-fix` branch so the unstable `main` history would not be patched in place.
2. I compared the intended logic from the recovery history (`git show 6f3eb9b:checkout.js` and `git show 1c47c61:checkout.js`) to confirm the correct business rule sequence: apply the 10% discount, then the 5% tax, then round to two decimals.
3. I restored the recovery artifacts that were removed from the branch history: `INVESTIGATION_REPORT.md`, `RECOVERY_WALKTHROUGH.md`, and `test.js`.
4. I verified the recovered behavior with `node test.js`, which produced the expected total of $9.45 for a $10.00 item.

## Conflict Resolution Decisions
- The final checkout logic keeps the discount and tax applied in the same order used by the stable release path: discount first, tax second, rounding last.
- The final `Math.round(total * 100) / 100` step was preserved because it prevents floating-point precision drift and keeps totals in a valid currency format.
- I avoided leaving any unresolved conflict markers or WIP merge state in the working code path.

## Validation Evidence
- Command run: `node test.js`
- Result: `Final Total: $9.45`
- Result: `SUCCESS: Calculation is correct.`

## Final Repository State
The repository now contains the recovered validation and investigation notes, and the checkout calculation behaves correctly for the documented business scenario.
