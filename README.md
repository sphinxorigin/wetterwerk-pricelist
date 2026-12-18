# WetterWerk price list

Public price list of the fictional company **WetterWerk Baustoff-Logistik GmbH** (Team 06, HTW Berlin workflow project).
The Camunda process "Auftrag und Bestellung" fetches this file in the script task "Preisliste von GitHub abrufen und Angebot kalkulieren".

**URL used in Camunda:**

```
https://raw.githubusercontent.com/sphinxorigin/wetterwerk-pricelist/refs/heads/main/price-list.json
```

All prices are fictional, net, in EUR and for teaching purposes only.

## Structure

| Field | Meaning |
|---|---|
| `currency`, `vatRate`, `pricesInclVat` | Prices are net in EUR, 19 % VAT is added on top |
| `warehouse` | Warehouse in Ludwigsfelde, start point for the OSRM route |
| `delivery.baseFee`, `delivery.pricePerKm` | Delivery cost = base fee + price per road km |
| `delivery.freeDeliveryFromNet` | No delivery cost from this net goods value |
| `delivery.maxKm` | Delivery area (100 km around the warehouse) |
| `volumeDiscounts` | Discount on the goods value: 3 % from 1,000 EUR, 5 % from 2,500 EUR |
| `materials[].key` | Value of the dropdown "Material" in the start form |
| `materials[].priceTiers` | Tiered prices: the highest tier whose `minQuantity` is reached applies |
| `materials[].frostSensitive`, `rainSensitive` | Used by the weather check in the delivery process |

## Materials

| Key | Material | Unit | from 1 | Tier 2 | Tier 3 |
|---|---|---|---|---|---|
| `cement` | Zement | Sack 25 kg | 6.49 | 6.19 from 50 | 5.89 from 200 |
| `plaster_mortar` | Putz und Mörtel | Sack 30 kg | 9.49 | 8.99 from 50 | 8.49 from 200 |
| `plasterboard` | Gipskarton | Platte | 9.90 | 9.40 from 50 | 8.90 from 200 |
| `insulation` | Dämmstoffe | m² | 7.99 | 7.59 from 100 | 7.19 from 400 |
| `bricks` | Mauersteine | Stück | 1.15 | 1.09 from 500 | 0.99 from 2000 |
| `timber` | Holz | Stück | 4.19 | 3.99 from 100 | 3.79 from 400 |

## Example

60 × Gipskarton to Potsdam, road distance 32 km:

| | EUR |
|---|---|
| Goods: 60 × 9.40 (tier from 50) | 564.00 |
| Volume discount (below 1,000 EUR) | 0.00 |
| Delivery: 49.00 + 32 × 1.90 | 109.80 |
| Net total | 673.80 |
| VAT 19 % | 128.02 |
| **Gross total** | **801.82** |
