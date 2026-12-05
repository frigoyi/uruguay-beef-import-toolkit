# Uruguay Beef Import Toolkit

A quote-comparison worksheet and sourcing checklist for importers and wholesale buyers. Maintained by [Frigoyi (Bilacor S.A.)](https://frigoyi-uy.com/), a Uruguayan beef exporter.

Browse the [21 Uruguay beef buyer guides](buyer-guides.md) for product specifications, shipping, receiving and purchase planning.

## Compare supplier quotes

Copy the CSV header into a spreadsheet and enter one row per quote. Use the same destination, product specification, currency and weight unit for each comparison.

```csv
supplier,cut_specification,net_kg,currency,quote_total,incoterm,named_place,freight_not_included,insurance_not_included,duty_and_nonrecoverable_tax,destination_charges,other_costs,estimated_landed_cost_per_kg
```

For row 2, enter `=(E2+SUM(H2:L2))/C2` in cell M2. Convert all costs to the quote currency before entering them. Enter only costs excluded from the original quote and record the exchange rate and date separately.

Illustrative example: a USD 80,000 quote for 20,000 net kg plus USD 6,000 in additional costs yields USD 4.30 per net kg. If the original quote already includes freight, leave the additional freight column at zero.

## Check before requesting a quote

- **Product specification.** Match the cut, trim, bone status, frozen or chilled state, carton weight, packing format and minimum remaining shelf life on arrival.
- **Commercial terms.** Record the Incoterm and named place, quote expiry, shipment window and the costs included in the quoted price.
- **Market and plant eligibility.** Confirm the product and establishment are eligible in the destination market. Ask the importer or broker to verify the required certificate, labels and any applicable permits or quota before booking.
- **Cold chain and acceptance.** Agree on the product temperature specification, logger placement, lot identification and how arrival discrepancies will be recorded.
- **Public market data.** Use [Uruguay’s National Meat Institute export statistics](https://www.inac.uy/innovaportal/v/29305/37/innova.bs/exportacion) for trade context. Compare like periods and product categories and distinguish export value from volume.

For cut-specific sourcing details, see [Frigoyi’s frozen beef cuts guide](https://frigoyi-uy.com/frozen-beef-export).
