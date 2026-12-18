# WetterWerk price list

Public price list of the fictional company **WetterWerk Baustoff-Logistik GmbH** (Team 06, HTW Berlin workflow project).
The Camunda process "Order" fetches this file in a JavaScript task to calculate prices and delivery costs.

**Raw URL (use this in Camunda):**

```
https://raw.githubusercontent.com/sphinxorigin/wetterwerk-pricelist/main/price-list.json
```

All prices are fictional and for teaching purposes only.

## Structure

| Field | Meaning |
|---|---|
| `currency`, `vatRate`, `pricesInclVat` | Prices are net in EUR, VAT 19 % is added on top |
| `validFrom`, `validUntil` | Validity of the price list |
| `delivery.baseFee` | Fixed delivery fee per order (EUR) |
| `delivery.pricePerKm` | Price per km, distance from OSRM (EUR) |
| `delivery.freeDeliveryFromNet` | No delivery cost from this net order value |
| `delivery.maxKm` | Maximum delivery distance |
| `items[].sku` | Article number, used as value in the start form |
| `items[].unitPrice` | Net price per unit |
| `items[].weightKg` | Weight per unit, for truck load |
| `items[].frostSensitive` | Must not be delivered in frost (Open-Meteo check) |
| `items[].rainSensitive` | Must not be delivered in rain |

## Example

Order: 40 × `CEM-25` and 60 × `GKB-125`, delivery distance 32 km

| | EUR |
|---|---|
| Goods (40 × 6.49 + 60 × 9.90) | 853.60 |
| Delivery (49.00 + 32 × 1.90) | 109.80 |
| Net total | 963.40 |
| VAT 19 % | 183.05 |
| **Gross total** | **1,146.45** |
