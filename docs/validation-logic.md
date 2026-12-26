# VAT Validation Logic

A JavaScript validation layer checks the mathematical consistency of the AI-extracted data before anything is recorded.

## Checks

- **Gross amount:** `Gross = Net + VAT`
- **VAT amount per rate:** `VAT = Net × (VAT Rate / 100)`
- **Multiple VAT rates:** each rate band in the VAT breakdown is checked independently, and the bands must sum to the receipt totals.

## Demonstration

Fictional receipt, two VAT rates:

| Item | Net | VAT rate | VAT | Gross |
| --- | ---: | ---: | ---: | ---: |
| Vegetables | €20.00 | 0% | €0.00 | €20.00 |
| Chicken | €30.00 | 0% | €0.00 | €30.00 |
| Cleaning supplies | €20.00 | 23% | €4.60 | €24.60 |
| Napkins | €10.00 | 23% | €2.30 | €12.30 |
| **Total** | **€80.00** | | **€6.90** | **€86.90** |

Result: mathematical validation passed; net, VAT and gross extracted correctly; multiple VAT rates identified; structured output generated. Sample output: [`../test-data/sample-output.json`](../test-data/sample-output.json).

## Scope limit

Validation is arithmetic only. It does not determine legal VAT reclaim eligibility, approve VAT claims, or replace professional accounting advice. Rows carry `vat_reclaim_eligibility: "Not assessed"` until a human/accountant reviews them.
