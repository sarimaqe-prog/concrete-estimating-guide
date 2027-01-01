# Concrete Estimating Guide

A practical, worked-example guide to estimating how much concrete a job needs — volume, pre-mix bags, site-mixed materials and cost — before you order.

> **Disclosure:** I am Sarim, and I own the free [Concrete Calculator](https://concretecalculatorr.store/) linked in this guide. This repository is an independent estimating reference; it is not engineering or structural advice. Always confirm mix design, reinforcement and thickness with your local code and supplier.

## 1. Start with geometry, not bags

Concrete is ordered by volume, so split every pour into simple shapes first:

- **Slab / pad:** `length × width × thickness`
- **Footing / wall:** `length × width × depth` (run each straight leg separately, then add)
- **Column / post hole:** `π × radius² × depth` for round holes, `side × side × depth` for square ones
- **Stairs:** treat each step as a small slab, or use the triangular stringer volume plus tread slabs
- **Curb / ramp:** a triangular prism is `½ × base × height × length`

Keep every dimension in the same unit before multiplying. Most estimating errors are unit errors: a 4-inch slab entered as 4 feet overstates volume twelve-fold.

## 2. Worked example — 10 × 10 ft patio slab, 4 inches thick

```text
Volume = 10 ft × 10 ft × (4/12) ft = 33.3 ft³
Cubic yards = 33.3 ÷ 27 = 1.23 yd³
With 10% waste/uneven subgrade: 1.36 yd³ → order about 1.4 yd³
```

In metric that is roughly `0.94 m³` before waste. If you are mixing from bags instead, an 80 lb pre-mix bag yields about 0.60 ft³, so:

```text
33.3 ft³ × 1.10 ÷ 0.60 ft³/bag = 61.1 → 62 bags of 80 lb
```

That bag count is exactly why ready-mix usually wins above roughly one cubic yard: check the delivered price, including any short-load fee, against 62 bags plus your mixing time.

## 3. Worked example — strip footing

A 40 ft footing, 16 inches wide and 8 inches deep:

```text
40 × (16/12) × (8/12) = 35.6 ft³ = 1.32 yd³ (≈1.45 yd³ with 10% allowance)
```

Trench walls are rarely perfect, so footings deserve a larger allowance than a formed slab. Measure depth at several points and use the average, not the shallowest reading.

## 4. Units you will meet

| Unit | Equals |
| --- | --- |
| 1 cubic yard (yd³) | 27 ft³ ≈ 0.765 m³ |
| 1 cubic metre (m³) | ≈ 35.31 CFT ≈ 1.31 yd³ |
| 1 Brass (India) | 100 CFT ≈ 2.83 m³ |
| 80 lb pre-mix bag | ≈ 0.60 ft³ yield |
| 60 lb pre-mix bag | ≈ 0.45 ft³ yield |
| 50 kg cement bag | ≈ 0.035 m³ of cement (loose) |

Bag yields vary by brand — the yield printed on the bag beats any table, including this one.

## 5. Nominal mix proportions (site-mixed)

Nominal mixes are written cement : sand : coarse aggregate by volume:

| Grade | Ratio | Typical use |
| --- | --- | --- |
| M10 | 1 : 3 : 6 | Blinding, levelling courses |
| M15 | 1 : 2 : 4 | Small footings, paths |
| M20 | 1 : 1.5 : 3 | Slabs, columns, beams (nominal) |
| M25 | 1 : 1 : 2 | Higher-strength nominal work |

Wet concrete occupies less volume than the dry ingredients, so material take-offs apply a dry-volume factor (commonly about 1.54 in Indian practice) before splitting by ratio. As a sanity check, M20 works out near 8 bags of 50 kg cement per cubic metre of finished concrete. Structural work should use a designed mix, not a nominal ratio.

## 6. Cost checklist

When comparing ready-mix with bagged concrete, price the whole job:

1. Concrete volume **after** waste allowance, rounded up to the supplier's increment
2. Delivery charge and any short-load / minimum-order fee
3. Bag count at the actual yield of the bag size you can buy locally
4. Cement, sand and aggregate separately if site-mixing, plus water and admixtures
5. Pump, wheelbarrow runs, formwork, reinforcement, curing and finishing
6. Your time: hand-mixing 60+ bags is a full day for most people

## 7. Common mistakes

- Forgetting the waste allowance, then running short mid-pour
- Using the slab area but the wrong thickness unit
- Counting a footing once when the building has four sides
- Assuming every bag yields the same volume
- Ordering the exact calculated volume with no rounding for the truck

## Run the numbers

For slab, footing, column, stair, curb and ramp shapes with waste, bag, mix-ratio and cost modes in yd³, m³, CFT and Brass — with USA, India, Ireland, Australia and Canada profiles — use the free calculator at [concretecalculatorr.store](https://concretecalculatorr.store/).

## Standards references

Estimating conventions differ by country; the calculator's profiles reference ACI 318 (USA), IS 456 (India), EN 206 (Ireland/EU), AS 3600 (Australia) and CSA A23.1 (Canada). This guide is for quantity estimating only.
