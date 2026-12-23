# ReelDocket · Free Meta Ads creative scorecard

Which ad deserves a new opener, and which one simply needs more data?

[Use the free scorecard](https://reeldocket.whop.site/) or download index.html and open it locally. No install, ad account connection or API key. The CSV is parsed inside your browser.

## Which ad would you reshoot?

Give your team one editing slot and a target of $40 per purchase. These four fictional ads sell the same bag. Pick the ad you would change before opening the answer.

| Ad | Spend | Impressions | Link clicks | Purchases |
| --- | ---: | ---: | ---: | ---: |
| Pocket test | $320 | 20,000 | 420 | 12 |
| Mirror try-on | $270 | 18,000 | 144 | 4 |
| Fabric close-up | $220 | 10,500 | 252 | 2 |
| Weekend carry | $45 | 3,000 | 42 | 0 |

<details>
<summary><strong>Reveal the editing decision</strong></summary>

**Try a new opening on Mirror try-on.** Its cost per purchase is $67.50. Just 0.80% of impressions turned into link clicks, compared with 1.67% across the four ads. Once people clicked, the purchase-to-click ratio was similar to Pocket test. That makes the opening a useful hypothesis to test.

- Keep **Pocket test** as a reference at $26.67 per purchase.
- Check the destination and offer for **Fabric close-up**. It has the highest link click rate at 2.40%, yet costs $110 per purchase. Does the link open the exact bag and colour in the clip?
- Give **Weekend carry** more time. At $45 in spend it has yet to reach the example’s $80 review threshold.

These numbers describe what happened. They cannot establish what caused it.

</details>

<details>
<summary><strong>Give the editor a two-cut assignment</strong></summary>

| Time | Cut A | Cut B |
| --- | --- | --- |
| 0–3 s | Open wide on the commuter searching through the bag. | Open tight on the keys sliding up the inside strap. |
| 3–10 s | Show the pocket and how the strap works. | Use the same footage as A. |
| 10–15 s | Show the bag on shoulder, then the product page. | Use the same closing frames and call to action. |

Keep the voiceover and offer identical. Compare cost per purchase using comparable audiences and the same attribution window. Decide in advance how long to allow for late conversions. If purchases are sparse, record the result as inconclusive.

</details>

[Check the numbers in the free scorecard](https://reeldocket.whop.site/) · [Inspect the example CSV](example.csv) · [See the sample creative brief](https://reeldocket.whop.site/#brief)

## Export from Ads Manager

Choose Ads level, one currency, the same attribution window and comparable audiences. Export UTF-8 CSV with English columns for Ad name, Amount spent, Impressions, Link clicks and Purchases. Use period decimals and no total rows. The tool reads up to 2,000 rows. Blank purchases are treated as zero.

## Interpretation

- Use an ad with at least three purchases at or below target as a reference.
- Wait when spend is below twice target CPA and there are fewer than three purchases.
- Otherwise inspect the opening if the link CTR trails the weighted file average. If clicks look healthy, inspect the offer, destination and tracking.
- Treat these as prompts for investigation. Attribution lag, unequal delivery and view-through purchases can distort comparisons.

The full creative brief builder is a separate, paid product. This repository contains only the free scorecard. Never commit your own exports or include client data in issues.
