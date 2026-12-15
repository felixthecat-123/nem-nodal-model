# nem-nodal-model
Proof-of-concept PyPSA notebook comparing simplified NEM nodal shadow prices with regional prices and a settled-price error check.

# NEM nodal price model (proof of concept)

A Google Colab / Jupyter notebook that builds a reduced model of the
Australian National Electricity Market (NEM) in PyPSA and compares
nodal shadow prices with regional prices.

## What it does
- Models 5 regions (QLD, NSW, VIC, SA, TAS) with 2-3 nodes each,
  joined by intra-region corridors and the main interconnectors
  (QNI, VNI, Heywood, Basslink).
- Solves a linear dispatch for each interval and reads the nodal
  marginal price at every node.
- Takes the price at each region's reference node as the regional price.
- Compares the modelled regional price with a settled price and reports
  MAE, bias, RMSE, correlation and price-separation agreement.
- Plots regional price vs nodal range vs settled price, a single-interval
  node comparison, and nodal basis to the regional price.

## Status
All inputs are synthetic. Node names, loads, capacities, costs and limits
are illustrative only and are not AEMO data. The "settled price" is a noisier
version of the same system, used to demonstrate the error calculation.

## Run it
1. Open `NEM_nodal_price_poc.ipynb` in Google Colab.
2. Run the first cell (installs `pypsa` and `highspy`).
3. Runtime > Run all.

## Next steps
- Replace the synthetic settled price with AEMO regional reference prices.
- Use actual demand, wind/solar availability and interconnector limits.
- Replace fixed costs with offer prices.
- Add batteries and move to 5-minute rolling-horizon runs.

## Limitations
Transport-style links (no loop flows), static corridor limits and a
reduced network mean results are indicative locational signals, not
predictions of real nodal prices.
