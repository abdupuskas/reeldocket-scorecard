# ReelDocket · Free Meta Ads creative scorecard

Which ad deserves a new opener, and which one simply needs more data?

[Use the free scorecard](https://reeldocket.whop.site/) or download index.html and open it locally. No install, ad account connection or API key. The CSV is parsed inside your browser.

## Try it

Open the example CSV or use the built-in fictional four-ad sample. Set a target cost per acquisition of 40. Mirror try-on comes in at 67.50 per purchase and a 0.80% link click rate. Compare that with a file-wide 1.67%. Test a different opening shot before replacing the entire edit. The last row has too little spend to make the same call.

## Export from Ads Manager

Choose Ads level, one currency, the same attribution window and comparable audiences. Export UTF-8 CSV with English columns for Ad name, Amount spent, Impressions, Link clicks and Purchases. Use period decimals and no total rows. The tool reads up to 2,000 rows. Blank purchases are treated as zero.

## Interpretation

- Use an ad with at least three purchases at or below target as a reference.
- Wait when spend is below twice target CPA and there are fewer than three purchases.
- Otherwise inspect the opening if the link CTR trails the weighted file average. If clicks look healthy, inspect the offer, destination and tracking.
- Treat these as prompts for investigation. Attribution lag, unequal delivery and view-through purchases can distort comparisons.

The full creative brief builder is a separate, paid product. This repository contains only the free scorecard. Never commit your own exports or include client data in issues.
