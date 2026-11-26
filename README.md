# I-SEM gas plant margins: prices, wind and spark spreads (2025)

An analysis of the Irish wholesale electricity market (I-SEM) for 2025. Using hourly day-ahead prices, daily gas and carbon prices and wind generation, it asks one question: when could a gas-fired power plant in Ireland make money in 2025, and what drove it?

## Findings

- The I-SEM day-ahead price averaged €114.38/MWh in 2025, ranging from −€23.50 to €494.10. There were 58 negative-price hours, all in May, June, September and October.
- Prices had a double daily peak. They were lowest around 4 am (€86/MWh), rose to a morning peak around 8 am (€134) and were highest at 6 pm (€158).
- January was the most expensive month (€164/MWh) and September the cheapest (€92). Prices broadly followed the NBP gas price, which fell from about €50/MWh in January to €28 in December.
- Weekends were about €8/MWh cheaper than weekdays on average, and about €20 cheaper at the evening peak.
- A simple comparison showed almost no link between wind and price (correlation −0.02), because Ireland is windiest in winter, when gas and demand are also high. Within the same month, the calmest quarter of hours averaged €11.8 above the monthly average and the windier hours €4 to €6 below it.
- A 50% efficient CCGT had a positive clean spark spread in 57.6% of hours (5,047 h), worth about €202,600 per MW of gross margin. A 35% efficient OCGT was in the money in only 18.3% of hours (1,606 h), worth about €79,000 per MW.
- The highest-price months were not always the most profitable. February had the second-highest average price (€140/MWh) but expensive gas (€52/MWh), so the CCGT margin was only about €11,900 per MW. November had lower prices (€121) but cheap gas (€30) and earned about €27,000 per MW.
- Trained on January to September and tested on October to December, Linear Regression predicted hourly prices with a mean absolute error of €38.4/MWh, against €43.0 for a constant-average baseline. Yesterday's price at the same hour was the strongest predictor, followed by gas and wind.

## Data

| Dataset | Source | Resolution | Used for |
| --- | --- | --- | --- |
| I-SEM day-ahead prices | [Ember, European Wholesale Electricity Price Data](https://ember-energy.org/data/european-wholesale-electricity-price-data) (from ENTSO-E and SEMOpx) | Hourly | Revenue side, price patterns |
| Gas (NBP) and EU carbon prices | [Ember, European electricity prices and costs](https://ember-energy.org/data/european-electricity-prices-and-costs/) | Daily | Cost side of the spark spread |
| GBP/EUR exchange rate | [ECB reference rates](https://data.ecb.europa.eu/) | Daily (working days) | Converting NBP gas from £ to € |
| All-island wind generation | [EirGrid Smart Grid Dashboard](https://www.smartgriddashboard.com/) | 15 minutes | Explaining price movements, model input |

Notes on the gas and carbon data: Ember publishes fuel and carbon cost per MWh of electricity, assuming a 50% efficient gas plant and 0.37 tCO2/MWh. I converted these back to raw prices (gas = fuel cost × 0.5, carbon = carbon cost ÷ 0.37) so I could apply different plant efficiencies. I used NBP for gas because most Irish gas is imported from Great Britain, and the EU ETS price for carbon because Irish plants are in the EU ETS.

## Method

1. Cleaning. I filtered prices to 2025 and checked for missing values, duplicates and gaps against a full list of 8,760 hours. I used UTC as the time key to avoid the repeated hour in October and the missing hour in March caused by daylight saving. Gas was converted from £ to € with ECB rates, forward-filled over weekends and bank holidays.
2. Price patterns. Averages by hour of day, month, and weekday vs weekend, plus the daily price spread (max − min) and negative-price hours.
3. Wind vs price. I grouped hours into wind quartiles, then repeated the comparison within each month to remove the seasonal effect of gas and demand.
4. Clean spark spreads. For each hour and plant type:

   `spread = price − gas ÷ efficiency − carbon × 0.185 ÷ efficiency − €2 VOM`

   I used 50% efficiency for a CCGT and 35% for an OCGT. 0.185 is tonnes of CO2 per MWh of gas burned, and the €2/MWh variable O&M follows Ember's methodology. Gross margin per MW is the sum of positive spreads, assuming the plant only runs when profitable. A monthly summary is exported to Excel.
5. Price model. The model predicts the hourly day-ahead price from gas, carbon, wind, day of week, an hourly price profile (learned from the training months only), yesterday's price at the same hour and yesterday's average price. I split the data by time (train January to September, test October to December) to avoid leakage, and compared a constant-average baseline, Linear Regression and Random Forest using mean absolute error.

## Limitations

- Margins are upper bounds. The analysis ignores start-up costs, minimum run and down times, ramp rates, outages and fixed costs.
- Only day-ahead revenue is included. Intraday, balancing and capacity market income are not.
- Hourly day-ahead prices are used, not half-hourly settlement periods.
- Gas and carbon are daily prices applied to every hour of the day.
- The model uses actual wind, but day-ahead prices are set using wind forecasts. Demand is not included.
- The model is trained on nine months of one year, and the test period had lower gas prices than any training month.

## Next steps

- Compare day-ahead with intraday and balancing (imbalance) prices.
- Use wind and demand forecasts instead of actual values, and train the model on several years of data.
- Add start-up costs and minimum run times to the margin calculation.
- Build a Power BI dashboard of prices, spreads and margins.

## Files

```
isem_gas_plant_analysis.ipynb     notebook with all steps, explanations and charts
data/raw/                         original downloaded files
data/clean/prices_2025.csv        cleaned hourly prices
data/clean/gas_carbon_daily_2025.csv
data/clean/spark_spread_monthly_2025.xlsx   monthly margins by plant type
```

## How to run

Requires Python 3 with pandas, numpy, matplotlib, scikit-learn and openpyxl:

```
pip install pandas numpy matplotlib scikit-learn openpyxl
jupyter notebook isem_gas_plant_analysis.ipynb
```

Run the cells in order from top to bottom.

## Author

Devi Deepshikha Kiran Arigela, MSc Data Science and Data Analytics, Maynooth University
[LinkedIn](https://www.linkedin.com/in/devi-deepshikha-kiran-198387253/) · [GitHub](https://github.com/Devideepshikha)
